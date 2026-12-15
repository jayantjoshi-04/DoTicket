# Two Tickets: Jayant Joshi's portfolio

**Live at https://jayantjoshi-04.github.io/DoTicket/** (GitHub Pages, from the `main` branch of this repository). Any change pushed to `main` goes live within a minute or two.

A plain static website: HTML, images, videos and fonts. There's no build step and nothing to install, and it runs on any static host.

## What's in the folder

| Path | What it is |
|---|---|
| `index.html` | The whole site |
| `404.html` | "Page not found" page |
| `media/` | Photos (`.webp`), films (`.mp4`), posters (`.jpg`), signature, grain and title textures |
| `fonts/` | Rozha One (दो), Anton (TICKETS and headings) and Work Sans (body text), stored locally so they look the same everywhere |
| `og.jpg` | The 1200×630 preview image for WhatsApp, LinkedIn, Instagram DMs and so on |
| `favicon.ico`, `favicon-32.png`, `apple-touch-icon.png`, `icon-512.png` | Browser and phone icons |
| `robots.txt`, `sitemap.xml` | For Google |

## How it's hosted

GitHub Pages serves this repository from the `main` branch, root folder (**Settings → Pages**). Every push to `main` goes live within a minute or two.

The address `https://jayantjoshi-04.github.io/DoTicket/` is already filled in for the canonical link, the link preview (Open Graph and Twitter card), the structured data, `robots.txt` and `sitemap.xml`. The 404 page uses `/DoTicket/` paths. If the address ever changes (a renamed repo or a custom domain), find and replace it in `index.html`, `robots.txt` and `sitemap.xml`, and update the `/DoTicket/` paths in `404.html`.

To check the link preview, paste the address into <https://www.opengraph.xyz> or LinkedIn's Post Inspector at <https://www.linkedin.com/post-inspector/>.

### Get found on Google (optional)

1. Open <https://search.google.com/search-console>, add a **URL prefix** property for `https://jayantjoshi-04.github.io/DoTicket/` and verify it.
2. Under **Sitemaps**, submit `https://jayantjoshi-04.github.io/DoTicket/sitemap.xml`.

## Updating the site later

All the content is in the `<script>` near the bottom of `index.html`:

- **Films:** the `R` list. Each film needs `media/<name>.mp4` (the full film), `media/loop-<name>.mp4` (a short silent loop of about 9 seconds) and `media/<name>.jpg` (the poster).
- **Journey roadmap:** the `J` list. Each stop has a year (`y`), a title (`t`), text (`x`) and its photos (`p`). The photos are file names in `media/` without `.webp`. Add a short description of each new photo to the `A` list for screen readers.
- **Services:** the `S` list.

Keep new photos at about 1600 px on the long side and export them as WebP or JPEG. Keep films at 1080p or lower in H.264 MP4, ideally under 15 MB each.

## Notes

- The enquiry form doesn't send email by itself. It writes the message and opens the visitor's email app, addressed to jayantjoshi847@gmail.com, and visitors can also copy it. To receive form entries directly, a free service such as Formspree can be added later.
- The films keep their original soundtracks. If any of them use commercial songs, those are licensed for Instagram, not for a personal website, so use music-free or royalty-free versions there.
