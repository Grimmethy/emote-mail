# Emote image prompts

The v1 **emote library**: 24 prompts, one per **tag**, for generating the recurring
**avatar** in its expressive/communicative states. See
[ADR-0003](../docs/adr/0003-avatar-visual-identity.md) (visual identity) and
[CONTEXT.md](../CONTEXT.md) for the vocabulary.

Each prompt is built from two tokens so the avatar stays consistent and your personal
appearance never lives in this public file:

- `{{CHARACTER_SHEET}}` — your real avatar description, from
  `prompts/character-sheet.local.md` (gitignored). The *consistency anchor*.
- `{{STYLE}}` — the shared style constants below. Identical in every prompt.

## How to use

1. Fill in `character-sheet.local.md` (copy from `character-sheet.example.md`).
2. Find-and-replace `{{CHARACTER_SHEET}}` and `{{STYLE}}` with their values
   (or let the assembly tooling inject them) before sending a prompt to your image
   generator.
3. Generate, then save each image to your local emote library folder named exactly
   by its **tag** (e.g. `greeting.png`). Only 3–5 are used per email; build the whole
   set once.

## Shared style — `{{STYLE}}`

> minimal black line-art illustration, a single clean consistent line weight, pure
> flat white background, no shading, no gradients, no fill color, square 1:1 framing,
> character centered and shown from the waist up, generous negative space, simple and
> uncluttered, friendly modern cartoon style, consistent character design across the
> whole set

Optional: if you later decide on one accent color (see ADR-0003), append
`, with a single accent color of <COLOR> used sparingly` to `{{STYLE}}` — keep it
identical across all 24 so the set stays cohesive.

## Negative prompt (use with every generation)

> text, words, letters, numbers as labels, watermark, signature, multiple colors,
> heavy shading, gradients, busy or detailed background, extra fingers, deformed
> hands, inconsistent face, photorealism

## Consistency workflow

Line art drifts less than other styles, but still anchor it:

1. Generate `greeting` first and treat the result you like as **canon**.
2. Use that image as a character/style reference (img2img, reference image, or
   "same character as the reference, identical face and outfit") for the other 23.
3. Reject any output whose face, hair, or signature item doesn't match canon —
   consistency matters more than a single great pose.

## Tag taxonomy (v1)

| # | tag | filename | function group |
|---|-----|----------|----------------|
| 1 | `greeting` | `greeting.png` | Opening |
| 2 | `welcome` | `welcome.png` | Opening |
| 3 | `explaining` | `explaining.png` | Presenting |
| 4 | `key-point` | `key-point.png` | Presenting |
| 5 | `presenting` | `presenting.png` | Presenting |
| 6 | `thinking` | `thinking.png` | Presenting |
| 7 | `celebrating` | `celebrating.png` | Positive |
| 8 | `excited` | `excited.png` | Positive |
| 9 | `agreeing` | `agreeing.png` | Positive |
| 10 | `approving` | `approving.png` | Positive |
| 11 | `grateful` | `grateful.png` | Positive |
| 12 | `proud` | `proud.png` | Positive |
| 13 | `reassuring` | `reassuring.png` | Relational |
| 14 | `supportive` | `supportive.png` | Relational |
| 15 | `laughing` | `laughing.png` | Relational |
| 16 | `wink` | `wink.png` | Relational |
| 17 | `curious` | `curious.png` | Reflective |
| 18 | `confused` | `confused.png` | Reflective |
| 19 | `concerned` | `concerned.png` | Reflective |
| 20 | `apologizing` | `apologizing.png` | Reflective |
| 21 | `handshake-deal` | `handshake-deal.png` | Business |
| 22 | `numbers` | `numbers.png` | Business |
| 23 | `scheduling` | `scheduling.png` | Business |
| 24 | `sign-off` | `sign-off.png` | Closing |

---

## The prompts

Each prompt below is: `{{CHARACTER_SHEET}}, <pose & expression>. {{STYLE}}`

### Opening

**1. `greeting`** — _Use for:_ first beat / saying hello. _Alt:_ "Avatar waving hello."
> {{CHARACTER_SHEET}}, smiling warmly and raising one hand in a friendly wave hello. {{STYLE}}

**2. `welcome`** — _Use for:_ warm openers, invitations. _Alt:_ "Avatar with arms open in welcome."
> {{CHARACTER_SHEET}}, smiling with both arms opened wide in a warm welcoming gesture. {{STYLE}}

### Presenting

**3. `explaining`** — _Use for:_ general body paragraphs, walking through something. _Alt:_ "Avatar explaining with an open-hand gesture."
> {{CHARACTER_SHEET}}, mid-sentence, gesturing with one open hand while explaining, engaged friendly expression. {{STYLE}}

**4. `key-point`** — _Use for:_ the one thing that matters most. _Alt:_ "Avatar raising a finger to make a point."
> {{CHARACTER_SHEET}}, raising one index finger to emphasize an important point, focused confident expression. {{STYLE}}

