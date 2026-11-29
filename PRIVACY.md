# Privacy

Pinwright has no accounts, no servers of its own and no analytics. It doesn't collect anything about you.

## What stays on your computer

- Your settings, prompts, templates, articles, images and pins.
- Your AI provider API keys and WordPress passwords or keys. They're stored scrambled, together with a key
  file only your user account can read, in Pinwright's data folder:
  - Mac: `~/Library/Application Support/Pinwright/`
  - Windows: `%APPDATA%\Pinwright\`

Uninstalling the app doesn't delete this folder; delete it yourself to remove everything.

## What is sent, and where

Pinwright only contacts these services, and only when you use the feature that needs them:

| Service | When | What is sent |
|---|---|---|
| The AI writing provider you choose (Replicate, OpenRouter, Google AI Studio, DeepSeek, Anthropic or OpenAI) | Writing articles, titles and image prompts | Your prompts (with your article titles or video transcript) and your API key for that provider |
| The AI image provider you choose (Replicate, Cloudflare, Kie.ai, Google, OpenAI, Black Forest Labs, fal.ai, Runware, Stability AI, Ideogram, Recraft, Adobe Firefly, Pollinations or ModelScope) | Making images | The image prompt and your key for that provider; the finished image is then downloaded |
| Pexels (`api.pexels.com`) and Openverse (`api.openverse.org`) | Only when stock photos are switched on | A few search words taken from the image prompt or title, and your Pexels key if saved |
| Your WordPress site | Testing a connection or publishing | The article, its images, categories and tags, with your Application Password or plugin key |
| YouTube (`youtube.com`) | Adding a YouTube article | The video link, to read its title and captions |
| GitHub (`api.github.com`) | Once a day, if "Check for updates" is on | A request for the latest version number (no personal data; GitHub sees your IP address) |

Each service handles that data under its own privacy policy.

## Settings backups

**Settings → Export** saves your preferences, prompts and templates to a file. It never includes your API
keys, WordPress passwords or site list.
