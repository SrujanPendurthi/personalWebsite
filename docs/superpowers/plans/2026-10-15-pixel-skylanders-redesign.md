# Pixel/Skylanders Redesign Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Retheme site to pixel art + Skylanders flavor, add `/papers`, keep `/projects` fresh from GitHub API.

**Architecture:** Dark-only token theme in `globals.css` with two custom Tailwind v4 utilities (`pixel-frame`, `pixel-btn`) for stair-step borders. Pure helpers (`lib/elements.ts`, `selectRepos` in `lib/github.ts`) are unit-tested with `node:test`; pages stay server components.

**Tech Stack:** Next.js 16.2.9 App Router, React 19, Tailwind v4, TypeScript, lucide-react, `node:test`.

**Spec:** `docs/superpowers/specs/2026-10-15-pixel-skylanders-redesign-design.md`

## Global Constraints
- No animations/transitions. No `any`. Arrow-function components. RSC by default; no `'use client'`.
- Base color `#E6CFA1` plus two neutrals (bg `#14161f`, surface `#1e2130`).
- Hero first on `/`: `srujan.png` + "Srujan Pendurthi / ML @ CMU. C enjoyer. / United States".
- `GITHUB_TOKEN` server-side only; fetch `next: { revalidate: 3600 }`; forks filtered.
- Import lucide icons individually. Keep comments minimal.
- AGENTS.md: read `node_modules/next/dist/docs/` before writing code (Task 0).

## Review Focus
- GitHub API failure / rate-limit (non-200) -> `/projects` shows fallback card, build does not crash.
- Repo with `language: null` -> badge falls back to Undead, no crash.
- Repo with `description: null` or whitespace-only -> excluded by `selectRepos`.
- Paper without `pdf`/`url` -> card renders with no dead link.
- Private featured project -> no link rendered, "private repo" tag shown.
- Narrow (360px) viewport: nav with 4 links + icons does not overflow.

---

### Task 0: Install deps, read Next docs, test harness

**Files:**
- Modify: `package.json` (add `test` script)

- [ ] **Step 1:** `cd /Users/srujanpendurthi/Projects/Current/personalWebsite && npm ci`
- [ ] **Step 2:** Read `node_modules/next/dist/docs/` (fonts guide, `next/font/google`, `next/image`, fetch caching/revalidate). Note any API differences from the code already in repo; adjust later tasks if the docs contradict them.
- [ ] **Step 3:** `node --version`. Need >= 22.6 for `--experimental-strip-types` (>= 23.6 strips by default). If lower, STOP and tell user.
- [ ] **Step 4:** Add to `package.json` scripts: `"test": "node --experimental-strip-types --test lib/*.test.ts"`
- [ ] **Step 5:** `npm run build` baseline passes (note any pre-existing failures).
- [ ] **Step 6: Commit** `chore: add test script`

### Task 1: Element mapping

**Files:**
- Create: `lib/elements.ts`, `lib/elements.test.ts`
- Create: `components/ElementBadge.tsx`

**Produces:** `type Element`, `getElement(language: string | null): { name: Element; color: string }`, `<ElementBadge language={string | null} />`.

- [ ] **Step 1: Write failing test** `lib/elements.test.ts`

```ts
import { test } from "node:test";
import assert from "node:assert/strict";
import { getElement } from "./elements.ts";

test("maps known languages", () => {
  assert.equal(getElement("C").name, "Earth");
  assert.equal(getElement("Python").name, "Magic");
  assert.equal(getElement("Rust").name, "Fire");
  assert.equal(getElement("Go").name, "Water");
  assert.equal(getElement("TypeScript").name, "Tech");
});

test("unknown or null language falls back to Undead", () => {
  assert.equal(getElement(null).name, "Undead");
  assert.equal(getElement("Brainfuck").name, "Undead");
});
```

