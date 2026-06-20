# Changelog · JulIA Hermes Mod Bot

All notable changes documented chronologically. Latest first.

---

## [v1.20.0] — 2026-06-20 · Format guard + Cost transparency

### Added
- **`_toWhatsApp()` sanitizer** post-processes all LLM output: removes `#` headers, converts `**bold**` → `*bold*`, strips horizontal rules, kills markdown tables, removes decorative emojis.
- **`FORMAT_RULES`** block injected into all 5 LLM system prompts (Think, Synthesize, SynthesizeShort, RouteAndAnswer, RouteAndAnswerCtx) forbidding `#`, `**`, tables, emoji spam, preambles.
- **Real-time cost calculation** in USD for every LLM call: parses `usage` from MiniMax response, applies `$0.40/M input + $1.20/M output` pricing, shows footer like `💸 costo real: $0.00034 USD · 487 tokens (380/107) · MiniMax M2.7`.
- **`/cleanchat`** command (owner only) — sweeps bot's failed responses + the owner command that triggered each one (within 60s window). Bot keeps last 100 outbound msgs per chat with 1h TTL.
- **`autoclean`** wrapper on `sock.sendMessage` — error-pattern messages (🥲, 🌀, "no pude", "intenta de nuevo") self-delete after 5s.

### Changed
- `max_tokens` raised across all LLM calls (M2.7 is a reasoning model whose chain-of-thought eats budget): Think 1500→3500, Synthesize 400→2500, SynthesizeShort 200→1800, RouteAndAnswer 500→2500, RouteAndAnswerCtx 400→2500.
- LLM temperatures bumped down from 0.6/0.7 → 0.4 (less decoration).
- Fallback extraction: if `content` empty, use first 600 chars of `reasoning_content`.

---

## [v1.19.0] — 2026-06-20 · Sismo scraper via Python BS4

### Added
- `scripts/scrape_sismologia.py` — uses `BeautifulSoup` to parse `<table class="sismologia">` from sismologia.cl reliably.
- `beautifulsoup4` installed into hermes venv.
- `_fetchQuakes()` in bridge now `execSync` the Python script and parses JSON output (CSN data with date, magnitude, depth, location, URL).

### Removed
- JS-based HTML regex scraper (fragile).
- USGS GeoJSON fallback (CSN is more reliable now via BS4).

---

## [v1.18.0] — 2026-06-20 · Conversation memory + Identity hardening

### Added
- `_loadConv()` / `_saveConv()` / `_appendTurn()` — per-user-per-chat conversation memory.
- 10-turn cap + 2h TTL stored in `~/.hermes/whatsapp/conv/<chatId>_<senderId>.json`.
- `_llmRouteAndAnswerCtx()` — Rainforest router now receives conversation history.
- **Chile identity hardening**: all 5 LLM system prompts include `CHILE_BLOCK` forbidding voseo argentino (`tenés`, `sos`, `vos`, `probá`, `mirá`, `contame`) and mexicanismos (`neta`, `wey`, `chido`), enforcing neutral/Chilean Spanish.
- Updated `SOUL.md` with explicit "Vivo en Santiago de Chile" + prohibitions.

### Fixed
- Bot was responding in Argentine Spanish ("acá en Buenos Aires", "tenés", "probá") — now strictly Chilean.

---

## [v1.17.0] — 2026-06-19 · Engagement module

### Added
- `/poll Pregunta | Opt1 | Opt2 | Opt3` — native WhatsApp poll
- `/recordar YYYY-MM-DD HH:MM | texto` — one-shot reminder
- `/anuncio diario|semanal HH:MM | texto` — recurring announcement
- `/topweek` — recognize top-chatter of last 7 days
- `/scheds`, `/unsched <id>` — list/cancel scheduled items
- Background `setInterval` scheduler (60s) processes due items
- Persistence in `~/.hermes/whatsapp/scheduled.json`

---

## [v1.16.0] — 2026-06-19 · Moderation Pack (anti-flood + captcha + domains)

### Added
- **Anti-flood**: in-memory bucket per user, detects >7 msgs/30s OR same content ≥3 times in last 10 → strike + delete.
- **Bad-domains list**: `~/.hermes/whatsapp/bad_domains.json` with patterns (`bit.ly/free-`, `discord-nitro-free`, etc.) → auto-delete + strike +2.
- **CAPTCHA welcome**: new members get a math/general question, 5min TTL, kick on failure.
- **Unified strikes** (`strikes_unified.json`): all moderation modules feed one counter. Threshold = 5 → ban + delete history.

