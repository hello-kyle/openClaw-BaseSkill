---
name: ai-image-generation
description: Generate images via a unified interface across multiple models (DALL·E, Imagen, Gemini, Flux, Midjourney, SDXL) — pick the right model for the look, build the prompt, manage seeds and aspect ratios. Use when the user asks for "an image of", a thumbnail, a hero illustration, concept art, or product mockups that don't exist yet as photography.
---

# ai-image-generation

Different models have different strengths. `ai-image-generation` picks the right one, builds a structured prompt, and iterates with deterministic seeds so revisions don't lose what was working.

## When to use

- Original imagery for posts, marketing, products.
- Concept exploration before committing to an illustration brief.
- Backgrounds, textures, mockup contents.
- Stylized illustrations where stock photos don't fit.

## When NOT to use

- Photographs of real people, events, or products you don't own → use real photography.
- Anything that misrepresents reality (deepfakes, false attribution).
- Iconography meant to be system-precise — draw vectors.

## Model selection

| Model | Strong at | Weak at |
|---|---|---|
| **DALL·E 3** | Following text instructions literally; reasonable typography (short words). | Photorealism; complex anatomy. |
| **Imagen 3** | Photorealism; rich colors; good faces. | Surreal / abstract concepts. |
| **Gemini Image** | Composition control; mixed real+illustrative. | Fine artistic style. |
| **Flux 1.1 Pro** | Clean photography, product shots, in-canvas text. | Some artistic styles. |
| **Midjourney v6/v7** | Style, aesthetics, painterly looks. | Following exact instructions. |
| **SDXL / open models** | Custom fine-tunes; full control. | Out-of-the-box polish. |

Pick by **the look**, not by brand familiarity.

## Prompt anatomy

Build prompts as ordered sections, not free prose:

1. **Subject.** "A barn owl mid-flight" — what's in frame.
2. **Action / pose.** "wings spread, descending toward a wheat field".
3. **Style / medium.** "oil painting, impressionist brushwork" or "studio photography, 50mm prime, f/1.8".
4. **Composition.** "centered, low angle, rule of thirds, leading lines toward the horizon".
5. **Lighting.** "golden hour, side-lit, soft shadows".
6. **Color / mood.** "warm palette, ochre and rust, cinematic".
7. **Negative / exclusions.** "no text, no people, no logos".

## Workflow

1. **Confirm: realistic, illustrated, or stylized?** This decides the model.
2. **Lock the aspect ratio.** 1:1 / 16:9 / 9:16 / 3:2 — match the destination.
3. **Draft the prompt.** Use the anatomy above. Be specific about lighting and composition.
4. **First render: 4 variations, fixed seeds.** Pick the most-promising.
5. **Iterate.** Hold the seed, change one element at a time. Don't rewrite the whole prompt.
6. **Upscale + clean.** Final pass through an upscaler if needed. Spot-fix artifacts in an editor.

## Aspect ratio cheat sheet

- **1:1** social square (1024 × 1024).
- **16:9** YouTube thumbnail / web hero (1792 × 1024).
- **9:16** TikTok / Reels / Stories (1024 × 1792).
- **3:2** classic photography (1536 × 1024).
- **2:3** Pinterest / book cover (1024 × 1536).

## Prompt tactics

- **Specific > general.** "Brutalist concrete library at dusk" beats "library at night".
- **One subject in focus.** Multi-subject prompts tend to merge / mangle.
- **Lighting first, color second.** Lighting drives mood far more than palette.
- **Camera language for realism.** "85mm portrait lens, f/1.4, eye-level".
- **Painter language for illustration.** "Studio Ghibli-inspired, watercolor, soft outlines" (but only if you have rights to draw on that style).

## Text in images

- DALL·E and Flux can do short text; the others struggle.
- Even on capable models: 1–3 words max, common fonts, prominent placement.
- For long copy or precise typography, generate the image without text and overlay text in code / canvas.

## Ethical and legal notes

- Don't generate likenesses of real people without consent.
- Don't generate images of named brands, logos, or trademarked characters for commercial use.
- Some models retain rights / require attribution — check terms before commercial use.
- For factual / journalistic contexts, label generated imagery clearly.

## Output

Return: the image, the exact prompt, the model, the seed, the aspect, and the iteration history if the user is likely to want revisions.

## Pitfalls

- **Vague prompts → generic output.** Specificity is the lever.
- **Rewriting the whole prompt to iterate.** You lose what worked. Change one thing.
- **Stock-photo aesthetic.** "Stock photo of business team" is the default LLM image. Be specific to escape it.
- **Trying to fix hands / fingers with words.** Use img2img or manual editing.
