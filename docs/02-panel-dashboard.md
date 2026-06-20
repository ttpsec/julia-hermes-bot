# Panel Dashboard

Real-time web control panel on port `18888`. HMAC + password authenticated. SPA architecture with **master fetch** consolidating ~25 cards into a single `/api/status` call every 10s.

## Backend (`panel.py`)

Built on `aiohttp 3.x`. Single-process Python server reading state files + computing derived data.

### Endpoints

| Method | Path | Purpose |
|---|---|---|
| GET | `/` | Serves `index.html` |
| POST | `/api/login` | Password check → HMAC cookie |
| POST | `/api/logout` | Clear cookie |
| GET | `/api/status` | Mega-payload with all card data |
| GET | `/api/sse` | Server-Sent Events stream from bridge/gateway logs |
| GET | `/api/search?q=<text>` | Full-text search across last 7 days of archive |
| GET | `/api/report?day=YYYY-MM-DD` | Generate markdown daily report |
| POST | `/api/action` | Quick actions (force render/selfcare/restart bridge/test DM) |
| POST | `/api/mute` | Mute mode toggle with TTL |

### `/api/status` payload structure

```json
{
  "ts": 1781921450,
  "gateway": "active",
  "panel": "active",
  "bridge": { "status": "connected", "queueLength": 0, "uptime": ... },
  "archive": { "groups": [...] },
  "blacklist": { "count": N, "entries": [...] },
  "whitelist": { "count": N, "entries": [...] },
  "neural": { "agent": 12, "model": 8, ... },
  "health": [...20 timer ticks],
  "events": [...recent events],
  "conversations": [...parsed inbound+response pairs],
  "activity_per_hour": [24 ints],
  "latencies": [...response times],
  "vitals": {
    "cpu": 12.3, "ram": 18.0, "disk": 11.2,
    "load1": 0.05, "uptime_secs": 458550, "uptime_human": "5d 7h 22m",
    "bpm": 65, "mood_score": 100, "mood_emoji": "😊",
    "mood_reasons": [...], "errors_recent": 0, "msgs_per_min": 2.3
  },
  "memory_cloud": [{ w, c, weight }],
  "circadian": { hour, minute, hourly: [24 ints] },
  "mood_history": [{ t, s, e }],
  "quotes": [string, ...],
  "group_analytics": [{ name, msgs, sentiment, polarization, top, active_voices }],
  "latency": { count, avg, p50, p95, max },
  "topics": [{ topic, c }],
  "bot_strikes": [{ id, display, count }],
  "daily_pulse": { msgs, users, groups, sentiment, history_7d },
  "commands_24h": [{ cmd, count }],
  "alerts": [{ level, txt }],
  "live_messages": [{ ts, group, sender, text, pos, neg }],
  "heatmap": { days: [...], grid: [[...]] },
  "top_urls": [{ url, full_url, domain, count, senders }],
  "top_chatters": [{ id, name, msgs, groups, sentiment, pos, neg }],
  "media_stats": { total, kinds: [{ kind, count, pct }] },
  "daily_story": { text, msgs, delta },
  "risk_users": [{ id, name, msgs, groups, sentiment, risk }],
  "momentum": { hours: [24], today_msgs, current_hour, projection },
  "timer_jobs": [{ unit, label, next, left }],
  "top_emojis": [{ emoji, count }],
  "julita_actions": { archive_captured, inbound, responses, ... },
  "cyber_panel": { events, blacklist, threat_level, ... },
  "mute": { muted, until, reason }
}
```

---

## Frontend (`index.html`)

Single-file SPA. ~3000 lines. Renders all cards from a single API call.

### Layered architecture

1. **Cosmetic layer**: starfield canvas background + alerts toast stack + livePulse freshness indicator
2. **Hero header**: sticky synth bar with KPIs (cpu/ram/bpm/mood/uptime) + neural age + "Julita estado" natural-language synthesis
3. **Story protagonist**: actions today + daily narrative + cybersecurity IDS console
4. **Operational row**: momentum hourly + próximos jobs + quick actions/commands/alerts
5. **Data row**: pulso diario + sentimiento+polarización
6. **Live row**: search + live feed
7. **Analytics row**: heatmap 7d×24h + top URLs + top chatters + media stats + top emojis
8. **Brain visualization**: neural network (D3.js) + EEG canvas + memory cloud + impulses
9. **Heart visualization**: ECG oscilloscope + HRV + anatomic heart SVG
10. **Health vitals row**: heart/mood/energy/cpu/ram/disk
11. **System data**: conversations stream + healthcheck history + groups + events

### Master fetch pattern

```js
let _MASTER_LAST_STATUS = null;
async function masterFetch() {
  const r = await fetch('/api/status', { credentials: 'include' });
  const d = await r.json();
  _MASTER_LAST_STATUS = d;
  const tryRun = (fn, ...args) => { try { fn(...args); } catch(e) { console.warn(...); } };
  if (d.vitals)         tryRun(updateSynthesis, d.vitals);
  if (d.memory_cloud)   tryRun(renderMemCloud, d.memory_cloud);
  if (d.circadian)      tryRun(drawCircadian, d.circadian);
  // ... 25 renders
}
setInterval(masterFetch, 10_000);
```

### Visual effects
- **Stargield**: 3 parallax canvas layers (60+40+20 stars), twinkle sinusoidal
- **D3 force-directed brain**: 18 nodes (agent, model, tools, memory, sessions, skills, archive, gateway, bridge, whatsapp, moderation, welcome, blacklist) with anatomic positions
- **EEG canvas**: 4 channels (α/β/θ/γ) continuous animation, amplitude proportional to neural activity
- **Synapse bolts**: zigzag SVG paths between nodes on real events
- **Traveling impulses**: animated dots along link curves with light trail
- **ECG oscilloscope**: PQRST simulation synced to bpm
- **Cinema mode**: full-screen brain takeover
- **Mute toggle**: switch UI with countdown
- **Toast alerts**: severity-colored (warn/alert/info) with sound option

---

## Master visual themes

```css
--bg: #03050a       /* deep space */
--bg2: #0a0d18      /* secondary panel */
--neon: #00ffaa     /* julita green */
--amber: #ffc857    /* warnings */
--danger: #ff3860   /* critical */
--dim: #73809c      /* muted text */
--fg: #d7dee8       /* default text */
--mono: 'SF Mono', 'JetBrains Mono', Menlo, monospace
```

---

## Quick actions (POST `/api/action`)

```js
runAction('render_archive')    // systemctl start hermes-archive-render.service
runAction('selfcare')          // systemctl start hermes-selfcare.service
runAction('clear_strikes')     // truncate bot_mentions.json
runAction('test_dm')           // bridge /send → owner JID with test text
runAction('restart_bridge')    // pkill bridge.js → gateway respawns it
```

Mute toggle is a separate POST to `/api/mute`:
```js
muteFor(15)   // minutes
muteFor(60)
muteFor(240)
unmute()
```