- [ ] **Step 2:** `npm test` -> FAIL (module missing).
- [ ] **Step 3: Implement** `lib/elements.ts`

```ts
export type Element = "Fire" | "Water" | "Life" | "Earth" | "Air" | "Magic" | "Tech" | "Undead";

const COLORS: Record<Element, string> = {
  Fire: "#ff6a3d",
  Water: "#3db8ff",
  Life: "#5fd35f",
  Earth: "#b07a3a",
  Air: "#8fe3ff",
  Magic: "#a56bff",
  Tech: "#f2c230",
  Undead: "#b0a3c9",
};

const BY_LANGUAGE: Record<string, Element> = {
  C: "Earth",
  "C++": "Earth",
  Python: "Magic",
  Rust: "Fire",
  Go: "Water",
  TypeScript: "Tech",
  JavaScript: "Air",
  HTML: "Life",
  Shell: "Undead",
};

export const getElement = (language: string | null): { name: Element; color: string } => {
  const name = (language && BY_LANGUAGE[language]) || "Undead";
  return { name, color: COLORS[name] };
};
```

- [ ] **Step 4:** `npm test` -> PASS.
- [ ] **Step 5: Create** `components/ElementBadge.tsx`

```tsx
import { getElement } from "@/lib/elements";

const ElementBadge = ({ language }: { language: string | null }) => {
  const { name, color } = getElement(language);
  return (
    <span className="inline-flex items-center gap-1.5">
      <span aria-hidden className="h-2.5 w-2.5" style={{ backgroundColor: color }} />
      {language ?? "Unknown"} · {name}
    </span>
  );
};

export default ElementBadge;
```

- [ ] **Step 6: Commit** `feat: language->element mapping and badge`

### Task 2: Theme foundation

**Files:**
- Modify: `app/globals.css`, `app/layout.tsx`

- [ ] **Step 1: Replace** `app/globals.css`

```css
@import "tailwindcss";

:root {
  --background: #14161f;
  --surface: #1e2130;
  --foreground: #e6cfa1;
  --muted: #a89c80;
  --border: #e6cfa1;
  --accent: #e6cfa1;
  --accent-strong: #f2dfb4;
}

@theme inline {
  --color-background: var(--background);
  --color-surface: var(--surface);
  --color-foreground: var(--foreground);
  --color-muted: var(--muted);
  --color-border: var(--border);
  --color-accent: var(--accent);
  --color-accent-strong: var(--accent-strong);
  --font-sans: var(--font-geist-mono);
  --font-mono: var(--font-geist-mono);
  --font-pixel: var(--font-pixel);
}

@utility pixel-frame {
  box-shadow:
    0 -4px 0 0 var(--border),
    0 4px 0 0 var(--border),
    -4px 0 0 0 var(--border),
    4px 0 0 0 var(--border);
}

@utility pixel-btn {
  background: var(--surface);
  box-shadow:
    0 -3px 0 0 var(--border),
    0 3px 0 0 var(--border),
    -3px 0 0 0 var(--border),
    3px 0 0 0 var(--border);
  &:hover {
    background: var(--accent);
    color: var(--background);
  }
}

body {
  background: var(--background);
  color: var(--foreground);
  font-family: var(--font-sans), ui-monospace, monospace;
}

h1, h2, h3 {
  font-family: var(--font-pixel), ui-monospace, monospace;
  line-height: 1.5;
}
```

- [ ] **Step 2: Edit** `app/layout.tsx`: replace `Geist` import/instance with `Press_Start_2P`; keep `Geist_Mono`.

```tsx
import { Geist_Mono, Press_Start_2P } from "next/font/google";

const pixel = Press_Start_2P({ variable: "--font-pixel", subsets: ["latin"], weight: "400" });
```

Update `<html className={`${pixel.variable} ${geistMono.variable} h-full antialiased`}>`. Change `<main>` to `max-w-3xl px-6 py-12`.

