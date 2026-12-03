# मार्ग · Career Navigator

A mobile-first career guide for Indian students. It answers the questions students actually ask — which stream after Class 10, which skills and projects in college, which hackathons and internships, how to get a first job — one decision per screen, with a single highlighted next action.

Built with React 19, Vite, Tailwind CSS 4, TypeScript and wouter. The Express/tRPC host is kept only for `/api/health`; the app is a static client with no database.

## What is inside

| Area | What it does |
| --- | --- |
| `/start` | Tap-only onboarding: stage, stream, marks band, city tier, budget, weekly hours, interests, strengths, name. |
| `/matches` | 3–5 ranked careers with a plain-language "why this fits you", day-to-day work, salary, cost and time to first earning. |
| `/career/:id` | Full career profile: subjects, skills, projects, exams, recruiters, sources. |
| `/plan` | Five-phase roadmap (Explore → Foundation → Proof → Experience → Launch) with one next action, progress, streak and done steps. |
| `/streams` | Class 10 module: 8-question quiz, stream comparison, what-if routes, myths, parent plan. |
| `/exams` | Class 11–12 module: 45 entrance exams, 20 colleges, fee filters, scholarships and Plan B routes. |
| `/college` | College module: skill map, weekend projects, hackathons, internships, certifications. |
| `/launch` | Final-year module: resume builder with live ATS check, 7-day interview plan, job tracker, offer comparison. |
| `/explore` | Every course, hackathon, internship, job and scholarship with source, deadline, cost and last-verified date. |
| `/profile` | Portfolio of completed steps, saved items, language switch, reset. |

English, Hindi and Telugu are switchable at any time and persisted. Content lives in `client/src/content/` — see [the content README](client/src/content/README.md) for how to add a career, skill, opportunity or translation.

## Commands

```bash
pnpm dev        # development server on port 3000
pnpm build      # production build into dist/
pnpm start      # serve the build
pnpm check      # TypeScript
pnpm test       # Vitest
pnpm validate   # content integrity: ids, references, duplicates, translation coverage
pnpm links      # every external URL in the content layer
```

## Quality gates used while building

- `pnpm check` and `pnpm validate` clean: 64 careers, 42 skills, 38 projects, 47 opportunities, 45 exams, 20 colleges, 0 missing translations.
- Headless route smoke test: all routes and all 64 career pages render in English, Hindi and Telugu with no console errors, no horizontal overflow at 360px, no dead anchors.
- axe-core (WCAG 2.0/2.1 A + AA) clean on 13 routes in two languages.
- End-to-end flow: onboarding → matches → career → plan → mark done → language switch → stream quiz → explore filter/save → ATS check.

## Deploying

The platform runs the Dockerfile and checks `/api/health`. Publish from the Manus preview when ready; the project is not auto-published.
