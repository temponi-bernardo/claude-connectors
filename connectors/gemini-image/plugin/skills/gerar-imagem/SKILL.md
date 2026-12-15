---
name: gerar-imagem
description: Generates or edits images with the gemini-image connector, choosing the model by need (flash for fast and cheap, pro for quality and text inside the image, lite for volume), confirming before more than 4 images and always showing the estimated cost and what is left of the monthly budget. Use when the user types /gerar-imagem or asks to create, draw, edit or combine images or photos, in any language, e.g. "gera uma imagem de um farol", "faz um logo escrito Nadão", "troca o fundo dessa foto" or "junta essas duas imagens".
---

# Gerar imagem

Use the `gemini-image` connector. Every image costs the user's own money: be economical and transparent.

## 1. Pick the model and the size

| Need                                                                             | `model` | Notes                                            |
| -------------------------------------------------------------------------------- | ------- | ------------------------------------------------ |
| Default, quick ideas, iterations                                                 | `flash` | ~US$ 0.07 per 1K image; 512 to 4K                |
| Readable text in the image (logos, posters, menus), best quality, complex scenes | `pro`   | ~US$ 0.13 at 1K/2K, US$ 0.24 at 4K               |
| Many variations or drafts at the lowest price                                    | `lite`  | ~US$ 0.03; 1K only; weak with several references |

- Keep `resolution` at `1K` unless the user asks for print quality or a large size.
- Pass `aspect_ratio` when the use implies one (story/reel `9:16`, banner `16:9`, post `1:1` or `4:5`).
- Prices come from `usage_status` (`usd_per_image`); prefer them over this table when they differ.

## 2. Confirm before spending more

- One call makes at most 4 images (`count` 1 to 4). Before generating **more than 4 images in total** for one
  request (several calls), say how many and the estimated cost, and wait for a "yes".
- Before switching to `pro` or 4K on your own, say why and the price difference.
- Never retry the same call more than once after a failure; explain the message instead.

## 3. Write the prompt

Describe subject, style, composition, lighting and any exact text in quotes (e.g. `the word "Nadão" in bold sans
serif`). For edits, say what changes and what must stay the same. Prompts may be in Portuguese.

## 4. Generate or edit

- New image: `generate_image` with `prompt`, `model`, `resolution`, `aspect_ratio`, `count`.
- Edit or combine: `edit_image` with `instruction` and `references`, each one exactly one of `image_id` (an image
  from this connector), `url` (a link this connector returned) or `data` (base64 of a PNG, JPEG or WebP up to
  7 MB, e.g. a file the user attached). Other websites' URLs are refused.

## 5. Always report

After every call, tell the user in one or two lines:

- the image (shown inline) and its link (`url`, valid 24 hours; images are kept 30 days);
- `cost_usd` of this call and `this_month.spent_usd` of `this_month.budget_usd` (`remaining_usd` left);
- any `failures` (safety blocks or images Google did not return).

When a call is **blocked by the budget or the image cap**, explain the numbers and offer: fewer images, a cheaper
model or size, or raising the limit with `set_limits` only if the user asks. Never work around the cap.

`delete_image` is permanent: list what will be deleted and wait for a clear "yes" before calling it.