- [ ] **Step 3:** `npm run build` passes. Existing pages will look rough until Tasks 4-6; fine.
- [ ] **Step 4: Commit** `feat: pixel dark theme tokens and fonts`

### Task 3: Navbar + Footer

**Files:**
- Modify: `components/Navbar.tsx`, `components/Footer.tsx`

- [ ] **Step 1:** In `Navbar.tsx` add `{ href: "/papers", label: "Papers" }` after Projects. Header: `border-b-4 border-border bg-background` (drop `backdrop-blur`, `/80`). Nav container `flex-wrap gap-y-2 h-auto py-3` so 4 links wrap at 360px. Link classes: remove `transition-colors`; keep `hover:text-foreground` -> `hover:underline`. Logo: `font-pixel text-xs`.
- [ ] **Step 2:** In `Footer.tsx`: `border-t-4`; remove `transition-colors`.
- [ ] **Step 3:** `npm run build` passes.
- [ ] **Step 4: Commit** `feat: pixel navbar/footer, papers link`

### Task 4: Home + About restyle

**Files:**
- Modify: `app/page.tsx`, `app/about/page.tsx`, `components/ExperienceTimeline.tsx`, `lib/data.ts`

**Interfaces:** `Project` gains `private?: boolean`; set `private: true` on TranscriptFlow and reDoors in `lib/data.ts`.

- [ ] **Step 1:** `lib/data.ts`: add `private?: boolean;` to `Project`; add `private: true,` to both `featuredProjects`.
- [ ] **Step 2:** `app/page.tsx` hero: image `width={96} height={96}`, class `pixel-frame bg-surface [image-rendering:pixelated]` (drop `rounded-full`, `border`). h1 `text-lg sm:text-2xl`. Keep text block exactly. Quick-link anchors: replace `rounded-md border border-border px-3 py-1.5 transition-colors hover:bg-accent/30` with `pixel-btn px-3 py-1.5`; add `gap-4` to container.
- [ ] **Step 3:** Section headings (`h2`) -> `text-xs uppercase tracking-widest text-muted`. "All repositories"/"Full background" links drop `transition-colors`.
- [ ] **Step 4:** Featured project article: `rounded-lg border border-border` -> `pixel-frame`. Next to project name render, when `project.private`: `<span className="font-mono text-xs text-muted">[private repo]</span>`. Tech tags: `rounded border border-border` -> `border-2 border-border/50`.
- [ ] **Step 5:** `ExperienceTimeline.tsx`: `border-l-2 border-border` -> `border-l-4 border-border`; bullet `rounded-full` -> remove `rounded-full`. `app/about/page.tsx`: same `border-l-4`; skill chips `rounded border border-border` -> `border-2 border-border/50`.
- [ ] **Step 6:** Update the hand-written blurbs only if user supplies changes; otherwise leave data.
- [ ] **Step 7:** `npm run build` + `npm run lint` pass.
- [ ] **Step 8: Commit** `feat: pixel restyle home and about`

### Task 5: Papers

**Files:**
- Modify: `lib/data.ts`
- Create: `components/PaperCard.tsx`, `app/papers/page.tsx`

**Produces:** `type Paper = { title: string; venue: string; year: number; authors: string[]; summary: string; pdf?: string; url?: string }`, `papers: Paper[]`.

- [ ] **Step 1:** Append to `lib/data.ts`:

```ts
export type Paper = {
  title: string;
  venue: string;
  year: number;
  authors: string[];
  summary: string;
  pdf?: string;
  url?: string;
};

export const papers: Paper[] = [
  {
    title: "Real-Time ASL Gesture Translation with EEG-Integrated Multimodal Classification",
    venue: "Arizona Association of the Deaf State Conference",
    year: 2024,
    authors: [profile.name],
    summary:
      "7-page paper. Real-time ASL gesture translation using OpenCV, MediaPipe and PyTorch; RNN classifier on temporal gesture sequences improved recognition accuracy by 25%; EEG data integrated for BCI-focused multimodal classification.",
  },
];
```

