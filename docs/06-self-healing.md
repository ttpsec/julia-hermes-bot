# Self-healing infrastructure

JulIA monitors herself and recovers from degraded states without human intervention. Three systemd timers ensure subsystems stay alive and consistent.

## 1. Selfcare (every 5 minutes)

**File**: `~/scripts/selfcare.sh`
**Timer**: `~/.config/systemd/user/hermes-selfcare.timer` (OnUnitActiveSec=5min)
**Log**: `~/.hermes/logs/selfcare.log`

### Metrics collected

```bash
CPU=$(top -bn2 -d 0.5 | awk '/^%Cpu/{c=int($2+$4)} END{print c}')  # smoothed
RAM=$(free | awk '/^Mem:/{printf("%d", $3/$2*100)}')
DISK=$(df -P / | awk 'NR==2{gsub("%","",$5);print $5}')
GATEWAY_ACTIVE=$(systemctl --user is-active hermes-gateway)
BRIDGE_PID=$(pgrep -f 'whatsapp-bridge/bridge.js' | head -1)
BRIDGE_HTTP=$(curl -fsS -o /dev/null -w '%{http_code}' http://127.0.0.1:3000/health)
ERRORS_1H=$(awk -v cutoff="$(date -u -d '1 hour ago' +%s)" '... ERROR|Exception ...' gateway.log)
MOOD=$(curl --header X-Auth-Token=... http://localhost:18888/api/status | jq .vitals.mood_score)
```

### Trigger conditions

| Condition | Type | Streak required |
|---|---|---|
| Gateway not active | Hard down | 1 (immediate) |
| Bridge process missing | Hard down | 1 (immediate) |
| CPU ≥ 90% | Soft degradation | 2 consecutive |
| RAM ≥ 92% | Soft degradation | 2 consecutive |
| Disk ≥ 95% | Soft degradation | 2 consecutive |
| Bridge HTTP non-200 | Soft degradation | 2 consecutive |
| Errors_recent ≥ 20 | Soft degradation | 2 consecutive |
| Mood ≤ 25 | Soft degradation | 2 consecutive |

### Action sequence on trigger

1. Owner DM via bridge `/send`:
   > 🌬️ Necesito respirar un momento… detecté <razones>. Me reinicio en 10s y vuelvo.
2. Sleep 10s
3. Restart components:
   - Gateway down / errors high / mood low / CPU high → `systemctl restart hermes-gateway`
   - Bridge HTTP broken but process exists → `kill <bridge_pid>` (gateway respawns)
   - Panel HTTP down → `systemctl restart hermes-panel`
4. Sleep 15s
5. Verify recovery
6. Owner DM:
   - OK → `🌿 Listo, respiré profundo. Reinicié: <componentes>. Aquí sigo.`
   - Partial → `⚠️ Respiré pero algo sigue raro. Échale un ojo.`

### Rate limit

Max one "breath" per 30 min (stored in `~/.hermes/selfcare.last`).

---

## 2. Healthcheck (every 10 minutes)

**File**: `~/scripts/healthcheck.sh`
**Timer**: `hermes-healthcheck.timer` (OnUnitActiveSec=10min)
**Log**: `~/.hermes/logs/healthcheck.log`

Verifies subsystem integrity beyond just service liveness:

1. Gateway responding to `/health`
2. Bridge responding to `/health`
3. Archive ndjson actively growing (today's file not empty)
4. **Blacklist not empty if backup exists** → restore from `.before-empty.<ts>.json` if accidentally wiped
5. No critical JS errors in last `bridge.log` lines

On critical failure → owner DM + restart attempt.

---

## 3. Archive render (daily 23:59 UTC)

**File**: `~/scripts/render_archive.py`
**Timer**: `hermes-archive-render.timer` (OnCalendar=*-*-* 23:59:00)
**Output**: `~/.hermes/archive/<group>/YYYY-MM-DD.md` (markdown summary of the day's ndjson)

Runs the daily catalog generator that condenses raw ndjson into readable markdown reports.

---

## Bridge-level auto-clean (in-process)

**File**: `bridge.js` — `AUTOCLEAN_INSTALLED`

Wraps `sock.sendMessage`:

```js
sock.sendMessage = async function(jid, content, opts) {
  const result = await _origSend(jid, content, opts);
  const txt = content?.text || '';
  if (_shouldAutoClean(txt) && result?.key) {
    setTimeout(() => sock.sendMessage(jid, { delete: result.key }), 5000);
  }
  return result;
};
```

`_shouldAutoClean(text)` matches patterns:
```js
/no pude/i, /no puedo/i, /no encontr[eé]/i, /hubo un glitch/i, /intenta de nuevo/i,
/no\s+pude\s+(traer|sintetizar|grabar|generar)/i, /no\s+respondi[oó]/i,
/sin coincidencias/i, /sin datos/i,
/^🥲/, /^🌀/, /^🤔/
```

Any bot message matching these patterns self-deletes 5s after sending — keeps chat clean of transient errors.

Logged as `{event: 'autoclean', jid, snippet}`.

---

## `/cleanchat` (owner-on-demand)

Manual sweep that runs through the last 100 bot msgs (tracked in `_botMsgsByChat`) and deletes those matching error patterns. Also deletes the owner command that triggered each, if within 60s.

```
/cleanchat → "🧹 limpieza: 12 bot · 8 comandos · clean en 5s"
```

The report itself self-deletes after 5s.

---

## Mute mode (manual / temporary)

Owner can pause Julita's responses via panel toggle or HTTP:

```bash
curl -X POST http://localhost:18888/api/mute \
  -d '{"action":"mute","minutes":60}'
```

Writes to `~/.hermes/whatsapp/mute.json`:
```json
{ "muted": true, "until": 1781925000, "reason": "manual" }
```

Bridge's `_isMuted()` checks this on every incoming message. If muted, message is silently dropped before reaching the gateway. Auto-expires at `until`.
