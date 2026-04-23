# pack.dsm.gg

Source for the landing page at [pack.dsm.gg](https://pack.dsm.gg) — the hub
for DentalStone Minecraft modpacks.

The live site is a single HTML page with a tile grid of packs. Each tile
links out to install flows; the first pack (DS: Skybound) ships a
packwiz-based auto-updating Prism instance.

## Files

| File | Purpose |
|---|---|
| `index.html` | The landing page. Self-contained — inline CSS + JS. |
| `dentalstone-logo.png` | 256×256 monogram used in the header + favicon fallback. |
| `favicon.svg` | Scalable favicon (D on indigo + cyan dot). |
| `INSTALL.md` | Player-facing install guide for DS: Skybound. |

## Deployment

The deployed copy of these files lives alongside a full packwiz tree in the
private [DS: Skybound repo](https://github.com/DSMedia-gg/DS-Skybound) under
`site-extras/`, and is published via `wrangler deploy` to Cloudflare Workers
Static Assets. This repo is the public mirror of just the landing-page
source — the pack itself is a separate concern.

When editing the site, update both copies until we wire up a shared source.

## Branding

Brand palette:

| Colour | Hex | Role |
|---|---|---|
| Deep Indigo | `#09081D` | Page background |
| Midnight Surface | `#0D0B2E` | Cards |
| Electric Violet | `#7B2FFF` | Primary accent / gradient start |
| Amethyst | `#B366FF` | Gradient end, lighter accent |
| Cool Cyan | `#00D4FF` | CTAs, links, live indicators |
| Cloud | `#F0ECF9` | Primary text |

Fonts: **Orbitron** (wordmark / credit line only), **Outfit** (everything
else). Both loaded from Google Fonts.
