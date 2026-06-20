# JulIA — Hermes Mod Bot

> WhatsApp Community Manager + Moderation Bot powered by Hermes Agent + MiniMax + Baileys.
> Operates as **Julita Andrea**, persona-stable identity, full Spanish (Chilean neutral).
> Web Control Panel · LLM routing · Toxicity classifier · Self-healing · Voice TTS · URL safety.

![status](https://img.shields.io/badge/status-production-success)
![handlers](https://img.shields.io/badge/handlers-42-blue)
![panel](https://img.shields.io/badge/panel-25%2B%20cards-purple)
![lang](https://img.shields.io/badge/lang-Spanish_CL-yellow)

---

## 🧬 What is this?

JulIA (Julita Andrea) is a **WhatsApp Community Manager bot** that acts as a person rather than a bot. She runs across multiple chat communities (IA LATAM, Cyberseguridad, Sochisi) and provides:

- **Conversational AI** with memory and persona stability (Chilean Spanish neutral)
- **Moderation suite** (jailbreak guardrail, toxicity classifier, anti-flood, blacklist, VirusTotal URL scan)
- **Engagement tools** (polls, scheduled announcements, top-chatter recognition)
- **Self-healing** (auto-detects degradation, restarts itself, notifies owner)
- **Web Control Panel** (real-time dashboards: brain visualization, vitals, cybersecurity IDS, sentiment analysis, mood timeline)
- **Voice synthesis** (MiniMax T2A `Inspirational_girl`)
- **Real-time data sources** (sismologia.cl scraper, DuckDuckGo search, VirusTotal)

The bot has **42 active handlers** in `bridge.js` and a **25+ card dashboard** at port 18888.

---

## 🗺 Architecture overview

```
┌──────────────┐         ┌──────────────┐         ┌──────────────┐
│  WhatsApp    │◄────────►   Bridge     │◄────────►   Gateway    │
│  (Baileys)   │ messages │  (Node.js)   │  events  │   (Python)   │
└──────────────┘         └──────┬───────┘         └──────┬───────┘
                                │                        │
                  ┌─────────────┴─────────┐              │
                  │                       │              │
              ┌───▼───┐              ┌────▼────┐   ┌────▼─────┐
              │ DDG   │              │MiniMax  │   │ Hermes   │
              │ /VT   │              │ LLM+TTS │   │ Agent    │
              └───────┘              └─────────┘   └──────────┘

           Persistence: ndjson archive · JSON state files
           Observability: panel.py (aiohttp) → :18888
```

See **[ARCHITECTURE.md](ARCHITECTURE.md)** for full diagrams.

---

## ✨ Key features

### Moderation (42 active handlers)

| Module | Severity | Action |
|---|---|---|
| **Guardrail** | Critical | Detects jailbreak/prompt injection → instant ban + blacklist + delete |
| **Toxicity Classifier** | S1/S2/S3 | Categorized hate/insult/profanity (LDNOOBW + custom lists) |
| **Bot-word detector** | 3-strike | "Bot" / "b0t" mentions → strike 1/2/3 → ban + voice note |
| **VirusTotal URL scan** | Auto-delete | Every URL checked → if malicious ≥2 engines → "CISO detected threat" |
| **Bad-domains list** | Auto-delete | Local pattern list (`bit.ly/free-`, `discord-nitro-free`, etc.) |
| **Anti-flood** | Rate+repeat | >7 msgs/30s OR same msg 3x → strike + delete |
| **CAPTCHA welcome** | Verify | New members must answer simple math/general question in 5min |
| **Unified strikes** | 5→ban | All modules feed one counter; 5 → kick + delete history |
| **Auto-approve** | Background | Pending group join requests auto-approved (unless in blacklist) |

### Conversational AI (LLM routing)

| Command | Path | Description |
|---|---|---|
| `@Julita Andrea <texto>` | Hermes Agent | Full conversational with web/terminal tools |
| `julita <texto largo>` | Rainforest | LLM with 10-turn conv memory (2h TTL), routes by intent |
| `julita busca <tema>` | DDG scrape | Top result, no LLM |
| `julita piensa <tema>` | MiniMax direct | Reasoning ≤600 words |
| `julita buscamixed <tema>` | DDG + LLM | Web context + 100-word synthesis + sources |
| `julita searchmixedaudio <tema>` | DDG + LLM + TTS | Web + 40-word synthesis + voice note |
| `julita habla <texto>` (with @ mention) | MiniMax TTS | Voice note (Inspirational_girl voice) |

### Engagement
- `/poll Pregunta | Opt1 | Opt2 | Opt3` → native WhatsApp poll
- `/recordar YYYY-MM-DD HH:MM | texto` → one-shot reminder
- `/anuncio diario|semanal HH:MM | texto` → recurring announcement
- `/topweek` → top-chatter of the week recognition
- `/scheds`, `/unsched <id>` → manage scheduled items

### Self-healing
- **Selfcare** (every 5min): CPU/RAM/mood/errors check → restarts gateway if degraded
- **Healthcheck** (every 10min): verify all subsystems, restore blacklist if emptied
- **Archive render** (daily 23:59 UTC): ndjson → markdown report

### Web Control Panel (port 18888)
HMAC-authenticated dashboard with:
- 🧠 Neural network visualization (D3.js force-directed)
- ❤️ ECG + HRV
- 🌗 Circadian rhythm + mood timeline
- 📊 Daily pulse (today vs 7-day avg)
- 🎭 Sentiment + polarization per group
- 🛡️ Cybersecurity IDS console
- 🔍 Archive search
- 📡 Live message feed
- 🏆 Top chatters
- 🔥 Topics of the day
- 🔗 Top URLs
- 📑 Daily markdown report download
- ⚡ Quick actions (force render, selfcare, test DM, restart bridge)
- 🔇 Mute mode toggle (15min/1h/4h)

---

## 📁 Project layout

```
~/.hermes/
├── hermes-agent/                 # Hermes core (Python)
│   ├── gateway/                  # message routing
│   ├── scripts/whatsapp-bridge/  # Baileys bridge (Node.js)
│   │   └── bridge.js             # ⭐ 42 handlers + helpers
│   └── venv/                     # Python venv
├── panel/                        # Web Control Panel
│   ├── panel.py                  # ⭐ aiohttp backend
│   └── index.html                # ⭐ SPA dashboard
├── whatsapp/                     # Persistent state
│   ├── allowlist.json            # DM whitelist
│   ├── blacklist.json            # Banned users
│   ├── bot_mentions.json         # Bot-word strikes
│   ├── strikes_unified.json      # Cross-module strikes
│   ├── tox_strikes.json          # Toxicity strikes
│   ├── bad_domains.json          # Malicious domain patterns
│   ├── scheduled.json            # Polls/reminders/anuncios
│   ├── conv/                     # Per-user conversation memory
│   ├── ldnoobw_es.txt            # LDNOOBW spanish wordlist
│   ├── ldnoobw_en.txt            # LDNOOBW english wordlist
│   ├── captcha_pending.json      # CAPTCHA verifications
│   ├── exits.json                # Group exit log
│   ├── mute.json                 # Mute flag with TTL
│   └── session/                  # Baileys auth state
├── archive/                      # ndjson per group per day
│   └── <group-slug>/YYYY-MM-DD.ndjson
├── logs/
│   ├── gateway.log               # Hermes Python logs
│   ├── bridge.log                # Baileys + handler events
│   └── selfcare.log              # Self-healing audit
├── SOUL.md                       # Julita identity (LLM grounding)
└── config.yaml                   # Hermes + WhatsApp config

~/scripts/
├── selfcare.sh                   # 5-min self-healing
├── healthcheck.sh                # 10-min integrity check
├── render_archive.py             # Daily MD render
├── archive_links.sh              # /links command backend
├── archive_resumen.sh            # /resumen
├── archive_buscar.sh             # /buscar
├── archive_grupos.sh             # /grupos
└── scrape_sismologia.py          # CSN scraper

~/.config/systemd/user/
├── hermes-gateway.service        # Main agent
├── hermes-panel.service          # Web panel
├── hermes-selfcare.timer         # 5-min ticks
├── hermes-healthcheck.timer      # 10-min ticks
└── hermes-archive-render.timer   # Daily 23:59 UTC
```

---

## 🚀 Quick start

JulIA runs on a Linux VPS as the `openclaw` user with **systemd user services**.

### Status check
```bash
systemctl --user is-active hermes-gateway hermes-panel
curl -sk http://127.0.0.1:3000/health    # bridge
curl -sk http://127.0.0.1:18888/         # panel
```

### Restart services
```bash
systemctl --user restart hermes-gateway
systemctl --user restart hermes-panel
```

### Logs
```bash
tail -f ~/.hermes/logs/gateway.log
tail -f ~/.hermes/logs/bridge.log
tail -f ~/.hermes/logs/selfcare.log
```

### Configure
- **Identity**: edit `~/.hermes/SOUL.md` (Chilean-Spanish, name, role, prohibitions)
- **Config**: `~/.hermes/config.yaml` (model, DM/group allowlists, require_mention)
- **API keys**: `~/.hermes/.env` (`MINIMAX_API_KEY`, `NVIDIA_API_KEY`, `VT_API_KEY`)
- **Domain blacklist**: `~/.hermes/whatsapp/bad_domains.json`
- **Bad words**: `~/.hermes/whatsapp/ldnoobw_es.txt` (+ `_en.txt`)

---

## 📚 Documentation

- **[ARCHITECTURE.md](ARCHITECTURE.md)** — full system diagrams (data flow, moderation pipeline, self-healing)
- **[CHANGELOG.md](CHANGELOG.md)** — evolution of features over time
- **[docs/01-bridge-handlers.md](docs/01-bridge-handlers.md)** — every bridge handler in detail
- **[docs/02-panel-dashboard.md](docs/02-panel-dashboard.md)** — panel cards, API endpoints
- **[docs/03-llm-integration.md](docs/03-llm-integration.md)** — MiniMax integration, prompts, format guard
- **[docs/04-moderation.md](docs/04-moderation.md)** — toxicity, guardrail, blacklist, anti-flood
- **[docs/05-engagement.md](docs/05-engagement.md)** — polls, scheduler, recognition
- **[docs/06-self-healing.md](docs/06-self-healing.md)** — selfcare, healthcheck, autoclean

---

## 🔒 Security

- **Owner-only commands**: `/ban`, `/ops`, `/whitelist`, `/peligrosos`, `/poll`, `/recordar`, etc.
- **Identity protection**: jailbreak attempts banned + blacklisted (`Guardrail`)
- **Output sanitization**: WhatsApp formatting enforced via prompt + post-processor
- **Conversation memory**: per-user-per-chat, 2h TTL, never shared across users
- **API keys**: `.env` file, not in source
- **Panel auth**: HMAC token + password (`secrets.json`)
- **UFW restricted**: SSH + panel only from owner IP range

---

## ⚖ License

Private. All rights reserved · TTPSEC SPA.

---

## 🤖 Made by

[TTPSEC SPA 🛡️](https://ttpsec.com) — Sebastián Vargas, **Chile**
