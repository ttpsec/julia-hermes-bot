# Architecture · JulIA Hermes Mod Bot

Full visual reference of the system. All diagrams are Mermaid (render on GitHub natively).

---

## 1. High-level system

```mermaid
flowchart TB
  subgraph WAcloud["WhatsApp Cloud"]
    WA[WhatsApp]
  end

  subgraph VPS["VPS · Ubuntu (systemd user services)"]
    direction TB

    subgraph Bridge["Bridge Layer · Node.js"]
      BJS["bridge.js<br/>42 handlers"]
      BJS -.- LDNO[LDNOOBW lists]
      BJS -.- BAD[bad_domains.json]
      BJS -.- BL[blacklist.json]
      BJS -.- WL[allowlist.json]
      BJS -.- CONV[conv memory]
      BJS -.- STR[unified strikes]
    end

    subgraph Gateway["Gateway · Python (hermes-agent)"]
      GW[gateway.py<br/>routing + sessions]
      AG[Hermes Agent<br/>terminal+web tools]
    end

    subgraph Panel["Web Panel · Python aiohttp"]
      PN[panel.py<br/>25+ cards]
      PHTML[index.html<br/>SPA D3+Canvas]
    end

    subgraph SelfHeal["Self-healing · systemd timers"]
      SC[selfcare.sh<br/>every 5min]
      HC[healthcheck.sh<br/>every 10min]
      AR[render_archive.py<br/>daily 23:59 UTC]
    end

    subgraph Storage["Persistence"]
      ARC[archive/ndjson<br/>per group per day]
      LOG[logs/<br/>gateway/bridge/selfcare]
      SCHED[scheduled.json<br/>polls + reminders]
    end
  end

  subgraph External["External APIs"]
    MM[MiniMax<br/>LLM + TTS]
    DDG[DuckDuckGo<br/>HTML]
    VT[VirusTotal<br/>v3 API]
    CSN[sismologia.cl]
    USGS[USGS GeoJSON]
  end

  WA <==>|"messages.upsert<br/>send/delete"| BJS
  BJS <==>|"/messages<br/>/send"| GW
  GW <-->|"agent loop"| AG
  AG -->|"web/term tools"| External
  BJS -->|"direct LLM"| MM
  BJS -->|"scrape"| DDG
  BJS -->|"URL safety"| VT
  BJS -->|"sismos"| CSN
  CSN -.->|"fallback"| USGS
  BJS -->|"archive"| ARC
  BJS -->|"logs"| LOG
  BJS -->|"polls/reminders"| SCHED
  PN -->|"reads"| Storage
  PN -->|"controls"| Gateway
  SC -->|"poll status"| Gateway
  HC -->|"verify"| Storage
  AR -->|"daily MD"| ARC

  classDef stor fill:#0a3d2e,stroke:#0f6,color:#fff
  classDef ext fill:#2a1e3d,stroke:#a6f,color:#fff
  class Storage,ARC,LOG,SCHED stor
  class External,MM,DDG,VT,CSN,USGS ext
```

---

## 2. Message lifecycle

```mermaid
sequenceDiagram
  autonumber
  participant U as User in group
  participant BR as bridge.js
  participant TR as Trackers<br/>(msg keys + conv mem)
  participant H as Handler chain
  participant LLM as MiniMax
  participant GW as Gateway

  U->>BR: WhatsApp message
  BR->>TR: _trackMsg(senderId, msg.key)
  BR->>BR: _archiveMessage() → ndjson
  BR->>H: route through handlers (priority order)

  Note over H: Order matters
  H->>H: GUARDRAIL? (jailbreak)
  H->>H: VIRUSTOTAL? (URL scan)
  H->>H: MOD_PACK? (flood, bad domain)
  H->>H: TOXICITY? (S1/S2/S3)
  H->>H: BOTWORD? (3-strike)
  H->>H: HELP / OPS / BAN / WHITELIST / SETTOPIC (commands)
  H->>H: QUAKES? (sismo questions)
  H->>H: NAMECALL block:<br/>MIXEDAUDIO → MIXED → THINK → SEARCH → RAINFOREST
  H->>H: VOICE? (@julita habla)
  H->>H: WELCOME? (new members)

  alt Handler matched
    H->>LLM: maybe call (if intent needs reasoning)
    LLM-->>H: response + usage
    H->>BR: sendMessage (wrapped by autoclean)
    BR->>U: reply
  else No match
    BR->>GW: forward to gateway queue
    GW->>LLM: full Hermes Agent loop
    LLM-->>GW: agent response
    GW->>BR: /send
    BR->>U: reply
  end
```

---

## 3. Moderation pipeline

