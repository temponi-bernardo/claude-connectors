# gemini-image plugin

Claude plugin to generate and edit images with Google's Nano Banana models (Gemini 3.1 Flash Image, Gemini 3 Pro
Image, Gemini 3.1 Flash-Lite Image) using **your own Gemini API key**. It connects Claude to the remote MCP server
at `https://gemini-image-remote.bftemponi.workers.dev/mcp` (see `.mcp.json`) and adds usage skills in `skills/`.
Nothing runs on your computer. The service page, privacy policy and terms are on the
[project site](https://claude-connectors-site.bftemponi.workers.dev/) (privacy policy:
[privacy.html](https://claude-connectors-site.bftemponi.workers.dev/privacy.html)).

Image generation is billed by Google to your own account (it has no free tier). The connector keeps a **hard
monthly budget** (US$ 9 by default, under the US$ 10 monthly credit of the Google Developer Program that comes with
Google AI Pro): any call that could pass it is blocked before it reaches Google. Images are kept 30 days and shared
through links that expire in 24 hours.

## Install

```
/plugin install gemini-image --marketplace temponi-bernardo/claude-connectors
```

## Skills

- `/setup-gemini-image` — create the key in AI Studio, turn on the AI Pro credits, connect and test.
- `/gerar-imagem` — generate or edit images choosing the right model, with the cost shown every time.

## Tools

`generate_image`, `edit_image`, `list_images`, `delete_image` (permanent), `usage_status` and `set_limits`.
