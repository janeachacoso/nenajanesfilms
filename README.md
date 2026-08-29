# Nena Jane Films — website

Static site. No build step, no dependencies. Three things live here:

- `index.html` — every page of the site (Home, About, Films, film pages, Journal, posts, Press, Contact)
- `styles.css` — the design system: colors, fonts, spacing
- `images/` — all photos, posters and stills

## Publishing on GitHub Pages

1. Create a free GitHub account, then a new repository (e.g. `nenajanefilms`). Make it **Public**.
2. On the repo page: **Add file → Upload files**. Drag in `index.html`, `styles.css`, and the `images` folder. Commit.
3. **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: main / (root)**. Save.
4. Wait a minute. The site is live at `https://YOUR-USERNAME.github.io/nenajanefilms/`.

A custom domain (e.g. `nenajanefilms.com`, roughly $10–15/year from Cloudflare or Namecheap) can be added later in that same Pages settings panel.

## Adding images

Every image spot currently shows a dashed box with a filename in it. Upload a file with that exact name into `images/` and it appears automatically — no HTML editing needed.

Filenames the site is looking for:

| File | Where it appears |
| --- | --- |
| `hero-loop.mp4` | Home, looping video behind the opening headline (optional — silent, 8–15s, under 5 MB) |
| `hero-loop-poster.jpg` | Still shown before the loop plays / if it fails |
| `hero-still.jpg` | Home, large image beside the title |
| `poster-red-banca.png` | Home, Films, film page |
| `poster-duwa-duwa.jpg` | Home, Films, film page |
| `poster-feature.jpg` | Home, Films, film page |
| `red-banca-still-1.jpg`, `red-banca-still-2.jpg` | The Red Banca page |
| `duwa-duwa-still-1.jpg`, `duwa-duwa-still-2.jpg` | Duwa-Duwa page |
| `feature-still-1.jpg`, `feature-still-2.jpg` | Untitled Feature page |
| `headshot.jpg` | About |
| `reel-thumb.jpg` | About, under "Watch" |
| `journal-sdaff.jpg`, `journal-feature.jpg`, `journal-bohol.jpg`, `journal-fly.jpg` | Journal entries |

Notes: `.jpg` extension exactly as listed (rename your files to match), keep them under ~500 KB each so pages load fast, and posters look best at 2:3, stills at 3:2.

## Editing text

Open `index.html` on github.com, click the pencil icon, edit, then **Commit changes**. The site updates within a minute. Each page is wrapped in a clearly labelled comment block, e.g. `<!-- ====== JOURNAL ====== -->`.

## Adding a new journal entry

1. In `index.html`, copy the whole `<a class="card-link" data-go="post-sdaff" ...>...</a>` block in the Journal list and paste it above the others. Change the date, title, summary, image filename, and `data-go` value to a new name (e.g. `post-cannes`).
2. Copy any whole `<section class="page" id="post-sdaff">...</section>` block, paste it after the last post section, and change `id="post-sdaff"` to match the new `data-go` name (`id="post-cannes"`).
3. Replace the heading, date, image filename and paragraphs with the new entry.

## Embedding a trailer

In the About page, replace the `reel-thumb.jpg` media box with the embed code YouTube or Vimeo gives you under Share → Embed.
