# Career Navigator — Implementation Plan

## Product shape

A mobile-first, account-free web app that turns a student's vague career anxiety into an ordered
plan. Everything the student does lives in one place: a profile, a set of matched career "routes",
and a phase-by-phase plan whose home screen always shows **one** next action.

The confirmed Blueprint is the approved plan; this document records how it is built.

## Design

### Style options considered

- **Warm editorial notebook** — hand-drawn marginalia, paper texture, soft serif headlines (< 0.10)
- **Transit-signage modernism** — bold route bands, station dots, high-contrast signage type, risograph offset shadows (< 0.10)
- **Glass dashboard SaaS** — frosted panels, gradient mesh, muted charts (< 0.10)

**Chosen: transit-signage modernism.**

- **Design movement**: Indian public-transit wayfinding (Delhi Metro / railway station boards) crossed with risograph print — the app is literally a map, so it looks like one.
- **Core principles**
  1. *One decision per screen.* A screen that asks two things is a broken screen.
  2. *The route is always visible.* Progress, phase and "you are here" are never more than one glance away.
  3. *Signage clarity over decoration.* Big type, hard edges, no gradients doing the work of hierarchy.
  4. *Paper, not glass.* Warm off-white surfaces, ink lines, printed-feeling cards.
- **Color philosophy**: Ink navy is the system (text, borders, station lines); marigold is the human voice (the one action, the highlight, the encouragement); paper cream is the page. Route colors (teal, indigo, rose, green) only ever encode a phase — never decoration. Emotional intent: calm, legible, a little bit civic and trustworthy, like a board that has never lied to you.
- **Layout paradigm**: A single centred column (max 720px) that behaves like a ticket: a top "header strip" with the route code, a body, and a perforated footer holding the primary action. On desktop the same column sits beside a fixed left rail (wordmark, nav, language). Cards use 2px ink borders with a 4px offset shadow — printed, not floating.
- **Signature elements**
  1. **The line**: a vertical 3px track with station dots; completed stations fill marigold, the current station pulses, future ones are hollow.
  2. **Ticket stub**: dashed perforation, route code chip (`R-04`), and a notched corner on every career and opportunity card.
  3. **Marigold block**: the single next action is always a solid marigold panel with ink text — the loudest thing on screen, and the only loud thing.
- **Interaction philosophy**: taps, never typing, on the way in (onboarding is 100% tap-based). Buttons feel like pressing a physical board: 2px translate on press, shadow collapses. Nothing moves that the student did not cause, except a gentle arrival animation.
- **Animation**: 180–260ms ease-out; onboarding steps slide 24px horizontally with a fade; station dots scale 0.6→1 with a spring; progress lines draw downward; page transitions are a 12px fade-up. `prefers-reduced-motion` disables all of it.
- **Typography system**: Headings — *Bricolage Grotesque* (700/800, tight tracking, signage weight). Body — *Inter* (400/500/600). Devanagari — *Noto Sans Devanagari*; Telugu — *Noto Sans Telugu*, both appended to every stack so Hindi/Telugu copy renders natively. Numerals and route codes use tabular figures. Scale: 12 / 14 / 16 / 20 / 28 / 40.
- **Brand essence**: *The route to a career, one stop at a time — for students who were never given a map.* Personality: **plain-spoken, steady, encouraging.**
- **Brand voice**: Short declarative sentences, second person, no hype. Examples: "You don't need to know the whole route. Just the next stop." / "Done. Tomorrow's stop is open."
- **Wordmark & logo**: "मार्ग / marg" — the Devanagari word set in ink with a marigold station dot replacing the vowel sign, paired with a small route-line glyph (three dots joined by a line) that doubles as the favicon.
- **Signature brand color**: Marigold `#E8590C` (with ink `#141A26` and paper `#FBF7EF`).

## Architecture

React 19 + Vite + Tailwind 4 + wouter, served by the template's Express/tRPC host (used only for
`/api/health`). The product is local-first and account-free, so no server round-trips are needed for
features: state is persisted in `localStorage` under one versioned key, which keeps the roadmap
readable offline and makes "no accounts in v1" true.

```
client/src/
  content/          # the editable content layer (pure data + types)
    types.ts        # Career, Skill, Resource, Opportunity, Exam, College, Project, Myth
    careers.ts      # 60+ careers with routes, skills, salary, cost, time-to-earning
    skills.ts       # skill graph: skill -> free-first resources
    projects.ts     # weekend-sized portfolio project briefs
    opportunities.ts# courses, hackathons, internships, jobs, scholarships
    streams.ts      # Class 10 stream data, quiz, myths, what-if rules
    exams.ts        # entrance exams + colleges + backup routes
    i18n/           # en/hi/te dictionaries + career title/one-liner translations
  lib/
    profile.ts      # profile types, defaults, storage helpers
    match.ts        # scoring + "why this fits you" explanation
    roadmap.ts      # deterministic roadmap generator from career + profile
    store.tsx       # React context: profile, progress, streak, saved, language
    i18n.tsx        # language provider + t()
    format.ts       # dates, currency, relative deadlines
  components/
    AppShell.tsx    # header strip, left rail, bottom nav
    Line.tsx        # station-line primitives
    CareerCard.tsx  # ticket-stub card
    StepCard.tsx    # roadmap step with done state
    OpportunityCard.tsx
    ...
  pages/
    Landing, Onboarding, Matches, CareerDetail, Plan, Explore,
    Streams, Exams, College, Launch, Profile
```

### Data flow

`Onboarding` writes a `Profile` → `match.ts` scores every career (interests 40, strengths 20,
stream eligibility 15, budget fit 10, time fit 10, stage relevance 5) and explains the top reason in
one sentence → `CareerDetail` "Make this my route" sets `activeCareerId` → `roadmap.ts` composes
five phases (Explore, Foundation, Proof, Experience, Launch) from the career's skills, projects and
opportunities, with the stage prepended when the student is still at school → `Plan` renders the
line, the single next action and progress → completions update streak and unlock the next station.

### i18n

UI chrome, onboarding, quiz, stream module, empty states and buttons are fully translated into
English, Hindi and Telugu. Career titles and one-liners are translated per career. Long-form
content (day-in-the-life, project briefs) stays in English with a small "source: English" note,
so the app never shows a half-translated sentence.

### Acceptance mapping

- Tap-only onboarding in < 3 min: 10 steps, all options.
- One highlighted next action on every signed-in screen: `nextAction()` in `roadmap.ts`.
- Career pages state subjects, skills, salary, cost, time to first job: `CareerDetail`.
- Steps carry verified source-labelled links, time estimates, completion.
- Progress/streak/saved persist offline via `localStorage`.
- 360px: single column, no horizontal scroll, bottom nav.