Title is derived from the resume. **Ask user to confirm/replace exact title and supply PDF** (drop into `public/papers/<name>.pdf` and set `pdf: "/papers/<name>.pdf"`).

- [ ] **Step 2:** `components/PaperCard.tsx`

```tsx
import { FileText, ExternalLink } from "lucide-react";
import type { Paper } from "@/lib/data";

const PaperCard = ({ paper }: { paper: Paper }) => (
  <article className="pixel-frame flex flex-col gap-3 bg-surface p-5">
    <h3 className="text-xs text-foreground">{paper.title}</h3>
    <p className="font-mono text-xs text-muted">
      {paper.authors.join(", ")} · {paper.venue} · {paper.year}
    </p>
    <p className="text-sm leading-relaxed text-muted">{paper.summary}</p>
    {(paper.pdf || paper.url) && (
      <div className="flex gap-4 text-sm">
        {paper.pdf && (
          <a href={paper.pdf} target="_blank" rel="noopener noreferrer" className="inline-flex items-center gap-1.5 hover:underline">
            <FileText size={14} /> PDF
          </a>
        )}
        {paper.url && (
          <a href={paper.url} target="_blank" rel="noopener noreferrer" className="inline-flex items-center gap-1.5 hover:underline">
            <ExternalLink size={14} /> Link
          </a>
        )}
      </div>
    )}
  </article>
);

export default PaperCard;
```

- [ ] **Step 3:** `app/papers/page.tsx`

```tsx
import type { Metadata } from "next";
import { papers, profile } from "@/lib/data";
import PaperCard from "@/components/PaperCard";

export const metadata: Metadata = {
  title: "Papers",
  description: `Research papers authored by ${profile.name}.`,
};

export default function Papers() {
  return (
    <div className="flex flex-col gap-10">
      <header className="flex flex-col gap-3">
        <h1 className="text-lg sm:text-2xl">Papers</h1>
        <p className="max-w-prose leading-relaxed text-muted">Research I&apos;ve authored.</p>
      </header>
      <div className="flex flex-col gap-6">
        {papers.map((paper) => (
          <PaperCard key={paper.title} paper={paper} />
        ))}
      </div>
    </div>
  );
}
```

- [ ] **Step 4:** `npm run build` -> `/papers` listed. Lint passes.
- [ ] **Step 5: Commit** `feat: papers section`

### Task 6: Projects freshness (code)

**Files:**
- Modify: `lib/github.ts`, `components/ProjectCard.tsx`, `app/projects/page.tsx`
- Create: `lib/github.test.ts`

**Produces:** `Repo` gains `pushed_at: string`; `selectRepos(repos: Repo[]): Repo[]`.

- [ ] **Step 1: Write failing test** `lib/github.test.ts`

```ts
import { test } from "node:test";
import assert from "node:assert/strict";
import { selectRepos, type Repo } from "./github.ts";

const repo = (o: Partial<Repo>): Repo => ({
  id: 1, name: "r", description: "d", html_url: "", homepage: null, language: null,
  stargazers_count: 0, forks_count: 0, fork: false, archived: false,
  updated_at: "", pushed_at: "2026-01-01T00:00:00Z", topics: [], ...o,
});

test("drops forks, archived, and empty/whitespace descriptions", () => {
  const out = selectRepos([
    repo({ id: 1, fork: true }),
    repo({ id: 2, archived: true }),
    repo({ id: 3, description: null }),
    repo({ id: 4, description: "   " }),
    repo({ id: 5 }),
  ]);
  assert.deepEqual(out.map((r) => r.id), [5]);
});

test("sorts by pushed_at descending", () => {
  const out = selectRepos([
    repo({ id: 1, pushed_at: "2026-01-01T00:00:00Z" }),
    repo({ id: 2, pushed_at: "2026-06-01T00:00:00Z" }),
  ]);
  assert.deepEqual(out.map((r) => r.id), [2, 1]);
});
```

