# Pinwright User Guide

Pinwright writes blog articles on your computer with AI, illustrates them, keeps them in a
local library and publishes them to WordPress. It also turns articles into Pinterest pins.

## 1. Install

- **macOS:** open the `.dmg` for your Mac and drag
  Pinwright to Applications. The build is not signed yet, so the first time, right-click the
  app, choose **Open**, then **Open** again.
  - `Pinwright-…-mac-apple-silicon.dmg` for M1/M2/M3/M4 Macs (About This Mac shows **Chip: Apple M…**)
  - `Pinwright-…-mac-intel.dmg` for Intel Macs (About This Mac shows **Processor: Intel**)
- **Windows:** run `Pinwright-…-windows-setup.exe`. If SmartScreen appears, choose **More info → Run anyway**.

## 2. First-time setup

1. **Replicate token.** Pinwright uses [Replicate](https://replicate.com) for all AI models.
   Create a token at replicate.com/account/api-tokens, then paste it in
   **Settings → API Configuration** and click **Save token**. It is saved only on your computer.
   Keep some credit on your Replicate account; Replicate slows accounts down when the balance
   is low or there is no payment method.
2. **Models.** Pick a text model (GPT-5 Nano is cheap and good) and an image model.
   The approximate price per image is shown next to each.
3. **WordPress (optional).** Under **Settings → WordPress Sites**, add your site:
   - **Application Password** (recommended, no plugin): in WordPress go to
     *Users → Profile → Application Passwords*, create one, and enter your username and that
     password in Pinwright.
   - **Pinwright Receiver plugin:** click **Save plugin ZIP**, upload it in WordPress under
     *Plugins → Add New → Upload Plugin*, activate it, open **Pinwright** in the WordPress
     menu and copy the API key.
   Click **Test connection** before saving.

## 3. Writing articles

- **Mode** chooses between **Classic articles** and **Listicles**.
- **Add**: paste titles, one per line, and click **Add to Queue**.
  - Listicles read the item count from the number in each title (“10 …” → 10 items) and use the
    category chosen under *Settings → Listicle Prompts*.
- **YouTube**: paste a video link. Pinwright loads the captions and fills in the title; you can
  also paste a transcript yourself. The article is written from the transcript with the video
  embedded at the top.
- **Queue**: click **Generate All**. You can **Pause after this article** or **Stop now**.
  Finished steps are saved, so stopping, closing the app or a crash never wastes paid work;
  the queue continues where it left off.

Each article goes through: write → title → featured image → in-text images → assemble.
If an image fails after retries, the article still completes and shows a warning.

## 4. The library

**Completed** lists finished articles. Search, filter by type or by WordPress status, switch
between grid and list, select several to delete or send to WordPress.

Open an article to:

- **Edit** the title or HTML.
- **Copy as WP blocks** to paste into the WordPress editor (images are only included while
  their temporary links are fresh; use *Send to WordPress* to upload them properly).
- **Export HTML**: a single file with all images built in.
- **Regenerate** any image, optionally with an edited prompt.
- **Create pin** and **Send to WordPress** (below).

## 5. Publishing to WordPress

**Send to WordPress** uploads the images to your media library, converts the article to
WordPress blocks and creates the post. Choose **Draft**, **Publish now** or **Schedule**, plus
categories and tags. Sending an article again offers to **update the existing post** instead
of creating a duplicate. Images are uploaded only once per site.

## 6. Pinterest pins

**Create pin** opens the pin designer: pick 1–4 photos (click to set the order), edit the
headline, add an optional site label and choose a band colour. The preview updates as you go.
Pins are saved as 1000 × 1800 JPEGs and listed under the article, where you can show them in
Finder/Explorer or save a copy.

## 7. Prompts and backups

Every prompt is editable under **Settings**, with **Reset to default** and named
**templates**. **Export** saves your preferences, custom prompts and templates to a JSON file
(API keys and sites are never included); **Import** loads such a file on another computer.

## 8. Help and updates

- **Help & user guide** at the bottom of the sidebar opens this guide.
- Pinwright checks once a day whether a new version is out and shows **Update available** in the
  sidebar. Click it to open the download page; install the new version over the old one. Your articles
  and settings are kept. Turn this off under **Settings → About & Privacy**.

## 9. Where your data lives

Everything stays on your computer:

- macOS: `~/Library/Application Support/Pinwright/`
- Windows: `%APPDATA%\Pinwright\`

`pinwright.db` holds settings and articles; `media/` holds images and pins. Your API token and
WordPress keys are stored scrambled in the database with the key in `secret.key`; keep that file
private, and copy it along with the database if you move to another computer.

## 10. Troubleshooting

| Message | What to do |
|---|---|
| “Replicate rejected the API token” | Create a new token and save it again. The queue stops on this error so it doesn't fail every article. |
| “Replicate rate limit” | Pinwright waits and retries. Add credit or increase the pause between articles in Settings. |
| “Replicate rejected the request (422)” | The model's inputs changed on Replicate. Try another model and report it. |
| “Captions are turned off” | The video has no captions; paste a transcript instead. |
| WordPress “refused the request (401/403)” | Re-check the Application Password or plugin key and that the user can publish posts. |
| “too large for the site's upload limit (413)” | Raise the upload limit on your host, or use a lighter image model. |