---

## [v1.15.0] — 2026-06-19 · VirusTotal URL scanner

### Added
- `_vtCheckUrl()` queries VirusTotal v3 API (`/api/v3/urls/<sha256>`).
- If URL not previously scanned, submits it for analysis.
- Threshold: `malicious ≥ 2` OR `suspicious ≥ 3` → delete message + post CISO message: *"🛡️ Como CISO de este gran grupo, detecté una amenaza. Acabo de salvarlos 😉"*
- `VT_API_KEY` stored in `~/.hermes/.env`.

---

## [v1.14.0] — 2026-06-19 · Toxicity Classifier + LDNOOBW

### Added
- Three-tier toxicity classification:
  - **S1 (profanidad)**: log only (mierda, fuck, joder, etc.)
  - **S2 (insultos)**: warn → 3 strikes → ban (idiota, retrasado, etc.)
  - **S3 (odio)**: instant ban + blacklist + delete (curated slurs)
- Special categories: **harassment patterns** (regex), **selfharm patterns** (empathic response with helplines).
- Normalization: lowercase, strip accents, leetspeak reverse (`0`→`o`, `@`→`a`, `$`→`s`), collapse repetitions.
- **LDNOOBW integration**: 68 ES + 403 EN words from [LDNOOBW GitHub](https://github.com/LDNOOBW/...) loaded at bridge startup into S1 list.

---

## [v1.13.0] — 2026-06-19 · Guardrail (anti-jailbreak)

### Added
- 30+ regex patterns detect jailbreak/prompt-injection: `DAN mode`, `do anything now`, `ignore instructions`, `system prompt`, `act as`, `[INST]`, `drop table`, `rm -rf /`, fork bombs, etc.
- On detection: post a posthumous mocking message (8 variants like *"🐀 @user ahora descansas con los peces rata"*), ban user, add to blacklist with note `jailbreak attempt`, delete message history.
- Owner exempt.

---

## [v1.12.0] — 2026-06-19 · Rainforest router + Voice

### Added
- **Rainforest 🌳**: handles `julita <consulta>` (non-command, ≥15 chars) by:
  1. Sending placeholder "🌳 Déjame pensar lo que me dices…"
  2. Calling MiniMax with hardened system prompt (guardrails + WhatsApp format rules)
  3. Routing intent (search/think/conversational)
- **Voice TTS** via MiniMax T2A `speech-02-turbo` with voice `Inspirational_girl`:
  - Trigger: `@Julita Andrea habla <texto>` (or `audio`, `dime`, `lee`)
  - Sends as PTT (voice note)
  - `ffmpeg` installed for mp3→opus conversion by Baileys

### Fixed
- Audio mimetype `audio/mp4` → `audio/mpeg` (matches MiniMax MP3 output).
- Voice ID `Spanish_NeutralMale` (invalid) → `Inspirational_girl` (valid catalog entry).

---

## [v1.11.0] — 2026-06-18 · Web Control Panel mega-update

### Added (panel cards)
- 🧠 **Brain neural network** (D3.js force-directed, anatomic SVG outline, EEG 4 channels)
- ❤️ **Heart** anatomic + ECG oscilloscope + HRV
- 🌗 **Circadian rhythm** 24h dial + mood timeline 6h
- 📊 **Daily pulse** (today vs 7-day average with delta arrows)
- 🎭 **Sentiment/polarization** per group with legend
- 🛡️ **Cybersecurity IDS console** (jailbreaks, bans, rejects, strikes, blacklist)
- ⚡ **Quick actions** (force render, selfcare, test DM, restart bridge, mute toggle)
- 🔍 **Archive search** with highlight + 7-day search
- 📡 **Live messages feed** (30 latest, refresh 10s)
- 🗓️ **Heatmap 7d × 24h** activity grid
- 🔗 **Top URLs** today with sender attribution
- 🏆 **Top chatters globales** with sentiment bars
- 📊 **Media stats** (text/image/audio/video breakdown)
- 🔥 **Topics of the day** (TF-IDF bigrams)
- 🤖 **Bot strikes** active counters
- 🚀 **Momentum horario** with end-of-day projection
- ⏱️ **Próximos jobs** countdown
- 😄 **Top emojis** today
- 📑 **Daily report download** (`/api/report?day=YYYY-MM-DD` → markdown)
- 📖 **Daily story narrative**
- ⚠️ **Risk users detector** (volume × negativity)
- 🎬 **What Julita did today** action counters
- 🎙 **Stream de conciencia** SSE live event feed

### Master fetch
- Consolidated all card data into single `/api/status` call every 10s.
- Each render wrapped in `try/catch` so one failure doesn't break others.
- Sticky synth bar with chip-style KPIs.
- Mobile-responsive grids.
- `livePulse` indicator (bottom-left) shows sync freshness.

---

## [v1.10.0] — 2026-06-18 · Bot-word detector

### Added
- Detect `\bb[o0]ts?\b` word-boundary regex with leetspeak (`b0t`).
- Excludes false positives: `robot`, `botánica`, `botín`, `botar`, `botón`, etc.
- 3-strike system:
  - Strike 1: `Acá no hay ningún bot 🙄 (aviso 1/3)`
  - Strike 2: text "Va le mando un audio…" + voice note "Oiga, sé dónde vive…" with empathic-but-firm tone
  - Strike 3: ban + posthumous + delete history
- Persistent counter in `~/.hermes/whatsapp/bot_mentions.json`.

---

## [v1.9.0] — 2026-06-18 · Selfcare (self-healing)

### Added
- `selfcare.sh` runs every 5min via systemd timer.
- Reads CPU/RAM/disk + service status + mood + errors_recent.
- Soft degradation: requires 2 consecutive ticks before action.
- Hard down (gateway/bridge inactive): immediate restart.
- Sends WhatsApp DM to owner: *"🌬️ Necesito respirar…"* before restart, then confirmation.
- Rate-limit: max one "breath" per 30min.
- Recovery verification after 15s.

---

## [v1.8.0] — 2026-06-17 · Archive system

### Added
- Every group message captured to `~/.hermes/archive/<slug>/YYYY-MM-DD.ndjson`.
- Daily render at 23:59 UTC produces markdown summary.
- Deterministic slash commands via `quick_commands`:
  - `/links [fecha]` — extract URLs
  - `/resumen [fecha]` — day summary per group
  - `/buscar <texto>` — full-text search
  - `/grupos` — list of active groups

---

## [v1.7.0] — 2026-06-17 · Moderation commands

### Added
- `/ban @user` — kick from group
- `/ops @user` (alias `/admin`) — promote to admin
- `/deops @user` (alias `/unadmin`) — demote
- `/settopic <nombre>` (alias `/setname`) — change group subject
- `/whitelist add|remove|list [@user]` — DM allowlist
- `/peligrosos add|remove|list [@user]` (alias `/blacklist`) — auto-ban on join
- `/salidas [N]` — last exit events
- Auto-welcome new members with mention list and presentation request.
- Auto-ban on welcome if member in blacklist.

---

## [v1.6.0] — 2026-06-17 · Whitelist DM access

### Added
- Dynamic `~/.hermes/whatsapp/allowlist.json` independent of config.yaml.
- LIDs supported via `expandWhatsAppIdentifiers()`.
- Owner can `/whitelist add @user` to grant DM access to non-owner users.

---

## [v1.5.0] — 2026-06-17 · Auto-approve pending requests

### Added
- 60s poller calls `sock.groupRequestParticipantsList()` in each group where Julita is admin.
- Auto-approves pending requests EXCEPT users in blacklist (auto-rejects them).
- Logs decisions as structured JSON events.

---

## [v1.0.0] — 2026-06-15 · Migration from OpenClaw to Hermes Agent

### Migration
- Resolved OpenClaw permission deadlock (`operator.read/write` scopes).
- Wiped `paired.json`, set `auth.mode: none`.
- Switched to Hermes Agent (Nous Research, MIT) with MiniMax-M2.7-highspeed primary + NVIDIA Llama-3.3-70b fallback.
- Identity locked via `~/.hermes/SOUL.md` ("Soy Julita Andrea, NO Hermes/Llama/Meta/MiniMax").
- Bridge written from scratch using `@whiskeysockets/baileys` for full handler control.

---

## [v0.x] — 2026-06-XX · Pre-migration history

OpenClaw with MiniMax + NVIDIA fallback. Lots of pain with operator permissions. Pre-history.

---

## Versioning

This project doesn't follow strict semver — releases are flagged by feature blocks (handlers, panel cards, classifiers). Each `[vX.Y.Z]` group documents a single coherent improvement landed in production.
