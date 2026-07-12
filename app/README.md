# Ikarus Labs — Mobile UI

Improved mobile layout for the Ikarus Labs brand-brief app. Open `app/index.html`
in a browser (or a ~390–430px viewport / device emulator) to view.

Single self-contained file — no build step, no external assets or fonts required.

## Layout improvements over the original screen

| Area | Before | After |
| --- | --- | --- |
| Gutters | Header, hero and cards used different left margins | One shared `--pad` (20px) gutter everywhere |
| Alfred assistant | Orb overlapped the body copy and sat on a disconnected dark side-panel gradient | Floating orb pinned bottom-right above the nav, clear of all content |
| Meta chips | Wrapped awkwardly onto two rows | Single-line horizontal scroll |
| Hero heading | Oversized, ate most of the first screen | Fluid `clamp()` scale, tighter line-height |
| Bottom nav | Heavy triangular spotlight on the active tab, uneven items | 5 evenly-gridded items with a clean active pill + glow |
| Favourites card | Clipped at the fold with no breathing room | Full padding, pill row for saved items |

## Design tokens

Colours, spacing, radii and type live in CSS custom properties at the top of
`index.html` (`:root`) so the theme can be retuned in one place.
