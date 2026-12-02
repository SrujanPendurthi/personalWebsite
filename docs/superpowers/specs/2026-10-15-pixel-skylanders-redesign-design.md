# Pixel/Skylanders redesign + Papers + fresh Projects

## Intent
Retheme personal site to pixel art + Skylanders flavor, add authored-papers section, keep projects current via GitHub API.

## Constraints (from CLAUDE.md)
- Next.js App Router, TS strict, no `any`, Tailwind, RSC by default, arrow-function components, lucide icons imported individually.
- No animations. Base color `#E6CFA1` plus two neutrals.
- Hero first: `srujan.png` + "Srujan Pendurthi / ML @ CMU. C enjoyer. / United States".
- `GITHUB_TOKEN` server-side only; fetch `revalidate: 3600`; filter forks.
- AGENTS.md: read `node_modules/next/dist/docs/` before writing code (this Next has breaking changes).

## Decisions (user-approved)
- Palette: E6CFA1 base + elemental accents (Fire, Water, Life, Earth, Air, Magic, Tech, Undead) as small accents only.
- Papers: own authored papers only.
- Projects: public repos only; fix gaps via `gh repo edit`.

## Design
### Theme
- Dark-only tokens in `app/globals.css`: bg `#14161f`, surface `#1e2130`, text/frame `#E6CFA1`, muted derived neutral.
- `Press Start 2P` (headings) via `next/font/google`; Geist Mono body.
- Utilities `.pixel-frame`, `.pixel-btn`: hard stair-step borders via `box-shadow`, no radius, no transitions/animation.
- `srujan.png`: `image-rendering: pixelated`, portal-style frame.

### Elements
- `lib/elements.ts`: language -> `{ element, color }`. C Earth, Python Magic, Rust Fire, Go Water, TypeScript Tech, fallback Undead.
- `ProjectCard` shows element badge instead of generic dot.

### Papers
- `lib/data.ts`: `papers: Paper[]` (title, venue, year, authors, optional `pdf`/`url`).
- `app/papers/page.tsx`: server component, card list. Navbar link added.
- Open: real title + PDF for ASL/EEG paper (GCU, AAD State Conference).

### Projects freshness
- `lib/github.ts`: keep server fetch + 1h cache; drop forks, archived, and repos without description; sort by `pushed_at` desc.
- Card shows last-pushed date.
- Run `gh repo edit` to add descriptions to empty public repos (`matalu`, `Notes`, `CanvasBuddyPrivacy`, `TartanHacks_E-Walkers`, `syspractice`); show proposed text to user before applying.
- Home `featuredProjects` (TranscriptFlow, reDoors) back private repos: add "private repo" tag, no links.

## Out of scope
`/blog` MDX route, animations.

## Verification
`next build`, `eslint`, browser screenshot of `/`, `/projects`, `/papers`.
