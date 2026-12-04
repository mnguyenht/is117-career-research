# Portfolio Build

IS117 section 007, Build step for the portfolio project. Built from my [Portfolio Plan](./portfolio-plan.md): same reader, same promise, same six projects. Updated 3 Dec 2026.

## Both versions

- **A. Proof First:** [mnguyenht.github.io/portfolio/a/](https://mnguyenht.github.io/portfolio/a/)
- **B. Work Index:** [mnguyenht.github.io/portfolio/b/](https://mnguyenht.github.io/portfolio/b/)
- Both from one page: [mnguyenht.github.io/portfolio/](https://mnguyenht.github.io/portfolio/)

Screenshots of the live pages, 3 Dec 2026, first screen only:

| | A. Proof First | B. Work Index |
| --- | --- | --- |
| Laptop, 1280 × 800 | ![Layout A at 1280 by 800](./assets/build/a-desktop.png) | ![Layout B at 1280 by 800](./assets/build/b-desktop.png) |
| Phone, 375 × 812 | ![Layout A at 375 by 812](./assets/build/a-phone.png) | ![Layout B at 375 by 812](./assets/build/b-phone.png) |

Yellow marks on the pages are placeholders I still have to fill ([#2](https://github.com/mnguyenht/portfolio/issues/2)).

## What stayed the same

The hero copy from the plan, the six Selected Work entries and the "Also" list, every link, the three case-study pages, the header (GitHub, LinkedIn, résumé) and the footer (email and repos). All the copy comes from one file, `src/content.ts`, so the two versions can't drift apart.

## What changed

| | A. Proof First | B. Work Index |
| --- | --- | --- |
| Order | Hero, featured case study (CorporateConnections), the T-shirt and group case studies, other work, how the site was made, contact | Hero, Selected Work index (six entries), Also, "Use bld-package Yourself" and how the site was made, contact |
| Look | Swiss: Space Grotesk only, a 12-column grid, numbered sections, black rules, one Klein-blue button | Editorial: an oversized name, mixed type sizes, JetBrains Mono for dates and labels, a timeline ruler with a Klein-blue playhead, tilted screenshot frames over the rows |
| Main action | The "Read the Case Study" button on the featured client project | The "Read the Case Study" link on each entry that has one |

**Changes from the plan:**
- Fonts (Space Grotesk, plus JetBrains Mono in B) and the accent (Klein blue, `#002fa7`): my choices on 3 Dec 2026. The plan left them open.
- Hosting moved from Vercel to GitHub Pages, which the assignment asks for.
- Both versions share the three case-study pages. Their "Back to Work" link returns to the version the reader came from.

## Source and setup

- **Repo:** [mnguyenht/portfolio](https://github.com/mnguyenht/portfolio)
- **Stack:** Vite 8, React 19, TypeScript and Tailwind 4. Each page is its own HTML file, so GitHub Pages serves real URLs.
- **Run it:** `npm install`, then `npm run dev`.
- **Publishing:** [`deploy.yml`](https://github.com/mnguyenht/portfolio/blob/main/.github/workflows/deploy.yml) lints, builds and deploys on every push to `main`.
- **Build log:** [#1 who did what](https://github.com/mnguyenht/portfolio/issues/1) · [#2 placeholders](https://github.com/mnguyenht/portfolio/issues/2) · [#3 classmate check](https://github.com/mnguyenht/portfolio/issues/3)

## Task used in both versions

From the assignment: without coaching, a classmate finds both projects (T-shirt and group), my part in the group project and my résumé, then opens my GitHub and LinkedIn profiles and the code.

## Check results

### Automated checks

Run by Claude Code on the live pages, 3 Dec 2026. They show where things sit and whether links work, not whether a person finds them.

| Check | A. Proof First | B. Work Index |
| --- | --- | --- |
| Lint and build | Pass | Pass (same code) |
| Main action on the first screen, 1280 × 800 | No: the button starts 1018 px down | Yes: the first case-study link is 450 px down |
| Main action on the first screen, 375 × 812 | No: 1530 px down | Yes: 616 px down |
| Plan check S1: hero and first three entries without scrolling, 1280 × 800 | Not applicable: A has no index. The featured project's title shows on the first screen | Pass |
| T-shirt and group projects, distance from the top at 1280 × 800 | 1194 px and 1194 px (side by side) | 800 px and 1074 px |
| Page length at 1280 px wide | 3107 px | 2072 px |
| Sideways scrolling at 375, 768 and 1280 px | None | None |
| GitHub, LinkedIn and résumé in the header of every page | Yes | Yes |
| External links | All open, except LinkedIn, which blocks automated checks (code 999) | Same |
| Résumé link | Broken (404) until `resume.pdf` is added | Same |

### Classmate check

Not run yet. Results go here and in [#3](https://github.com/mnguyenht/portfolio/issues/3).

| What the classmate did | A. Proof First | B. Work Index |
| --- | --- | --- |
| Found the T-shirt project | Pending | Pending |
| Found the group project and my part | Pending | Pending |
| Found the résumé | Pending | Pending |
| Opened GitHub, LinkedIn and the code | Pending | Pending |
| Time taken, and where they got stuck | Pending | Pending |
| Keyboard-only pass | Pending | Pending |
| Phone-width pass | Pending | Pending |

## My choice

**Provisional: A, Proof First** (3 Dec 2026). This reverses the plan, which picked B. In my words when I saw both: "I love the first one's layout more. Very clean and nice."

**What the automated checks found against it:** in A the main action sits below the first screen at both sizes, and the page is about half again as long as B. That works against story S1, where a hiring manager should reach my strongest work within a minute. Tightening A's hero so the featured case study and its button fit on the first screen is part of my next pass on A.

**My reason tied to the reader:** _Not yet stated._ I'll write it after the classmate check, which decides whether A stands.

**What the comparison can't show:** order and look change together between A and B, so a difference in the classmate check can't be pinned on one of them.

## Known limits

- Placeholder text and links remain, and three projects still need a screenshot ([#2](https://github.com/mnguyenht/portfolio/issues/2)). The résumé PDF, the client screenshot and the bld-package and LinkUp clips are in ([#4](https://github.com/mnguyenht/portfolio/issues/4)).
- The CorporateConnections site is live and finished; only its case study is planned, so neither layout links to that page until it's written ([#9](https://github.com/mnguyenht/is117-career-research/issues/9)). The group project is in progress and labelled that way.
- A Lighthouse scan of layout A found two accessibility failures, both fixed ([#4](https://github.com/mnguyenht/portfolio/issues/4)). No keyboard pass has been run yet.

## AI use and what I checked

Claude Code, 3 Dec 2026: read my plan, the course's Build pages and my project repos; asked me for the time budget, fonts and accent; wrote the site copy from the plan and repos, leaving a placeholder wherever it had no source; wrote all of the code (Codex was meant to, but its Windows sandbox failed before it changed a file); ran the automated checks and took the screenshots above; created the repo, GitHub Pages and issues #1 to #3 at my request; and drafted this page. It also corrected a sentence it had wrongly written on the site, which claimed Codex wrote the code.

My decisions: a quick first pass, the fonts and accent, publishing the site, recording our contributions in issues, and switching my provisional pick to A.

**What I checked myself:** _Not yet recorded._

The full split of who did what is in [#1](https://github.com/mnguyenht/portfolio/issues/1).