```mermaid
flowchart LR
  IN[Incoming message] --> A[Archive<br/>+ track msg key]
  A --> G{Guardrail<br/>jailbreak?}
  G -->|YES| GB[Ban + blacklist<br/>+ delete msgs<br/>+ posthumous burn]
  G -->|no| VT{VirusTotal<br/>URL malicious?}
  VT -->|YES| VTD[Delete + CISO msg<br/>+ strike +2]
  VT -->|no| BD{Bad domain<br/>local list?}
  BD -->|YES| BDD[Delete + strike +2]
  BD -->|no| FL{Flood?<br/>>7/30s or repeat}
  FL -->|YES| FLD[Delete + strike +1]
  FL -->|no| TX{Toxicity<br/>classify}
  TX -->|S3 odio/harass| TX3[Ban + blacklist<br/>+ delete history]
  TX -->|S2 insulto| TX2[Warn + strike+1]
  TX -->|S1 profanidad| TX1[Log only]
  TX -->|special selfharm| TXSH[Empathic msg<br/>+ helplines]
  TX -->|none| PASS[Continue]
  FLD --> CHECK
  BDD --> CHECK
  TX2 --> CHECK
  CHECK{Strikes ≥ 5?}
  CHECK -->|YES| BAN5[Ban + delete history]
  CHECK -->|no| PASS

  PASS --> NXT[Next handler]

  classDef ban fill:#5a1818,stroke:#f55,color:#fff
  classDef warn fill:#5a4a18,stroke:#fa5,color:#fff
  classDef ok fill:#185a3a,stroke:#5f5,color:#fff
  class GB,VTD,BDD,TX3,BAN5 ban
  class FLD,TX2,TX1 warn
  class PASS,NXT,TXSH ok
```

---

## 4. LLM routing tree

```mermaid
flowchart TD
  M[julita <texto>] --> P{Pattern match}
  P -->|julita busca <X>| DDG[DDG scrape only<br/>$0 LLM cost]
  P -->|julita piensa <X>| LLM1[MiniMax direct<br/>≤600 words]
  P -->|julita buscamixed <X>| LLM2[DDG context + LLM<br/>~100 words + sources]
  P -->|julita searchmixedaudio <X>| LLM3[DDG + LLM 40w + TTS<br/>voice note]
  P -->|julita habla <X> w/ mention| TTS[MiniMax T2A only]
  P -->|julita conversa larga| RF[Rainforest:<br/>load conv memory<br/>10 turns × 2h TTL]
  P -->|julita corto| RND[Random greeting<br/>10 variants]

  RF --> LLM4[MiniMax with history<br/>guardrails + format guard]
  LLM1 & LLM2 & LLM3 & LLM4 --> SAN[Format sanitizer<br/>_toWhatsApp]
  SAN --> SEND[Send + cost footer]
  SEND --> COST[💸 $0.000XX USD · N tokens]

  classDef llm fill:#1e3a5f,stroke:#5af,color:#fff
  classDef cheap fill:#1e4a2a,stroke:#5f5,color:#fff
  class LLM1,LLM2,LLM3,LLM4,RF llm
  class DDG,RND cheap
```

---

## 5. Self-healing flow

```mermaid
sequenceDiagram
  participant T as systemd timer (5min)
  participant S as selfcare.sh
  participant SYS as services
  participant WA as WhatsApp (owner DM)

  T->>S: trigger
  S->>SYS: read CPU/RAM/disk/gateway/bridge/mood/errors_1h
  S->>S: classify state

  alt Hard down (gateway/bridge inactive)
    S->>WA: "🌬️ Necesito respirar… reinicio en 10s"
    S->>S: sleep 10s
    S->>SYS: systemctl restart hermes-gateway
    S->>S: wait 15s
    S->>SYS: verify recovery
    alt Recovery OK
      S->>WA: "🌿 Listo, respiré. Reinicié: gateway"
    else Recovery partial
      S->>WA: "⚠️ Algo sigue raro"
    end
  else Soft degradation (CPU>90, mood<25, errors>20)
    S->>S: increment streak counter
    alt Streak ≥ 2
      S->>WA: pre-breath message
      S->>SYS: restart needed components
    else Streak 1
      S->>S: log, wait next tick
    end
  else Healthy
    S->>S: reset streak, log
  end
```

---

## 6. Panel data flow

```mermaid
flowchart TB
  subgraph Browser["Web Browser"]
    SPA[index.html SPA]
    SPA --> MF[masterFetch every 10s]
  end

  subgraph Server["panel.py · aiohttp :18888"]
    AUTH[HMAC middleware]
    ST[/api/status]
    SR[/api/search]
    REP[/api/report]
    ACT[/api/action]
    MUTE[/api/mute]
    SSE[/api/sse stream]
  end

  subgraph Data["Data sources"]
    ND[archive/*.ndjson]
    LOGS[logs/]
    BL[blacklist.json]
    WL[allowlist.json]
    BOT[bot_mentions.json]
    STR[strikes_unified.json]
    PROC[/proc/stat,meminfo]
  end

  MF --> AUTH
  AUTH --> ST
  ST --> ND
  ST --> LOGS
  ST --> BL
  ST --> WL
  ST --> BOT
  ST --> STR
  ST --> PROC

  SPA --> SR
  SR --> ND

  SPA --> REP
  REP --> ND

  SPA --> ACT
  ACT -->|systemctl| Server

  SPA --> MUTE
  MUTE --> WA[whatsapp/mute.json]

  SPA --> SSE
  SSE --> LOGS
```

