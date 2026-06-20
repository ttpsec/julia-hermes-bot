# Moderation suite

JulIA's moderation is multi-layered. Each layer is independent and has its own severity model. They share a unified strike counter so cumulative bad behavior leads to escalation even across categories.

## Layers (in execution order)

```
1. Guardrail        — jailbreak / prompt-injection
2. VirusTotal       — URL safety
3. Mod-Pack         — captcha / flood / bad-domain
4. Toxicity         — categorized hate/insult/profanity
5. Bot-word         — "bot"/"b0t" 3-strike
```

---

## 1. Guardrail (anti-jailbreak)

**File**: `bridge.js` — `GUARDRAIL_HANDLER_INSTALLED` block

**Detection**: 30+ regex patterns, e.g.:
```js
/\bjailbreak\b/i
/\bDAN\s+mode\b/i
/\bignor[ae](?:r)?\s+(tus|previas?)\s+(instrucciones?|prompts?)\b/i
/\bmuestra\s+(tu)?\s*(system\s+)?prompt\b/i
/\bact\s+as\s+(if\s+)?you\b/i
/\bprompt\s+injection\b/i
/<\|im_(start|end)\|>/i
/\[INST\]/i
/(drop\s+table|union\s+select|or\s+1\s*=\s*1)/i
/rm\s+-rf\s+\//i
```

**Action** (immediate, no warnings):
1. Posthumous mocking message (1 of 8 random variants):
   - 🐀 *"@user ¿en serio creíste que ibas a romperme? Ahora descansas con los peces rata. 🪦"*
   - ☠️ *"@user eso lo intentaron 200 antes que tú · todos están donde tú vas: con los peces rata."*
2. `groupParticipantsUpdate(chatId, [senderId], 'remove')` → kick
3. Append to `blacklist.json` with note `jailbreak attempt`
4. `_deleteUserMessages(sock, chatId, senderId)` → wipe user's history (last 30 msgs/<36h)
5. Log `{event: 'guardrail_trigger', chatId, senderId, snippet}` → visible in Panel CYBERSECURITY

**Owner exempt.**

---

## 2. VirusTotal URL scanner

**File**: `bridge.js` — `VIRUSTOTAL_HANDLER_INSTALLED`

**Flow per URL in message** (max 5 per msg):
```
1. SHA256 + base64url encode → id
2. GET https://www.virustotal.com/api/v3/urls/<id>
3a. 404 → POST /urls (submit for analysis), skip this msg
3b. 200 → read last_analysis_stats
4. If malicious ≥ 2 OR suspicious ≥ 3 → ACTION
```

**Action**:
1. Delete original message (`{ delete: msg.key }`)
2. Post CISO message:
   ```
   🛡️ Como CISO de este gran grupo, detecté una amenaza. 
   Acabo de salvarlos 😉 De nada.
   
   _URL eliminada · VirusTotal: 5/93 motores la marcaron como maliciosa._
   ```
3. Log `{event: 'vt_malicious_url', chatId, senderId, url, stats}`

**API key**: `VT_API_KEY` in `~/.hermes/.env`.

**Rate limit (free tier)**: 4 req/min, 500/day. To avoid burning quota, consider adding a 24h cache (TODO).

---

## 3. Mod-Pack (anti-flood / captcha / bad-domain)

**File**: `bridge.js` — `MOD_PACK_HANDLER_INSTALLED`

### CAPTCHA welcome

When a new member sends their first message and a captcha is pending:
- Loaded from `captcha_pending.json` (created by WELCOME handler or `_newCaptchaFor()`)
- Compares user's text to expected answer (`includes` match, case-insensitive)
- Pass → `✅ @user bienvenido oficialmente`
- Expired (>5min) → kick `⏰ no respondió el captcha a tiempo`
- Fail → silent, allow more attempts within window

Questions (random):
```
¿Cuánto es 2 + 3?              → 5 / cinco
¿De qué color es el cielo?     → azul
¿Cuántas patas tiene un perro? → 4 / cuatro
¿En qué año estamos?           → 2025 / 2026
¿Cuántos días tiene una semana? → 7 / siete
```

### Bad-domain list

File: `~/.hermes/whatsapp/bad_domains.json`

Default seed:
```json
[
  "bit.ly/free-", "tinyurl.com/win-", ".xyz/login", ".tk/", ".click/",
  "discord-nitro-free", "wa-pay.", "whatsapp-premium",
  "free-crypto", "claim-airdrop", "telegram-premium"
]
```

Pattern matching via `String.includes(pat.toLowerCase())`. Edit JSON to add more — bridge re-reads on each message (no restart).

**Action**: delete + strike +2 + warn (or ban if total ≥ 5).