**5. `presenting`** — _Use for:_ introducing an attachment, option, or item. _Alt:_ "Avatar gesturing toward something presented."
> {{CHARACTER_SHEET}}, turned slightly and gesturing with an open upturned hand toward empty space at their side, as if presenting something. {{STYLE}}

**6. `thinking`** — _Use for:_ considerations, "here's how I see it." _Alt:_ "Avatar thinking, hand on chin."
> {{CHARACTER_SHEET}}, one hand resting on the chin, looking slightly upward in thought, considering. {{STYLE}}

### Positive

**7. `celebrating`** — _Use for:_ wins, good news, milestones. _Alt:_ "Avatar celebrating with arms raised."
> {{CHARACTER_SHEET}}, both arms raised in the air in celebration, big joyful smile. {{STYLE}}

**8. `excited`** — _Use for:_ enthusiasm, eager anticipation. _Alt:_ "Avatar looking excited and enthusiastic."
> {{CHARACTER_SHEET}}, leaning forward energetically with wide eyes and an enthusiastic open-mouth smile. {{STYLE}}

**9. `agreeing`** — _Use for:_ confirmations, "sounds good." _Alt:_ "Avatar giving a thumbs up."
> {{CHARACTER_SHEET}}, giving a confident thumbs up with a friendly smile. {{STYLE}}

**10. `approving`** — _Use for:_ sign-offs on a plan, "looks right." _Alt:_ "Avatar making an OK sign, nodding."
> {{CHARACTER_SHEET}}, making an 'OK' hand sign and nodding with an approving smile. {{STYLE}}

**11. `grateful`** — _Use for:_ thanks, appreciation. _Alt:_ "Avatar with hand on heart, grateful."
> {{CHARACTER_SHEET}}, one hand placed over the heart with a warm sincere grateful expression and a slight bow of the head. {{STYLE}}

**12. `proud`** — _Use for:_ presenting your own work, confidence. _Alt:_ "Avatar standing proud, hands on hips."
> {{CHARACTER_SHEET}}, standing tall with hands on hips and a confident proud smile. {{STYLE}}

### Relational

**13. `reassuring`** — _Use for:_ "don't worry," calming. _Alt:_ "Avatar with calm reassuring open palm."
> {{CHARACTER_SHEET}}, calm gentle expression, one open palm extended in a reassuring 'it's okay' gesture. {{STYLE}}

**14. `supportive`** — _Use for:_ encouragement, backing someone. _Alt:_ "Avatar giving an encouraging gesture."
> {{CHARACTER_SHEET}}, leaning in slightly with an encouraging gesture and a warm supportive smile. {{STYLE}}

**15. `laughing`** — _Use for:_ jokes, light moments. _Alt:_ "Avatar laughing genuinely."
> {{CHARACTER_SHEET}}, head tilted back with eyes closed, laughing genuinely. {{STYLE}}

**16. `wink`** — _Use for:_ playful asides, inside jokes. _Alt:_ "Avatar winking playfully."
> {{CHARACTER_SHEET}}, giving a playful wink with a small grin. {{STYLE}}

### Reflective

**17. `curious`** — _Use for:_ questions, "I'm wondering." _Alt:_ "Avatar looking curious, head tilted."
> {{CHARACTER_SHEET}}, head tilted to one side with one eyebrow raised, curious interested expression. {{STYLE}}

**18. `confused`** — _Use for:_ "I'm not sure I follow," clarifying. _Alt:_ "Avatar looking puzzled, scratching head."
> {{CHARACTER_SHEET}}, scratching the side of the head with one hand, puzzled expression with a slightly furrowed brow. {{STYLE}}

**19. `concerned`** — _Use for:_ delivering a problem gently. _Alt:_ "Avatar looking concerned."
> {{CHARACTER_SHEET}}, slight frown with one hand lightly touching the cheek, concerned thoughtful expression. {{STYLE}}

**20. `apologizing`** — _Use for:_ "sorry about that," owning a miss. _Alt:_ "Avatar apologizing sheepishly."
> {{CHARACTER_SHEET}}, sheepish apologetic expression, one hand raised slightly with the palm out and the head tilted in apology. {{STYLE}}

### Business

**21. `handshake-deal`** — _Use for:_ agreements, closing, partnerships. _Alt:_ "Avatar extending a hand for a handshake."
> {{CHARACTER_SHEET}}, extending one hand forward for a handshake with a professional friendly smile. {{STYLE}}

**22. `numbers`** — _Use for:_ figures, results, performance. _Alt:_ "Avatar gesturing to an upward trend line."
> {{CHARACTER_SHEET}}, gesturing with one open hand toward a simple upward-trending line chart beside them. {{STYLE}}

**23. `scheduling`** — _Use for:_ dates, meetings, deadlines. _Alt:_ "Avatar pointing to a calendar."
> {{CHARACTER_SHEET}}, pointing toward a simple calendar icon beside them with an organized expression. {{STYLE}}

### Closing

**24. `sign-off`** — _Use for:_ the final beat / goodbye. _Alt:_ "Avatar waving goodbye warmly."
> {{CHARACTER_SHEET}}, turned slightly as if departing, giving a gentle farewell wave with a warm closing smile. {{STYLE}}