---

## 7. Storage map (filesystem)

```mermaid
flowchart TB
  H[~/.hermes/]
  H --> SOUL[SOUL.md<br/>identity grounding]
  H --> CFG[config.yaml<br/>model + policies]
  H --> ENV[.env<br/>API keys]

  H --> HA[hermes-agent/]
  HA --> GWP[gateway/]
  HA --> WAB[scripts/whatsapp-bridge/]
  WAB --> BJS[bridge.js<br/>⭐ 42 handlers]
  HA --> VENV[venv/<br/>python3 deps]

  H --> PN[panel/]
  PN --> PPY[panel.py]
  PN --> PHTML[index.html]
  PN --> SEC[secrets.json<br/>HMAC + password]

  H --> WA[whatsapp/]
  WA --> ALW[allowlist.json]
  WA --> BLK[blacklist.json]
  WA --> BTM[bot_mentions.json]
  WA --> STR[strikes_unified.json]
  WA --> TOX[tox_strikes.json]
  WA --> BAD[bad_domains.json]
  WA --> SCH[scheduled.json]
  WA --> MUT[mute.json]
  WA --> EXT[exits.json]
  WA --> LDE[ldnoobw_es.txt]
  WA --> LDN[ldnoobw_en.txt]
  WA --> CAP[captcha_pending.json]
  WA --> CONV[conv/<br/>per-user-chat hilos]
  WA --> SESS[session/<br/>baileys auth]

  H --> ARC[archive/]
  ARC --> GRP[<group-slug>/]
  GRP --> NDJ[YYYY-MM-DD.ndjson]

  H --> LOG[logs/]
  LOG --> GLOG[gateway.log]
  LOG --> BLOG[bridge.log]
  LOG --> SCLOG[selfcare.log]
```

---

## 8. Service topology (systemd user)

```mermaid
gantt
  title Cadence of background services
  dateFormat HH:mm
  axisFormat %H:%M

  section Gateway
  hermes-gateway.service (always on)           :active, gw, 00:00, 24h

  section Panel
  hermes-panel.service (always on)             :active, pn, 00:00, 24h

  section Selfcare
  Tick 1: degradation check                    :sc1, 00:00, 1m
  Tick 2                                       :sc2, 00:05, 1m
  Tick 3                                       :sc3, 00:10, 1m
  ... every 5 min                              :sc4, 00:15, 1m

  section Healthcheck
  Tick 1: subsystem integrity                  :hc1, 00:00, 1m
  Tick 2                                       :hc2, 00:10, 1m
  ... every 10 min                             :hc3, 00:20, 1m

  section Archive Render
  Daily 23:59 UTC render                       :crit, ar, 23:59, 5m
```

---

## 9. Handler priority chain (bridge.js)

```mermaid
flowchart TB
  M[messages.upsert event] --> AR[ARCHIVE_HOOK<br/>write to ndjson]
  AR --> TR[track msg.key]
  TR --> NEW[Not from me?]
  NEW -->|no| END[skip]
  NEW -->|yes| OWN{Is owner?}

  OWN -->|yes| OWNHND[Owner commands:<br/>/ban /ops /whitelist /poll<br/>/recordar /anuncio /cleanchat /mute...]

  OWN -->|no| GUARD[GUARDRAIL]
  GUARD --> VT[VIRUSTOTAL]
  VT --> MODPACK[MOD_PACK<br/>captcha/flood/baddomain]
  MODPACK --> TOX[TOXICITY S1/S2/S3]
  TOX --> BOT[BOTWORD 3-strike]
  BOT --> HELP[HELP]
  HELP --> QK[QUAKES]
  QK --> NMBLK[Namecall block]

  NMBLK --> SX[searchmixedaudio]
  SX --> MX[buscamixed]
  MX --> TH[piensa]
  TH --> SR[busca]
  SR --> RF[rainforest<br/>conv memory]
  RF --> RND[random greeting<br/>≤30 chars]

  RND --> VOICE[VOICE w/ @mention]
  VOICE --> ALLOW[allowlist filter]
  ALLOW -->|no match| END
  ALLOW -->|pass| WL[require_mention check]
  WL --> QUEUE[push to gateway queue]
```

---

## 10. Voice (TTS) pipeline

```mermaid
sequenceDiagram
  participant U as User
  participant BR as bridge.js
  participant MM as MiniMax T2A
  participant FF as ffmpeg
  participant WA as WhatsApp

  U->>BR: "@Julita Andrea habla hola"
  BR->>BR: match VOICE_HANDLER regex
  BR->>MM: POST /v1/t2a_v2<br/>model=speech-02-turbo<br/>voice=Inspirational_girl<br/>format=mp3
  MM-->>BR: { data.audio: hex }
  BR->>BR: Buffer.from(hex, 'hex')
  BR->>WA: sendMessage{audio, mimetype=audio/mpeg, ptt=true}
  WA->>FF: convert mp3 → ogg/opus
  FF-->>WA: voice note
  WA-->>U: 🔊 PTT
```
