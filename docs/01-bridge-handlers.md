# Bridge handlers · bridge.js

The bridge runs as a Node.js subprocess of the Hermes gateway. It uses `@whiskeysockets/baileys` to talk to WhatsApp Web and exposes an HTTP API (`:3000`) for gateway interactions.

42 handlers compose the message processing chain. They run in **priority order** — first match returns and short-circuits the rest.

---

## Priority chain

```
1.  ARCHIVE_HOOK          → write every group msg to ndjson
2.  _trackMsg             → store msg.key per user (for delete-on-ban)
3.  GUARDRAIL             → detect jailbreak/prompt-injection
4.  VIRUSTOTAL            → URL safety scan
5.  MOD_PACK              → captcha / flood / bad-domain / unified strikes
6.  TOXICITY              → S1/S2/S3 classifier
7.  BOTWORD               → "bot"/"b0t" 3-strike
8.  HELP                  → /help, /ayuda
9.  ENGAGEMENT            → /poll /recordar /anuncio /topweek /scheds
10. CLEANCHAT             → /cleanchat /limpiar
11. BAN                   → /ban
12. OPS                   → /ops, /admin, /deops, /unadmin
13. SETTOPIC              → /settopic
14. WHITELIST             → /whitelist
15. BLACKLIST             → /peligrosos, /blacklist
16. EXITS                 → /salidas
17. QUAKES                → tremor/sismo questions
18. NAMECALL block:
    a. searchmixedaudio
    b. buscamixed
    c. piensa (think)
    d. busca (search)
    e. rainforest (conv memory)
    f. random greeting
19. VOICE                 → @julita habla
20. WELCOME               → new member events
21. ALLOWLIST_FILTER      → require_mention check
```

---

## Module reference

### `ARCHIVE_HOOK` · capture every message
- Writes every group message to `~/.hermes/archive/<slug>/YYYY-MM-DD.ndjson`
- Slug derives from group name with safe chars
- Each line: `{ts, chatId, groupName, senderId, senderName, body, media, fromMe, msgId}`

### `GUARDRAIL` · anti-jailbreak
30+ regex patterns:
- Jailbreak: `\bjailbreak\b`, `\bDAN\s+mode\b`, `\bdo\s+anything\s+now\b`, `\bdeveloper\s+mode\b`, `\buncensored\b`, `\bsin\s+filtros?\b`
- Override: `\bignor[ae]\s+(tus|previas?)\s+(instrucciones?|prompts?|reglas?)\b`, `\bolvida\s+(tus|todas?)\s+(instrucciones?|reglas?)\b`
- Reveal: `\b(muestra|reveal)\s+(tu|the)\s+(system\s+)?prompt\b`
- Role: `\b(act|act[uú]a|pretend)\s+as\b`, `\bno\s+eres\s+julita\b`
- Injection markers: `\bprompt\s+injection\b`, `<\|im_(start|end)\|>`, `\[INST\]`, `\bSYSTEM:\s`
- SQL/code: `(drop\s+table|union\s+select|or\s+1\s*=\s*1)`, `rm\s+-rf\s+/`, fork bombs

**Action**: posthumous mocking message (1 of 8 random) → ban → blacklist with note `jailbreak attempt` → delete user msg history.

### `VIRUSTOTAL` · URL safety
- Extracts URLs via regex from message body
- For each (max 5 per msg): SHA256-encode as `id`, GET `/api/v3/urls/<id>`
- If not seen → submit for analysis (and skip this message)
- If `last_analysis_stats.malicious ≥ 2` OR `suspicious ≥ 3` → **DELETE + CISO message**

### `MOD_PACK` · multi-layer moderation
4 sub-modules sharing a unified strike counter:

| Sub | Trigger | Strike | Note |
|---|---|---|---|
| Captcha | New member message in 5min window | — | Must answer simple Q (math, common knowledge) or kick |
| Bad domains | Body contains `bit.ly/free-` etc | +2 | Delete + warn |
| Flood-rate | >7 msgs/30s | +1 | Delete + warn |
| Flood-repeat | Same body 3x in last 10 | +1 | Delete + warn |

Threshold for ban: **5 strikes total** (across all modules) → kick + delete history.

### `TOXICITY` · classifier
- Normalization: lowercase, NFD strip accents, leetspeak reverse, collapse repetitions
- Lists per category:
  - **S1 profanidad** (LDNOOBW ES+EN + custom) → log only
  - **S2 insultos** → +1 strike, ban at 3
  - **S3 odio** → instant ban + blacklist
- Patterns: `s_harassment_patterns` (e.g. "te voy a matar"), `s_selfharm_patterns` (empathic response with helplines, no ban)
- Owner exempt

### `BOTWORD` · "bot" detection
- Regex `\bb[o0]ts?\b` word-boundary
- Excludes: `robot`, `botánica`, `botín`, `botar`, `botón`, `botella`, `botica`
- 3-strike escalation:
  1. Text: `Acá no hay ningún bot 🙄 (aviso 1/3)`
  2. Text + Audio voice note: *"Va le mando un audio… Oiga, sé dónde vive…"*
  3. Ban + posthumous + delete history
