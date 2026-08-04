# Vatsalya Sewa Griha

Static website for [Vatsalya Sewa Griha](https://vatsalyasewagriha.com) — an elder care home in Kumaripati, Lalitpur, Nepal.

**Where care meets joy.**

## Pages

| Path | Page |
|------|------|
| `/` | Home |
| `/about` | About us |
| `/contact` | Contact us |

## Local preview

From this folder:

```bash
python3 -m http.server 4173
```

Open [http://localhost:4173](http://localhost:4173).

## Deploy on Vercel

1. Push this repo to GitHub.
2. Import the project in [Vercel](https://vercel.com/new).
3. Framework Preset: **Other** (static). Leave build command empty.
4. Deploy. Point `vatsalyasewagriha.com` to the project when ready.

`vercel.json` enables clean URLs (`/about` instead of `/about.html`).

## Project layout

```
index.html / about.html / contact.html   # pages
site.css / site.js                       # shared styles & behavior
assets/                                  # logos + contact couple animation
images/                                  # page photography
_ds/vatsalya-sewa-griha-design-system/   # design tokens & base styles
docs/                                    # brief + brand notes (not deployed content)
```

## Docs

- [Project context](docs/context.md) — audience, positioning, content goals
- [Design system notes](docs/design-system.md) — voice, color, type
