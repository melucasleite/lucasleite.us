<div align="center">

<a href="https://www.lucasleite.us"><img src="docs/hero.jpg" alt="lucasleite.us: a LUCAS LEITE block-letter banner and Rex, a six-legged robot drawn in isometric voxels, on a Catppuccin glass background" width="100%"></a>

# lucasleite.us

**The source of my portfolio: robots, reef automation, a potato tycoon, and thirteen years of shipping.**
<br>Styled like my terminal. Built to be read.

[![Live](https://img.shields.io/badge/live-lucasleite.us-a6e3a1?style=for-the-badge&labelColor=1e1e2e)](https://www.lucasleite.us)

</div>

```text
+-----------------------------------------------------------------------+
| 11 pages  ·  prerendered  ·  3 small client components  ·  0 trackers |
+-----------------------------------------------------------------------+
```

## `❯ cat about.txt`

A portfolio (a homepage plus one page per project) that borrows its look from my [Ghostty](https://ghostty.org)
setup: **Catppuccin Mocha**, **JetBrains Mono**, translucent glass with a heavy blur, and a slow-drifting
wallpaper. The terminal is the _accent_, not the interface. Headings, labels and art are monospace; body copy is
set in Inter, so it stays comfortable to read.

Take what's useful: ASCII art drawn as SVG, a CSS-only projects explorer, and project pages that render each
repo's README with no token.

| Section         | What's in it                                                                                                   |
| --------------- | -------------------------------------------------------------------------------------------------------------- |
| **hero**        | Block-letter banner, Rex the hexapod in voxels, the headline and one call to action                            |
| **01 shipping** | Live products with real screenshots: Hinata Farm, Who Gets a Card, REEF64, G22, Rex, Desloper, Age of Potatoes |
| **02 work**     | Career as a `git log`: roles and outcomes, PepsiCo named                                                       |
| **03 projects** | An editor-style explorer: a `tree` of the other open-source repos                                              |

<details>
<summary><b>See the whole page</b></summary>
<br>
<img src="docs/full.jpg" alt="Full-page screenshot of lucasleite.us" width="100%">
</details>

## `❯ ls -la`

```text
app/
├── layout.tsx      fonts (JetBrains Mono + Inter), SEO metadata, viewport
├── page.tsx        every section, as server components, plus JSON-LD
├── chrome.tsx      wallpaper, nav and footer shared by every page
├── projects/       /projects index + one page per repo, README pulled from GitHub
├── api/revalidate/ the GitHub push webhook that refreshes a project's README
├── explorer.tsx    the projects explorer: a CSS-only tree + README panes, no JS
├── art.tsx         <Banner/> and <Robot/>: the ASCII banner and the voxel Rex, drawn as SVG
├── globals.css     Catppuccin palette, glass, wallpaper, responsive layout
├── icon.svg        the ❯_ favicon
├── apple-icon.tsx  the same mark as a PNG, for iOS home screens
├── opengraph-image.jpg  the share card (+ .alt.txt), used for og: and twitter:
└── robots.ts · sitemap.ts · manifest.ts   crawl rules, sitemap with images, web manifest
lib/
└── content.ts      all copy and data: live sites, career, repos, stack
public/
└── shots/          screenshots of the live products and the repos
docs/               README images
```

## `❯ how does it work`

**Content is data.** Everything the page says lives in [`lib/content.ts`](lib/content.ts). Add a project, a
role or a post there, and the page picks it up. You don't need to touch JSX.

**The ASCII is vector, not text.** The `LUCAS LEITE` banner is figlet's _ANSI Shadow_ font. Google Fonts' latin
subsets don't ship the block (`█`) and box-drawing (`╗ ║ ═`) glyphs, so text rendering falls back to another
font with different widths and scrambles the letters. [`art.tsx`](app/art.tsx) reads the banner string at build
time and draws it instead: every `█` becomes a `<rect>`, and every box-drawing character becomes a pair of
strokes for the drop shadow. The gradient fill drifts with a little SMIL.

**The robot is voxels.** It's Rex, the hexapod I'm building at [rexwalks.vercel.app](https://rexwalks.vercel.app):
a bone helmet with a round face screen, a teal deck, a battery box under the nose and six legs.
[`art.tsx`](app/art.tsx) builds him from a few dozen `box()` calls, projects each cube 2:1, sorts back to front
and keeps only the faces that aren't buried against a neighbor, all at build time, so he ships as plain SVG.

**He walks, in CSS.** Every eight seconds Rex takes two strides of his tripod gait on the spot, steps home one
tripod at a time, then looks left and right. The schedule comes from his own motion code: front-left, rear-left
and mid-right lift together, the other three half a cycle later. Each leg is six columns of voxels; a column
follows the foot by a share that is zero at the hip and one at the foot, so the leg swings from the hip. The head
is cut into slabs of equal depth, and a turn slides each slab sideways by its depth, which is what a small swivel
looks like from this angle. No JavaScript, and it stops under `prefers-reduced-motion`.

**Readability first.** Mono at accent sizes only. Inter for paragraphs at 16.5px / 1.65, `max-width` in `ch`.
ASCII flourishes (`[tags]`, `+` bullets, `01 ---- title` rules) use plain latin characters, so they line up in
any monospace font. Motion turns off under `prefers-reduced-motion`.

**Phones get their own layout.** Under 760px the hero stacks with a small robot, the cards go single-column, the
timeline collapses, and the nav scrolls sideways with a fade at the edge. Nothing scrolls horizontally.

**Static all the way down.** Every route prerenders at build time, and images go through `next/image`. The
only client code is small and optional: carousel arrows, phone swiping in the projects explorer, and
remembering scroll position for the back button. Everything works without it. The one dynamic route is the README webhook below.

**Project pages carry the README.** Each `/projects/<repo>` page fetches that repo's `README.md` from
`raw.githubusercontent.com` (no token, no API rate limit), renders it with `marked`, sanitizes it and caches it
for a day under the tag `readme:<repo>`. Every project repo has a GitHub push webhook pointing at
[`/api/revalidate`](app/api/revalidate/route.ts), which drops that one tag so the next visit re-renders. There's no
shared secret: the route only accepts requests whose `x-vercel-forwarded-for` IP is in GitHub's published hook
ranges, and Vercel overwrites that header, so callers can't fake it.

## `❯ yarn dev`

```bash
yarn install
yarn dev        # http://localhost:3000
yarn lint
yarn build      # static prerender, same as Vercel
```

Requires Node 20+ and Yarn 1.

> [!NOTE]
> This is Next.js 16. APIs and conventions differ from older versions. Check `node_modules/next/dist/docs/`
> before reaching for memory (see [`AGENTS.md`](AGENTS.md)).

## `❯ git push`

Pushing to `main` deploys to production on Vercel. Nothing else deploys
([`vercel.json`](vercel.json) turns previews off), so check a branch locally with `yarn build && yarn start`
before merging.

| Host                | DNS record (Squarespace)          |
| ------------------- | --------------------------------- |
| `lucasleite.us`     | `A     @    76.76.21.21`          |
| `www.lucasleite.us` | `CNAME www  cname.vercel-dns.com` |

Mail stays on Google Workspace. Leave the `MX` and `google-site-verification` `TXT` records alone.

## `❯ credits`

[Catppuccin](https://catppuccin.com) for the palette ·
[JetBrains Mono](https://www.jetbrains.com/lp/mono/) and [Inter](https://rsms.me/inter/) for type ·
figlet's ANSI Shadow for the banner ·
[Ghostty](https://ghostty.org) for the inspiration.

```text
+------------------------------------+
| thanks for reading the readme.     |
| the robot says hi.                 |
+------------------------------------+
```