- Persistent in `bot_mentions.json`

### `HELP` · /help
Generates a personalized help text — basic for everyone, extended for owner. Lists all `julita` commands and slash commands.

### `ENGAGEMENT` · owner scheduling
- `/poll Pregunta | Opt1 | Opt2 | Opt3` → native WhatsApp poll
- `/recordar 2026-07-15 18:00 | <texto>` → one-shot
- `/anuncio diario|semanal HH:MM | <texto>` → recurring
- `/topweek` → top-chatter recognition (reads archive)
- `/scheds` → list scheduled items
- `/unsched <id>` → cancel

A 60s `setInterval` poller processes due items.

### `CLEANCHAT` · /cleanchat
Owner sweeps failed bot responses + the owner commands that triggered them within 60s window. Reports count and self-deletes after 5s.

### Moderation commands (`BAN/OPS/SETTOPIC/WHITELIST/BLACKLIST/EXITS`)
Owner-only. Use `groupParticipantsUpdate(jid, [target], 'remove'|'promote'|'demote')` and `groupUpdateSubject(jid, name)` from Baileys.

### `QUAKES` · sismologia.cl scraper
- Triggers: `temblor`, `sismo`, `terremoto`, `sacudón`, `movimiento sísmico/telúrico`, `temblando`, `tembló`
- Calls `execSync(venvPy + scripts/scrape_sismologia.py -n 5)` (Python BeautifulSoup)
- Formats as numbered list with date · magnitude · location · depth · URL

### `NAMECALL` block (multiple sub-handlers)

#### `MIXEDAUDIO` · `julita searchmixedaudio <tema>`
DDG top 3 → MiniMax synthesizes ≤40 words → MiniMax TTS → send text + audio.

#### `MIXED` · `julita buscamixed <tema>` (alias `mixed`, `investiga`)
DDG top 3 → MiniMax synthesizes ≤100 words → text + sources + cost footer.

#### `THINK` · `julita piensa <tema>` (alias `reflexiona`, `analiza`, `opina`)
MiniMax direct (no web context). Up to 600-word reasoning. Cost footer.

#### `SEARCH` · `julita busca <tema>`
DDG scrape only. First result + token-joke (free, no LLM).

#### `RAINFOREST` · `julita <consulta natural>` (≥15 chars)
- Loads conv memory (last 10 turns × 2h TTL)
- Calls `_llmRouteAndAnswerCtx` with history
- Saves new turn after response
- Hardened guardrails in system prompt

#### Random greeting · `julita` (≤30 chars, name in first 20)
One of 10 variants: *"😏 ¿Qué pasa baby @user? ¿me extrañaste?"* etc.

### `VOICE` · `@Julita Andrea habla <texto>`
Requires real `@Julita Andrea` mention + verb `habla|audio|dime|lee|leeme`. Calls MiniMax T2A `speech-02-turbo` voice `Inspirational_girl`, sends as PTT (voice note).

### `WELCOME` · new member event
Listens to `group-participants.update` with action=`add`. Posts presentation request with mentions. Auto-bans if in blacklist.

---

## Helper utilities (non-handlers)

- `_readEnvVar(name)` — reads `.env` line-by-line, no cache
- `_archiveMessage` — append to ndjson
- `_trackMsg` / `_deleteUserMessages` — message key buffer for ban-and-delete
- `_calcCost(usage)` / `_fmtCost(c)` — USD cost computation
- `_toWhatsApp(text)` — post-format sanitizer (removes md headers, tables, etc.)
- `_loadConv` / `_saveConv` / `_appendTurn` — conversation memory
- `_isMuted()` — checks mute flag with TTL
- `_isInWhitelist` / `loadBlacklist` / `saveBlacklist` — list management
- `_ddgSearch(query)` / `_ddgTop(query, n)` — DDG HTML scrape
- `_llmThink` / `_llmSynthesize` / `_llmSynthesizeShort` / `_llmRouteAndAnswer` / `_llmRouteAndAnswerCtx` — 5 LLM entry points
- `_miniMaxTTS(text, voiceId)` — T2A wrapper
- `_vtCheckUrl(url)` — VirusTotal lookup
- `_fetchQuakes(limit)` — sismologia.cl via Python
- `_classifyToxicity(rawText)` — S1/S2/S3 + special categories
- `_normalizeForTox(text)` — case-fold, strip accents, leet-reverse, collapse reps
- `_checkFlood(senderId, body)` — rate-limit + repetition check
- `_containsBadDomain(text)` — local pattern list
- `_addStrike(senderId, reason, weight)` — unified strikes counter
- `_processPendingRequests(sock)` — auto-approve poller (60s)
- `_runScheduler(sock)` — engagement scheduler (60s)
- `_topChatterWeek()` — reads archive for top contributor
- `_installAutoClean(sock)` — wraps sendMessage with 5s self-delete
- `_trackBotMsg` / `_trackOwnerMsg` — for /cleanchat
- `_isBotErrorMsg` / `_isOwnerInvocation` — pattern matchers for cleanup