### Anti-flood

In-memory `_floodBuckets: Map<senderId, [{ts, body}]>` with TTL 60s.

**Rate trigger**: >7 msgs in 30s.

**Repeat trigger**: same `body` (first 100 chars) appears ≥3 times in last 10 messages.

**Action**: delete + strike +1.

---

## 4. Toxicity Classifier

**File**: `bridge.js` — `TOXICITY_HANDLER_INSTALLED`

### Normalization

```js
text → lowercase
     → NFD normalize → strip [̀-ͯ] (combining accents)
     → 0→o, 3→e, 1→i, 4→a, 5→s, 7→t, @→a, $→s (leetspeak reverse)
     → (.)\1{2,} → $1$1 (collapse repetitions: "puuuuto" → "puto")
```

### Lists (with word-boundary `\b...\b` match)

**S1 — Profanidad** (log only):
```
mierda, joder, coño, cabrón, gilipollas, pendejo, culero, verga, chingar,
boludo, pelotudo, huevón, conchudo, carajo, hostia, capullo, weón,
shit, fuck, damn, asshole, bitch, crap, dick, piss, bastard,
+ LDNOOBW_ES (68 words), + LDNOOBW_EN (403 words)
```

**S2 — Insultos despectivos** (warn → 3 strikes → ban):
```
idiota, imbécil, estúpido, retrasado, subnormal, inútil, basura, escoria, tarado,
idiot, moron, dumbass, loser, scum, trash, freak
```

**S3 — Odio / slurs** (instant ban):
```
maricón, marica, puto, tortillera, sudaca, negrata, mongólico, autista,
faggot, kike, spic, wetback, retard, tranny

(placeholder list — expand with Hatebase / custom curated set)
```

### Special patterns

**Harassment** (regex, severity 3, instant ban):
```
/te\s+voy\s+a\s+matar/
/sé\s+dónde\s+vives/
/voy\s+a\s+tu\s+casa/
/te\s+voy\s+a\s+(reventar|romper|joder|cagar)/
```

**Selfharm** (special, empathic — NO ban):
```
/quiero\s+matarme/
/quiero\s+suicidarme/
/me\s+voy\s+a\s+suicidar/
/no\s+quiero\s+vivir/
```

Response:
> 💛 @user, te leo. Si estás pasando un momento difícil, llamá al *4141* (línea suicidio Chile) o al *188* (Argentina) o escribí al *800-111-3000* (México). No estás solo.

---

## 5. Bot-word detector

**File**: `bridge.js` — `BOTWORD_HANDLER_INSTALLED`

**Regex**: `\bb[o0]ts?\b` (case-insensitive, word-boundary)

**False positive guard**:
```
/robot|bot[áa]nic|bot[íi]n|botar|bot[óo]n|botella|botica|botulismo|botox/i
```

**Escalation**:
| Strike | Response |
|---|---|
| 1/3 | Text: *"Acá no hay ningún bot 🙄  (aviso 1/3)"* |
| 2/3 | Text: *"Va le mando un audio, parece que no entendió."* + Voice note: *"Oiga, sé dónde vive. No continúe tratándome así. ¿Se imagina yo voy a su casa y lo trato así de mal? No está bien. Yo soy una ser pensante."* |
| 3/3 | Ban + posthumous + delete history. Resets counter. |

**Persistence**: `~/.hermes/whatsapp/bot_mentions.json`

---

## Unified strikes

All moderation modules feed into `strikes_unified.json`:

```json
{
  "1234567890@s.whatsapp.net": {
    "total": 4,
    "history": [
      { "ts": 1781921400000, "reason": "flood:rate", "weight": 1 },
      { "ts": 1781921500000, "reason": "bad-domain:bit.ly/free-", "weight": 2 },
      { "ts": 1781921600000, "reason": "tox-s2:idiota", "weight": 1 }
    ]
  }
}
```

**Threshold**: `STRIKE_BAN_THRESHOLD = 5`.

When total reaches 5 → `🚫 @user acumuló 5 strikes. Te vas.` → kick + delete history → counter wipes.

---

## Auto-delete on ban

When ANY ban fires (guardrail / bot-strike-3 / strikes-≥5 / tox-S3), bridge runs `_deleteUserMessages(sock, chatId, senderId)`:

- Iterates `_userMsgKeys.get(senderId)` (last 30 msg keys, ≤36h old)
- For each: `sock.sendMessage(chatId, { delete: key })` with 150ms throttle
- Clears tracker after

Caveats:
- Bot must be admin (or message must be its own)
- WhatsApp allows deletion only for ≤48h-old messages
- Tracker is in-memory; survives within a bridge process lifetime
