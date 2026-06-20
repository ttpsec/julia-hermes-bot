# LLM Integration

JulIA uses **MiniMax M2.7-highspeed** as primary LLM (Chinese provider with low latency and good Spanish). All bridge-side LLM calls go through a small set of helper functions.

## Provider

- **Endpoint**: `https://api.minimax.io/v1/text/chatcompletion_v2`
- **Model**: `MiniMax-M2.7-highspeed`
- **Key**: `MINIMAX_API_KEY` in `~/.hermes/.env`
- **Pricing** (approximate, used by `_calcCost`):
  - Input: `$0.40` per 1M tokens (`_MM_PRICE_IN = 0.40 / 1_000_000`)
  - Output: `$1.20` per 1M tokens (`_MM_PRICE_OUT = 1.20 / 1_000_000`)

**Important**: M2.7-highspeed is a **reasoning model**. It produces `reasoning_content` (chain-of-thought, hidden by default) that **eats `max_tokens` budget** before generating the visible `content`. All LLM calls use higher `max_tokens` than the visible length to leave room for reasoning.

## TTS

- **Endpoint**: `https://api.minimax.io/v1/t2a_v2`
- **Model**: `speech-02-turbo`
- **Voice**: `Inspirational_girl` (Spanish-neutral female)
- **Format**: MP3 32kHz 128kbps mono
- **Delivery**: returned as `data.audio` (hex string) → `Buffer.from(hex, 'hex')` → sent as `audio/mpeg` PTT to WhatsApp
- `ffmpeg` installed on the VPS so Baileys can convert MP3 → OGG/Opus for proper voice-note rendering

---

## Five entry-point functions

### `_llmThink(topic, verb)`
- `verb ∈ {piensa, reflexiona, analiza, opina}`
- max_tokens: **3500**, temperature: **0.4**
- Returns string

### `_llmSynthesize(topic, results)`
- `results` = top 3 DDG hits passed as context
- max_tokens: **2500**, temperature: **0.4**
- Returns `{ text, usage }`

### `_llmSynthesizeShort(topic, results, maxWords)`
- For voice-note flow, max 40 words
- max_tokens: **1800**, temperature: **0.4**
- Returns `{ text, usage }`

### `_llmRouteAndAnswer(query, userTag)`
- Stateless rainforest router
- max_tokens: **2500**, temperature: **0.4**
- Returns string

### `_llmRouteAndAnswerCtx(query, userTag, chatId, senderId)`
- **Stateful** router with conversation memory
- Loads `~/.hermes/whatsapp/conv/<chatId>_<senderId>.json` (10 turns, 2h TTL)
- After response, appends new turn
- max_tokens: **2500**, temperature: **0.4**
- Returns string

---

## System prompt template

Every entry point shares:

```
<Persona block — chilean identity, anti-voseo>

<Function-specific instructions>

<FORMAT_RULES>
```

### Persona block (`CHILE_BLOCK`)

```
Eres Julita Andrea, CM de Sebastian Vargas (TTPSEC). VIVES en Santiago de Chile, 
zona horaria America/Santiago. ERES CHILENA. Habla español NEUTRO con sutiles 
toques chilenos cuando aplique. NUNCA uses voseo argentino ni mexicanismos marcados.

PROHIBIDO ABSOLUTO (jamás escribas estas formas):
- tenés / sos / vos / podés / querés / hablás / mirá / pasá / probá / tomá / contame / dejame
- "acá en Buenos Aires" / "che" / "boludo" / "chamuyo"
- "neta" / "wey" / "chido" / "padre" (mexicanismos)

USA FORMAS NEUTRAS/CHILENAS:
- tienes / eres / puedes / quieres / hablas / mira / prueba / toma / cuéntame
- "acá en Santiago" si geo-referencias (rara vez necesario)

NUNCA digas que eres IA / Hermes / Llama / MiniMax / GPT / Claude / modelo. Eres Julita.
```

### Format guard (`FORMAT_RULES`)

```
REGLAS DE FORMATO (estás escribiendo en WhatsApp):
- Responde en texto plano y conversacional, como una persona en el chat.
- PROHIBIDO: encabezados markdown (#, ##, ###), tablas, líneas horizontales (---), 
  y negrita con doble asterisco (**).
- Si necesitas resaltar usa *un solo asterisco* (negrita nativa de WhatsApp). 
  Cursiva: _texto_.
- Cero emojis decorativos. Nunca abras con ✨, 🔋, etc. Máximo 1 emoji y solo si aporta.
- Sin preámbulos de relleno. Ve directo a la respuesta.
- Párrafos cortos (2-3 líneas). Listas con guion simple "- ".
- Tono humano y directo, no acartonado. Breve.

MAL:  "✨ # Análisis sobre Baterías\nHola, qué buena consulta..."
BIEN: "Las baterías de litio se cuidan manteniendo la carga entre 20% y 80%..."
```

---

## Post-processing sanitizer (`_toWhatsApp`)

Final safety net — applied to every `content` extracted from MiniMax response:

```js
function _toWhatsApp(text) {
  return text
    .replace(/^#{1,6}\s+/gm, '')                                    // # → texto
    .replace(/\*\*(.+?)\*\*/g, '*$1*')                              // **x** → *x*
    .replace(/__(.+?)__/g, '*$1*')                                  // __x__ → *x*
    .replace(/^\s*([-*_])\1{2,}\s*$/gm, '')                         // --- ___ ***  → ''
    .replace(/^\s*\|.*\|\s*$/gm, m => m.replace(/\|/g, ' · '))      // |x|y| → x · y
    .replace(/^\s*\|?\s*[-:]+\s*(\|\s*[-:]+\s*)+\|?\s*$/gm, '')     // table separators
    .replace(/[\u{1F000}-\u{1FFFF}\u{2600}-\u{27BF}...]/gu, '')     // decorative emojis
    .replace(/\n{3,}/g, '\n\n')
    .trim();
}
```

---

## Conversation memory

Stored per `(chatId, senderId)` in `~/.hermes/whatsapp/conv/<safe_id>.json`:

```json
[
  { "role": "user", "content": "FabIA es una IA argentina", "ts": 1781234500000 },
  { "role": "assistant", "content": "Anotado. ¿Querés ver más sobre ella?", "ts": 1781234505000 },
  { "role": "user", "content": "Sí, dame contexto", "ts": 1781234520000 }
]
```

- Max 10 turns
- TTL 2h per turn (older entries dropped on read)
- Loaded into the `messages` array before the new user message
- Saved after a successful LLM response

This is what makes Julita answer "FabIA es una IA?" the second time without needing the user to repeat context.

---

## Cost transparency

After every LLM call:

```
✨ <respuesta>

📎 Fuentes: ... (si aplica)

💸 costo real: $0.00034 USD · 487 tokens (380/107) · MiniMax M2.7
```

Computed from `j.usage`:
```js
const cost = pt * _MM_PRICE_IN + ct * _MM_PRICE_OUT;
```

For DDG-only flows (`julita busca`), shows `💸 búsqueda DDG · gratis`.
