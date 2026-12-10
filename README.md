# IronPath

A client-side fitness **PWA**: customized training plans, BMR/TDEE calorie targets, and an allergy-aware diet proposal. There is **no backend** — everything runs in the browser and persists to `localStorage`.

## Features

- **Onboarding wizard** → builds your profile (sex, age, height, weight, body fat, activity level, goal, equipment, training days, allergies, diet style).
- **Goals** — strength / mass / fat loss / endurance. Each goal drives the training split, the calorie factor, and the macro split.
- **Calorie engine** — BMR (Mifflin–St Jeor, or Katch–McArdle when body fat is known) → TDEE → goal-adjusted target, plus protein / carbs / fat and daily water.
- **Weight-adaptive diet** — calories recompute from your **latest logged weight**; an accent notice appears when it drifts by ≥ 2 kg, so the plan never clings to a stale number.
- **Training periodization** — 4-week blocks with a deload week, plus a manual **cycle** control that rotates exercises and increases load as you progress.
- **Diet generator** — 7-day meal plan that respects allergies and diet style, with per-meal macros, prep time, instructions, and a categorized **shopping list**.
- **Progress** — weight log with a chart, workout streak, and XP.
- **Print / PDF export** — print-optimized sheets for a training week and for the diet week + shopping list. Use the browser dialog to **Save as PDF** or print directly (ink-friendly, page-break aware).
- **PL / EN** interface toggle; exercise and meal content is bilingual.
- **PWA** — installable manifest, fully static and offline-friendly.

## Tech stack

- [Next.js](https://nextjs.org) 16 (App Router, Turbopack, static prerender)
- React 19 + TypeScript (strict)
- Tailwind CSS v4
- Zustand (persisted store)
- Recharts, Framer Motion

## Getting started

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

Build and run in production:

```bash
npm run build
npm run start
```

Lint and type-check:

```bash
npm run lint
./node_modules/.bin/tsc --noEmit
```

## Project structure

```
src/
  app/            routes: landing, onboarding, dashboard, training, diet, progress
  components/     UI primitives, layout shell, print sheets
  lib/            pure generators (training, diet, calculations), store, i18n, types
public/           manifest + icons
```

The training/diet/calorie logic in `src/lib` is deterministic and framework-free, so it can be unit-tested or reused outside React.

## Data & privacy

No server, no accounts. Your profile, weight log, and workout history live in `localStorage` (key `ironpath-store`); the language preference in `ironpath-lang`. Clearing site data — or **Settings → reset** — wipes everything and starts onboarding over.