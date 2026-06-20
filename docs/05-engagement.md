# Engagement module

Owner-only commands for community moderation activities: polls, scheduled reminders, recurring announcements, member recognition.

## Storage

`~/.hermes/whatsapp/scheduled.json` — single array of items:

```json
[
  {
    "id": "lqcvxr9z3a",
    "type": "reminder",
    "chatId": "120363426674772469@g.us",
    "when": 1781928000000,
    "text": "⏰ Charla de Carla sobre Zero Trust en IA LATAM",
    "repeat": null
  },
  {
    "id": "lqfxhmaa2b",
    "type": "recurring",
    "chatId": "120363426674772469@g.us",
    "when": 1781920500000,
    "text": "📋 Resumen semanal: revisar el archivo de la semana",
    "repeat": "semanal",
    "time": "17:00"
  }
]
```

## Commands

### `/poll Pregunta | Opt1 | Opt2 | Opt3`

Creates a **native WhatsApp poll** (no scheduler involved):
```js
sock.sendMessage(chatId, {
  poll: { name: question, values: opts.slice(0,12), selectableCount: 1 }
})
```

Examples:
```
/poll ¿Cuándo agendamos la próxima reunión? | Lunes 18h | Martes 18h | Miércoles 18h
/poll ¿Mejor tema para el próximo webinar? | Zero Trust | OT Security | Threat Hunting | Cloud
```

### `/recordar YYYY-MM-DD HH:MM | texto`

One-shot reminder (UTC time):
```
/recordar 2026-07-15 18:00 | Charla de Carla sobre Zero Trust en IA LATAM
```

Bridge response: `✅ recordatorio programado · id=lq3xyz · 2026-07-15 18:00 UTC`

After firing, the item is removed from `scheduled.json`.

### `/anuncio diario|semanal HH:MM | texto`

Recurring announcement:
```
/anuncio diario 09:00 | ☀️ Buenos días comunidad. Compartan sus proyectos
/anuncio semanal 17:00 | 📋 Es viernes — comparte tu logro de la semana
```

- **diario**: fires every day at the given UTC hour
- **semanal**: fires every Friday at the given UTC hour (configurable in code via `rec.dow` 0..6)

After firing, the item is **NOT removed** — `_nextRecurrence()` re-computes the next `when` and the loop continues.

### `/topweek` (alias `/topsemanal`)

Reads the last 7 days of `~/.hermes/archive/<groups>/YYYY-MM-DD.ndjson`, counts msgs per `senderId`, picks the top:

```
🏆 Miembro más activo de la semana

@JuanPerez con 247 mensajes. ¡Aplausos!
```

The user is mentioned (`mentions: [top.id]`) so they get the notification.

### `/scheds`

Lists current schedule items:
```
📅 Programados:

• lq3xyz · 2026-07-15 18:00 UTC · ⏰ Charla de Carla
• lqfx9z · 2026-06-26 17:00 UTC (semanal) · 📋 Resumen semanal
• lqkkma · 2026-06-21 09:00 UTC (diario) · ☀️ Buenos días
```

### `/unsched <id>`

Cancels a scheduled item by id.

---

## Scheduler internals

```js
setInterval(() => {
  if (typeof sock !== 'undefined' && sock.ws.readyState === 1) {
    _runScheduler(sock).catch(() => {});
  }
}, 60_000);
```

`_runScheduler(sock)`:
1. Reads `scheduled.json`
2. For each item where `when <= Date.now()`:
   - If `type === 'topweek'`: computes top chatter, posts recognition
   - Else: posts `it.text` to `it.chatId`
3. If `repeat`: re-computes next occurrence via `_nextRecurrence()` and updates `when` in place
4. Else: removes item from array
5. Logs `{event: 'sched_fired', id, type, chatId}`
6. Writes back to file
