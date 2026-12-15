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
| `netlify.toml`, `vercel.json` | Caching and security headers for those hosts (the other host ignores its file) |

## Step 1: put it online (pick one)

### Netlify: easiest, free, about 2 minutes
1. Go to <https://app.netlify.com/drop> and log in. The free account is fine.
2. Drag this whole folder onto the page.
3. You get a link like `https://random-name.netlify.app`. In **Site configuration → Change site name** you can change it to something like `twotickets` or `jayantjoshi`.

### Vercel
1. Push this folder to a GitHub repository.
2. Go to <https://vercel.com/new>, import the repository and press Deploy. Leave the framework setting as "Other", with no build command.

### GitHub Pages
1. Push this folder to a repository named `<username>.github.io`, or to any repository with a custom domain.
2. Open **Settings → Pages**, set Source to "Deploy from a branch", choose `main` and `/ (root)`, then save.
3. The 404 page uses root paths (`/fonts/…`), so it works on a `username.github.io` site or a custom domain. It doesn't work on a `username.github.io/repo-name/` subpath.

## Step 2: set your web address (important for link previews)

Once you know the final address (for example `https://twotickets.netlify.app` or `https://jayantjoshi.in`), replace every `https://YOUR-DOMAIN` in these files with it:

- `index.html` (canonical link, Open Graph, Twitter card and structured data)
- `robots.txt`
- `sitemap.xml`

In VS Code: press **Ctrl+Shift+H**, search for `https://YOUR-DOMAIN`, replace it with your address (no slash at the end), click **Replace All**, then upload the folder again.

Until you do this, the site works normally, but links pasted into WhatsApp or LinkedIn won't show the preview image.

To check the preview afterwards, paste your link into <https://www.opengraph.xyz> or LinkedIn's Post Inspector at <https://www.linkedin.com/post-inspector/>.

## Step 3 (optional): a custom domain

Buy one (for example `jayantjoshi.in` or `twotickets.in`) from GoDaddy, Namecheap, Hostinger or another registrar. Then:
- **Netlify:** Domain management → Add a domain, and follow the DNS instructions. HTTPS turns on automatically.
- **Vercel:** Project → Settings → Domains → Add.

After that, do Step 2 again with the new domain.

## Step 4 (optional): get found on Google

1. Open <https://search.google.com/search-console>, add your domain and verify it.
2. Under **Sitemaps**, submit `https://your-domain/sitemap.xml`.

## Updating the site later

All the content is in the `<script>` near the bottom of `index.html`:

- **Films:** the `R` list. Each film needs `media/<name>.mp4` (the full film), `media/loop-<name>.mp4` (a short silent loop of about 9 seconds) and `media/<name>.jpg` (the poster).
- **Journey roadmap:** the `J` list. Each stop has a year (`y`), a title (`t`), text (`x`) and its photos (`p`). The photos are file names in `media/` without `.webp`. Add a short description of each new photo to the `A` list for screen readers.
- **Services:** the `S` list.

Keep new photos at about 1600 px on the long side and export them as WebP or JPEG. Keep films at 1080p or lower in H.264 MP4, ideally under 15 MB each.

## Notes

- The enquiry form doesn't send email by itself. It writes the message and opens the visitor's email app, addressed to jayantjoshi847@gmail.com, and visitors can also copy it. To receive form entries directly, Netlify Forms or Formspree can be added later.
- The films keep their original soundtracks. If any of them use commercial songs, those are licensed for Instagram, not for a personal website, so use music-free or royalty-free versions there.
