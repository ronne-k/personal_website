# Ronne Kent — Personal Website

A living & digital archive. Single-file static site (`index.html`) with no build step.

## Stack

- Plain HTML / CSS / vanilla JS — everything inline in `index.html`
- Google Fonts (Fraunces + Inter)
- Substack post list pulled in via the official embed (`/embed`)
- Designed for Vercel, works on any static host

## Sections (the bento grid)

1. **Currently reading** — book title, author, a quote, progress bar, stylized cover
2. **Gallery** — auto-advancing carousel (5s) with captions, pause-on-hover, click-to-jump dots
3. **Focus of the week** — dark card, headline + paragraph, auto-updating ISO week label
4. **Good Friction** — live Substack embed of latest posts + "Open on Substack" CTA
5. **Contacts** — leather-bound book card; click (or Enter / Space) to open into a centered book with email + LinkedIn pages. ESC, the X button, or clicking the backdrop closes it.

## Editing the content

All content is right inside `index.html`. Search for these anchors:

- **Reading:** `<!-- READING -->` — edit title, author, quote, progress %, and the CSS cover text
- **Focus:** `<!-- FOCUS -->` — edit the headline + paragraph
- **Contacts:** `<!-- LEFT PAGE -->` / `<!-- RIGHT PAGE -->` — edit email, LinkedIn, the short note
- **Gallery:** at the bottom in `<script>`, edit the `slides` array (each item has `img`, `kicker`, `caption`)
- **Substack:** the iframe `src` is `https://goodfriction.substack.com/embed` — already pointed at your publication

To swap the book cover for a real image, replace the `.reading-cover` `<div>` with `<img src="..." class="reading-cover" />`.

## Deploy to Vercel + your custom domain

You'll do this once. After that, every `git push` re-deploys automatically.

1. **Push this folder to a GitHub repo.**
   ```bash
   cd "/Users/ronnekent/Documents/GitHub/personal_website"
   git init
   git add .
   git commit -m "initial site"
   git branch -M main
   # create an empty repo on github.com first, then:
   git remote add origin git@github.com:<your-username>/personal_website.git
   git push -u origin main
   ```

2. **Import the repo into Vercel.**
   - Go to https://vercel.com/new
   - Pick your `personal_website` repo
   - Framework preset: **Other** (Vercel will auto-detect static)
   - Build command: leave empty
   - Output directory: leave empty (defaults to repo root)
   - Click **Deploy**. You'll get a `*.vercel.app` URL in ~20 seconds.

3. **Attach your custom domain.**
   - In the Vercel project → **Settings → Domains** → add your domain (e.g. `ronnekent.com`)
   - Vercel will show you the DNS records to add. Two options:
     - **Apex domain** (`ronnekent.com`): add an `A` record pointing to `76.76.21.21`
     - **www subdomain** (`www.ronnekent.com`): add a `CNAME` to `cname.vercel-dns.com`
   - Or, if you want Vercel to manage DNS for you, change your domain's nameservers to Vercel's (shown in the same screen).
   - SSL provisions automatically within a minute.

4. **Done.** Future content updates: edit `index.html`, `git commit`, `git push`. Vercel redeploys on every push to `main` and your domain is updated in seconds.

## Local preview

No build step. Either:

```bash
# Python (already on macOS)
python3 -m http.server 5173
# then open http://localhost:5173
```

or just open `index.html` directly in your browser — the Substack iframe and Google Fonts both work fine from the `file://` protocol.

## Notes on the Substack embed

The embed is a stock Substack iframe that lists your recent posts and a subscribe form. It auto-updates whenever you publish. If you ever want a different look (e.g. a custom grid of posts pulled from Substack's RSS at `https://goodfriction.substack.com/feed`), that's a one-evening upgrade — happy to do it later.
