---
name: setup-gemini-image
description: Sets up the gemini-image connector step by step — the user creates their own Gemini API key in Google AI Studio, turns on the monthly Google Cloud credit that comes with Google AI Pro, pastes the key on the connector page and Claude runs a free check plus, if they agree, one cheap test image. Use when the user types /setup-gemini-image or asks to set up, connect or reconnect Gemini images or Nano Banana in Claude, in any language, e.g. "configura o gerador de imagens", "conecta minha chave do Gemini" or "o Nano Banana parou de funcionar".
---

# Set up gemini-image

Walk the user through these steps one at a time, in the user's language, waiting for their answer before moving
on. Every address goes as a clickable link. Never ask for the API key in the chat: it is pasted only on the
connector page. Never set up billing for the user: billing and credits are their own steps in Google's pages.

**Costs, said plainly:** Google bills image generation to the user's own Google account; images have **no free
tier**. Google AI Pro includes a monthly Google Cloud credit (US$ 10 in 2026) through the Google Developer Program
that can pay for Gemini API use. The connector adds its own hard cap: a monthly budget (US$ 9 by default) that
blocks any call that could pass it. Google may ask for a billing account (and, on some plans, a prepaid balance)
before credits apply; credits are used before any prepaid money.

## 1. Is the connector connected?

Call `usage_status` of the `gemini-image` connector.

- **`key_valid` is true:** show which models are `available` and the month's `spent_usd` / `budget_usd`. Go to
  step 5.
- **The tool does not exist or asks for authentication:** go to step 2.
- **`key_valid` is false:** read `key_problem` to the user. If it mentions billing, go to step 3; if the key is
  invalid or revoked, go to step 2 and then step 4 (reconnect).

## 2. Create the API key (once)

1. Open [aistudio.google.com/apikey](https://aistudio.google.com/apikey) and sign in with the Google account that
   has Google AI Pro.
2. Click **Create API key** and pick (or create) a Google Cloud project. Copy the key; tell the user to keep it
   private and not to paste it in the chat.

## 3. Turn on the credits (once)

1. Open the [Google Developer Program benefits page](https://me.developers.google.com/benefits). With AI Pro
   active, the **Google Cloud credit** card shows there.
2. Pick the billing account to receive the credit (create one if asked) and apply it. Tick **Always use this
   billing account** so each month's credit lands there by itself.
3. In AI Studio, make sure the key's project uses that billing account ([aistudio.google.com/usage](https://aistudio.google.com/usage)
   shows the plan and spending). If Google asks for a prepaid amount, that is the user's decision; the credit is
   spent first.
4. Optional but recommended: in the Google Cloud console, set a **budget alert** on that billing account at
   US$ 10 so Google also emails if anything else spends there.

## 4. Connect in Claude

1. Open Claude's connector settings (the **gemini-image** plugin → **Connectors** tab → **gemini-image**, or
   Settings → Connectors) and click **Connect** (to change keys: **Disconnect**, then **Connect**).
2. Paste the key on the connector page and click **Connect**. The page checks the key with Google (a free call).

Common problems:

- **"This does not look like a Gemini API key"**: it was copied with spaces or cut; copy it again.
- **"A chave da API do Gemini é inválida"**: the key was deleted or mistyped; create a new one (step 2).
- A new key starts a new space: images and the month's spending of the old key do not carry over.

## 5. Test

1. Call `usage_status` again and show the models and prices per image (`usd_per_image`).
2. Ask whether to generate one test image. Only with a "yes", call `generate_image` with model `lite` (cheapest,
   about US$ 0.03) or `flash` at 1K (about US$ 0.07) and a simple prompt, and show the image and `cost_usd`.
3. Offer to change the monthly budget or set an image cap with `set_limits` (e.g. "limite de US$ 5 por mês").
