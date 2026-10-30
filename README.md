<div align="center">
  <img src="docs/icon.png" alt="Geometry" width="96" height="96" />
  <h1>Geometry</h1>
  <p><em>Talking geometry playground for kids - tap shapes to hear them, then beat a timed 10-question quiz</em></p>
  <p><a href="https://geometry-bheng.vercel.app">Live</a> &middot; <a href="https://github.com/bunlongheng/geometry">Repo</a> &middot; <a href="https://bunlongheng.com/projects?name=geometry">Portfolio</a></p>
  <img src="docs/social-preview.png" alt="Geometry - preview" width="820" />
</div>

---

# Geometry

A friendly geometry playground for kids: study every 2D and 3D shape, learn its color, then beat the quiz at 3 levels.

![Geometry home - shapes are everywhere](docs/screenshots/hero.png)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=next.js)
![React](https://img.shields.io/badge/React-19-149eca?logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178c6?logo=typescript)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-4-06b6d4?logo=tailwindcss)
![Tests](https://img.shields.io/badge/tests-25_unit_+_4_e2e-34c77b)

**Live:** [geometry-bheng.vercel.app](https://geometry-bheng.vercel.app)

## Contents

- [Features](#features)
- [Screenshots](#screenshots)
- [Architecture](#architecture)
- [Design decisions and trade-offs](#design-decisions-and-trade-offs)
- [Tech stack](#tech-stack)
- [Quick start](#quick-start)
- [Configuration](#configuration)
- [Project layout](#project-layout)
- [License](#license)

## Features

- **Study mode** - browse 16 flat (2D) and 16 solid (3D) shapes, plus 8 line types and 6 angle types. Tap any shape for its name, signature color, sides/corners or faces/edges/corners, a fun fact, and a real-world example.
- **Paint it!** - recolor any shape in 9 colors from its detail card, so kids associate shapes with colors, not just names.
- **Quiz mode** - 3 levels (Easy / Medium / Hard), 2D / 3D / Both scope, 5-15 questions. Question styles: "Tap the circle", "Tap the blue circle", "How many sides does a hexagon have?", "Which shape has 8 faces?".
- **Unambiguous by construction** - the seeded generator guarantees exactly 1 option ever matches the prompt (unit-tested across every level, scope, and seed).
- **Celebration feedback** - confetti on correct answers, a gentle shake plus the right answer on misses, 0-3 stars at the end.
- **Light / dark mode** - follows the system, togglable, persisted, no flash on load.
- Fully responsive, iPad and iPhone friendly, zero external requests at runtime.

## Screenshots

| Study | Quiz setup | Quiz play (dark) |
|-------|------------|------------------|
| ![Study](docs/screenshots/study-light.png) | ![Quiz setup](docs/screenshots/quiz-light.png) | ![Quiz play dark](docs/screenshots/quiz-play.png) |

## Architecture

Pure logic lives in `lib/` (shape data, colors, seeded RNG, quiz generator - zero DOM), stateful UI in 3 client components, and thin server-component routes on top. A per-request nonce CSP is stamped in `proxy.ts` and consumed by the layout's pre-paint theme script.

```mermaid
flowchart LR
    V[Vercel Edge] -->|every document request| P[proxy.ts<br/>nonce CSP]
    P -->|x-nonce header| A[App Router<br/>server components]
    A --> C[Client components<br/>QuizGame / StudyBrowser / ThemeToggle]
    C -->|generateQuiz seed| L[lib/*<br/>pure logic, 100% unit-tested]
    C -.->|theme + settings| S[(localStorage)]
```

| Layer | Files | Role |
|-------|-------|------|
| `app/` | layout, home, study, quiz, robots, sitemap | server-rendered routes + metadata |
| `components/` | ShapeSvg, StudyBrowser, QuizGame, ThemeToggle | client interactivity |
| `lib/` | shapes, colors, rng, quiz | pure logic, fully unit-tested |
| `proxy.ts` | 1 file | per-request nonce CSP |
| `tests/`, `e2e/` | node:test + Playwright | 25 unit cases, 4 e2e specs |

## Design decisions and trade-offs

| Decision | Chosen | Alternative | Why this trade-off | Cost we accept |
|----------|--------|-------------|--------------------|----------------|
| Quiz generation | Seeded RNG (mulberry32) in pure `lib/quiz.ts` | Random in components | Every quiz is reproducible and the no-ambiguity invariant is provable in tests | A little plumbing to pass seeds |
| Shape rendering | 1 inline SVG renderer for all 62 shapes, lines, and angles | Image assets or a canvas lib | Zero network requests, recolorable at runtime, crisp at any size | A long but flat switch statement |
| Curved-shape counts | Omit sides/faces for hearts, cones, spheres | Teach a convention | The quiz never asks a question with a debatable answer | Fewer counting questions in 3D |
| CSP | Per-request nonce + strict-dynamic via `proxy.ts` | 'unsafe-inline' | Real script hardening even though the app is static | A proxy file and nonce plumbing |
| Fonts | Self-hosted via next/font | Google Fonts CDN | Keeps connect-src 'self', no third-party calls from a kids app | Slightly larger repo build |

## Tech stack

- Next.js 16 (App Router, server components by default), React 19
- TypeScript strict, Tailwind 4
- node:test with `--experimental-strip-types` for unit tests, Playwright for e2e
- GitHub Actions CI (typecheck + lint + unit tests), Vercel hosting

## Quick start

```bash
git clone https://github.com/bunlongheng/geometry.git
cd geometry
npm install
npm run dev
```

Open http://localhost:3035.

| Script | What it does |
|--------|--------------|
| `npm run dev` | Dev server on port 3035 |
| `npm run build` | Production build |
| `npm run typecheck` | TypeScript, no emit |
| `npm run lint` | ESLint |
| `npm test` | node:test suite for `lib/*` |
| `npm run test:e2e` | Playwright e2e (study, quiz, theme) |

## Configuration

No environment variables required - the app reads none at runtime.

## Project layout

```
app/            routes: / (home), /study, /quiz + robots, sitemap
  layout.tsx    fonts, theme pre-paint script, header
  globals.css   design tokens (light/dark) + sticker system
components/     ShapeSvg, StudyBrowser, QuizGame, ThemeToggle
lib/            pure logic: shapes data, colors, seeded rng, quiz generator
tests/          node:test suites for lib/ (25 cases)
e2e/            Playwright specs (study, quiz, theme)
proxy.ts        per-request nonce CSP (Next 16 middleware)
```

---

<div align="center">

<a href="https://bunlongheng.com"><img src="https://img.shields.io/badge/-bunlongheng.com-3A3A3C?style=for-the-badge&amp;labelColor=2A2A2C&amp;logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABwAAAAcCAMAAABF0y%2BmAAADAFBMVEXx8vLq6v%2F19fX09PT8%2Ff309PT5%2BfnAwMBMaXHx8vL19fX5%2Bfny8vL09PT39%2Ff6%2Bfn6%2Bvr09PTx8fH4%2BPn%2F8vLy8%2FP09PTz8%2FPy8vL%2F%2F%2F%2Fz9PTz9PP19fby8vP19PXz8%2FT19%2Fb08%2FTx8vLy8vL09vby8%2FL29vf19fTv8PDz9vb7%2Bvn%2F%2Ff%2F9%2Ff3w8vH29fb%2F%2FP339%2Ff5%2Bfn59%2Ff19PT09PR7rao3VF3%2F%2Fv8AKDR6sqsBV1vv8fL4%2BPiux8b8%2Bvq90NDy8%2FR%2BlpppnZyZqrACLTxclZJSkI9en5ssZ2luqaUAeWgqbW4BX1gCfG0%2Fa3QaVG0MN0UKNUKUpKsGpYMAKjoRQ1UDf3AQRloJqIgEm32d0cUBg3ElbnQIln8eVWgrmIdP0KzF5d5s2acdfHwppJCP5MMXl4Tz8%2FLv8%2FP39%2FiewL5%2BqahYf4IrTFZkk5KlxsREiIYAHiqDnKFmnJowc3IdVllvpKK7zc3D2tnk5%2BmuycdwpKKuub2yv8Ly%2B%2FkAMT7z%2Bvjq7e09gH93q6kGdWpGgoJZmJSlw8M7c3WwyceTw76w1M8mYmpFfX8lW2AFOEpGiYhxqqRrqaRb2rdIsZ8AVE91jpU7d3t3saqBoKhako4AWVEcUlg3aWwDupAHb2YwmIkPP1ERSVA7WmZ8tq8HT14oZW%2BYuLsMl3wQT10ROksENUc8Z3MJSGVLh4dqpJ%2BXr7U51awUgHM4v6ad1MkPuJZAiowVd3IEhnZH0aoYrI05p5sDtYwkzZ8EPViYxsRel5USbHAIgmwIM0gQamzU4uF2malQi4oWQFQ1zaYrp4UXlYwfiHoyxqFE1q4qeX4yn5JIxKkdrX1b1rAbWGvd5Oh91sRijpomsJEVc3Ukc34dqIcwuJVKwZIXkoQZcXlNv5g%2BqZUZvpNl2rPG9N0WkIoNqouW4sVPwp%2BM0b6h0ssfq4d%2F1r8hpo%2Fh9e4AamUjnI9avaBixqgklYWSwL4xtItUxplYl5qZ58mq78wMgnYXfnlOmJaR1L%2Bj78ny9fS%2FrXQPAAAAFXRSTlP7Brvx%2FsJhAgD87r4U72C4uGH8vhRDodYHAAAACXBIWXMAAAsTAAALEwEAmpwYAAAC6UlEQVQokS2Sd3BUVRSHb0KS3QRCiZw5t%2By9j33zXjZkyUs2uekhEAi9dwRCL4JUEQRFAQUs9A4WOopKU0GpFoqCBZUivaqoFKkWLIS5GX7%2FfnPO78yZj%2Fj8UTViK6HggvNgSGuluEZRKbZqlN9H%2FFWiWUzIFQK5fhjOIRTDoqv4ia86S4q3KSByHdSqIhxofBKr5iNxLMm2bQqWVkorJ%2BAkO46nkQJhceSRmCTDvKJIJBLJzMxMLU6POJ4eBPF1KpNEbdt2Cms4LCcnZ%2FX6D3d%2BsKJJ7VSlNLoqgbjUtmkKKxlVmpf3bsFXW3d1b77gueJAQIPQBCilkMKemNi23Ts9T35%2FaMe2rsvmTypylGUFCSIYWJLXrm2nUwOPfNO5w%2B73Okxnjqe0JigQEL3JizoeONr%2F2u99vju4fd1rdZnyspQmnGvAUBprWNqz348%2FhXN%2F6P1%2By4Uvs%2FJkpRQRwpJBRVn7vf16Dfitz5XevQqWt3yalXtKaRIUQmglWfsu5y7%2BMrDs0TMftWo1ZVy64xioOVpcIdt8%2Fvqvf9%2F859KJsrLmrzA%2BOKC0IkFEtJza7JOfr%2FYd0P9G98tdOxe0Hp9qJrOIBgDuOeEtp%2F%2B4d%2FvWX%2F%2F9u%2B%2FtlaUTmOWZg7SQEEyuFe52%2BML9O3cZO%2F5xl06zn2VcadOJUqJTzt7a82XfP7sx9vmGNm1m1MstV4IHCVAAoTLqL1372ddn%2Fz%2B2v%2FWq12c1fSpsaeQWAZAANntxzuI3e3zbo8XGpm%2FMnNqiXrh%2BljaPd6UUabkjps19tdGnX2zKb9b4pTFDCzOMLmYtpW5h%2BpCRTeYtyV%2BT36zx808OL4xYGoFrkqDTbJpSXLdRgwbPZL%2BQnT129OOPFVEEsAMJpHKdeKMJgJSAiALdjJANQKnRJI4R6boAKEwLCiGoBBegQjBftQo1KQWOlplFKSV9qGaF1NpAE7QQESTlMSy6pp%2F4%2FFFVYxMNRBTaiM0tkImxNaL8vgfDR8gvoYRaxgAAAABJRU5ErkJggg%3D%3D" alt="bunlongheng.com"></a>
<a href="https://www.linkedin.com/in/bunlongheng/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
<a href="https://www.instagram.com/ibunlong/"><img src="https://img.shields.io/badge/Instagram-C13584?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram"></a>
<a href="mailto:bheng.code@gmail.com"><img src="https://img.shields.io/badge/Email-2E7D32?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>

<br>

Built by **[Bunlong](https://bunlongheng.com)** &nbsp;&middot;&nbsp; [more apps](https://bunlongheng.com/projects)

</div>
