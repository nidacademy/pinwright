# Privacy

Pinwright has no accounts, no servers of its own and no analytics. It doesn't collect anything about you.

## What stays on your computer

- Your settings, prompts, templates, articles, images and pins.
- Your Replicate API token and WordPress passwords or keys. They're stored scrambled, together with a key
  file only your user account can read, in Pinwright's data folder:
  - Mac: `~/Library/Application Support/Pinwright/`
  - Windows: `%APPDATA%\Pinwright\`

Uninstalling the app doesn't delete this folder; delete it yourself to remove everything.

## What is sent, and where

Pinwright only contacts these services, and only when you use the feature that needs them:

| Service | When | What is sent |
|---|---|---|
| Replicate (`api.replicate.com`) | Generating articles, titles and images | Your prompts (with your article titles or video transcript) and your API token |
| Replicate image links | After an image is made | A download of the finished image |
| Your WordPress site | Testing a connection or publishing | The article, its images, categories and tags, with your Application Password or plugin key |
| YouTube (`youtube.com`) | Adding a YouTube article | The video link, to read its title and captions |
| GitHub (`api.github.com`) | Once a day, if "Check for updates" is on | A request for the latest version number (no personal data; GitHub sees your IP address) |

Each service handles that data under its own privacy policy.

## Settings backups

**Settings → Export** saves your preferences, prompts and templates to a file. It never includes your API
token, WordPress passwords or site list.