- [ ] **Step 2:** `npm test` -> FAIL.
- [ ] **Step 3: Implement** in `lib/github.ts`: add `pushed_at: string;` to `Repo`; change import to `import { profile } from "./data.ts";`? Keep `"./data"` only if Node resolves it — it does not under strip-types. Use `./data.ts` and ensure `tsconfig.json` has `"allowImportingTsExtensions": true` (add if missing; Next requires `noEmit`, already set). Then:

```ts
export const selectRepos = (repos: Repo[]): Repo[] =>
  repos
    .filter((r) => !r.fork && !r.archived && r.description?.trim())
    .sort((a, b) => b.pushed_at.localeCompare(a.pushed_at));
```

and in `getRepos`: `return selectRepos((await res.json()) as Repo[]);`. Update the doc comment: sorted by last push.

- [ ] **Step 4:** `npm test` -> PASS.
- [ ] **Step 5:** `ProjectCard.tsx`: article -> `pixel-frame flex flex-col gap-3 bg-surface p-5`; name `h3` -> `font-mono text-sm`; remove `transition-colors` on links; replace language `<span>` block with `{<ElementBadge language={repo.language} />}` (always shown); add after forks: `<span>pushed {repo.pushed_at.slice(0, 10)}</span>`. Footer row `flex-wrap gap-x-4 gap-y-1`.
- [ ] **Step 6:** `app/projects/page.tsx`: update copy to "Public repositories pulled live from GitHub, newest push first. Forks, archived and undescribed repos are hidden."; fallback card `border border-dashed` -> `pixel-frame`; link drop `transition-colors`; h1 `text-lg sm:text-2xl`; grid gap `gap-6`.
- [ ] **Step 7:** `npm run build` + lint pass. If GitHub is unreachable at build, fallback card must render (no throw).
- [ ] **Step 8: Commit** `feat: freshness-sorted projects with element badges`

### Task 7: Fill repo descriptions via gh

**Files:** none (GitHub remote state)

- [ ] **Step 1:** For each of `matalu`, `Notes`, `CanvasBuddyPrivacy`, `TartanHacks_E-Walkers`, `syspractice`, `gh repo view SrujanPendurthi/<repo> --json description,readme` / `gh api repos/SrujanPendurthi/<repo>/readme` and file list to infer purpose. Re-run `gh repo list SrujanPendurthi --visibility public --json name,description` to catch any other empty ones.
- [ ] **Step 2:** Present proposed one-line descriptions to user in a list. **STOP; wait for approval** (outward-facing change).
- [ ] **Step 3:** For approved items: `gh repo edit SrujanPendurthi/<repo> --description "<text>"`.
- [ ] **Step 4:** Verify: `gh repo list SrujanPendurthi --visibility public --json name,description --jq '.[]|select(.description==""or .description==null)|.name'` returns nothing (except repos user chose to leave).

### Task 8: Visual + final verification

- [ ] **Step 1:** `npm run build && npm run lint && npm test` all pass.
- [ ] **Step 2:** `npm run dev`; screenshot `/`, `/about`, `/projects`, `/papers` at 1280px and 360px (Claude in Chrome). Check: hero block first, no horizontal overflow, nav wraps, pixel frames visible on dark bg, images pixelated, no animation/transition remains (`grep -rn "transition\|animate" app components` empty).
- [ ] **Step 3:** Confirm `GITHUB_TOKEN` appears in no client bundle: `grep -r GITHUB_TOKEN .next/static` empty.
- [ ] **Step 4:** Update `README.md`/`CLAUDE.md` route list to include `/papers`; note `/blog` still pending.
- [ ] **Step 5:** Report to user; do not push or commit beyond local task commits without being asked.
