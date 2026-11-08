# Hasad (حصاد)

**A nutrition, meal-planning and food-budget app made for many languages and many countries' home cooking.**

Hasad tracks what you eat against your calorie and macro targets, knows what food you already have at home, plans your week around it, and keeps an eye on what you spend. AI helps with planning and logging, but the app itself checks every number the AI suggests. It starts with English and Arabic, and with Egyptian dishes and prices; more languages and more countries' dishes come after launch.

> **Status:** in development, iOS first. Phases 0 to 3 of a 9-phase plan are done; Phase 4 (photo AI) is in progress. The code is in a private repository; I'm glad to give interviewers read access or walk through it on a call ([contact](#contact)).

<table>
  <tr>
    <td><img src="screenshots/en-light-today.png" width="220" alt="Today: calories and macros left, a 7-day chart, today's food budget and what's planned next"></td>
    <td><img src="screenshots/en-light-plan.png" width="220" alt="Plan: a day of planned meals with Auto-plan"></td>
    <td><img src="screenshots/en-light-kitchen.png" width="220" alt="Kitchen: food at home, sorted by what to use first"></td>
    <td><img src="screenshots/ar-light-today.png" width="220" alt="Today in Arabic, laid out right to left"></td>
  </tr>
  <tr>
    <td align="center"><sub>Today</sub></td>
    <td align="center"><sub>Weekly planner</sub></td>
    <td align="center"><sub>Kitchen list with expiry dates</sub></td>
    <td align="center"><sub>Full Arabic, right to left</sub></td>
  </tr>
  <tr>
    <td><img src="screenshots/en-light-ready-now.png" width="220" alt="Meals you can make now, and meals missing one or two items"></td>
    <td><img src="screenshots/en-light-week.png" width="220" alt="This week: averages, totals and days closest to target"></td>
    <td><img src="screenshots/en-dark-today.png" width="220" alt="Today in the dark theme"></td>
    <td><img src="screenshots/en-light-onboarding-plan.png" width="220" alt="Onboarding: the daily target worked out from the profile"></td>
  </tr>
  <tr>
    <td align="center"><sub>What you can make, and almost-there meals</sub></td>
    <td align="center"><sub>Weekly summary</sub></td>
    <td align="center"><sub>Dark theme</sub></td>
    <td align="center"><sub>Targets worked out in onboarding</sub></td>
  </tr>
</table>

<sub>Screenshots from the iOS Simulator with made-up demo data.</sub>

## At a glance

| | |
|---|---|
| Platform | Flutter (iOS first; Android, Windows and web planned from the same codebase) |
| Backend | Supabase: Postgres with row-level security, auth, and a TypeScript (Deno) edge function as the AI gateway |
| Local data | Drift (SQLite), offline first; the account is optional and only adds backup and sync |
| Languages | English and Arabic so far (every screen mirrors right to left in Arabic), built so a new language is mostly a new translation file; light and dark themes |
| Countries | Egypt first: its home dishes, and prices in Egyptian pounds. Built so more countries and their dishes can follow after launch |
| Tests | 2,700+ Flutter tests, 95 gateway tests and a 396-check access-rule test, run in CI on every push |
| Pace | 211 commits from 15 Oct to 7 Nov 2026, in phases with written "done when" checks |

## What it does (built so far)

- **Logging:** search, recents and quick picks; barcode lookup (Hasad's own list, then Open Food Facts); or describe a meal in words, typed or spoken, and check the foods it found before logging.
- **Today:** calories and macros left, a 7-day chart, today's food budget, and what's planned next.
- **Kitchen:** the food you have at home, with expiry dates, "use first" and reminders. It shows meals you can make now, and meals missing only one or two items.
- **Planning:** a Monday-to-Sunday planner, by hand or with AI Auto-plan and Swap. Also cooking mode with timers, and leftovers and meal prep.
- **Smart targets:** targets worked out from the profile. Rebalancing after a big meal, a weekly check-in and adaptive targets all follow plain rules inside fixed safety limits.
- **Food rules:** allergy, halal and diet filters enforced in code everywhere, with tests for every allergen.
- **Taste:** thumbs up or down on foods and recipes, which reorders suggestions.
- **Nutrients:** a fibre card and gentle iron and calcium notes.
- **Ramadan fasting mode:** suhoor and iftar planning. It's built but switched off until launch.

**Next:** photo logging, menus and fridge photos (Phase 4, in progress); prices and a shopping list (5); recipe import from videos (6); Apple Health, widgets and shared households (7); subscriptions and Android (8); launch (9).

## Engineering highlights

### "AI proposes, the app verifies"
The AI never supplies a number the app trusts. It may only choose foods from the list the app sends, by key, with gram amounts. Hasad then:
- works out every calorie, macro and price from its own food database (117 of 150 foods verified against USDA data, the rest marked as estimates);
- checks each answer against a strict format, the allowed foods, the person's allergy and halal filters, portion limits and the target tolerances, then again before saving;
- retries a bad answer once, then falls back calmly;
- never changes a target or a plan until the person confirms.

### An AI gateway, not AI in the app
- **Gateway duties:** every AI request goes through a Supabase edge function. It checks sign-in and age (adults only), applies per-person daily limits (counted in Egypt time), answers repeats from a 10-minute cache, and has an off switch.
- **Logs keep cost, not content:** usage rows record the feature, tokens and estimated cost, never what people typed.
- **Prompts as versioned files:** prompts are versioned files on the server, and answers use structured output.
- **No API key ships in the app:** a build check proves that only the two public values are inside the app.

### Built in sample mode, on purpose
During development the gateway answers from saved test answers instead of a paid model:
- **Test sets:** a 100-person meal-plan set and smaller sets for recipes, descriptions and fasting plans.
- **Wrong-answer sets:** they prove each check catches its mistake.
- **Cost estimate tool:** compares models against a $2 a month ceiling per person.
- **Samples never leak:** sample answers are tagged on screen and can never reach a release build (enforced by a test and a build check).
- **Live mode:** it's written and tested with a fake. Connecting the real model is the last step before launch.

### Offline first, with sync
- **No account needed:** everything works signed out and offline.
- **Sync:** an optional account syncs through a small engine (newest change wins, delete markers, an offline queue).
- **Migrations:** the phone database is at schema version 11, with generated migration tests.
- **Access rules:** every online table has row-level security, and an automated check signs in as two test accounts to prove neither can reach the other's rows.

### Built for many languages and countries
- **Languages:** no text is hard-coded. Every text goes through translation files, English and Arabic so far (about 1,250 strings each), and layouts use start and end, so right-to-left languages are a full mirror. A new language is mostly a new file.
- **Countries:** the food list and its dishes come from data files, not code, and the country is a setting. Egypt is the first; a project rule keeps the currency, prices and dish list replaceable, so more countries can follow.
- **Design system:** colours, type and spacing come only from design tokens.
- **Accessibility:** tests check tap targets of at least 44 px, text scaling up to 2x and right-to-left layout across the app's screens.

### Ready for more platforms
Camera, notifications, speech, sharing and links sit behind interfaces in one folder, with "not available" versions. Feature code never touches a platform API directly, and import-boundary tests enforce it.

```mermaid
flowchart LR
  subgraph Phone["Flutter app"]
    UI["Screens<br/>(Riverpod)"] --> Domain["Domain rules<br/>(pure Dart: targets, filters,<br/>AI answer checks)"]
    Domain --> Local[("Drift / SQLite")]
    Domain --> Remote["Repositories"]
  end
  Remote --> Auth["Supabase Auth"]
  Remote --> DB[("Postgres<br/>row-level security")]
  Remote --> GW["AI gateway<br/>(edge function)"]
  GW --> Claude["Claude API<br/>(connected at launch)"]
  Remote --> OFF["Open Food Facts"]
```

## How it's built: AI-assisted engineering

Hasad is a solo project built with **Claude Code**, Anthropic's AI coding agent, as my pair programmer. I own the product and the decisions; the agent writes most of the code, inside rules I set and checks that run on every change.

- **Specs first.** Each feature has a product page with its behaviour and open questions. There's a phased plan with "done when" checks, and every decision is logged with the date and the reason.
- **Design before code.** No screen is built without an approved preview: over 280 preview boards so far, covering English and Arabic, light and dark.
- **Guardrails as code.** A project rules file sets 18 hard rules, for example: design tokens only, no hard-coded text, every paid feature behind an entitlements check, platform code behind interfaces, and AI numbers checked by code. Tests and import-boundary checks enforce them, and CI runs format, analyze and all tests on every push.
- **Small, verified slices.** Each phase is cut into slices. The cycle per slice is preview, approval, build, tests, commit and push, then a hand-over note. A coordinating agent session plans each phase and starts a separate session per slice, so work stays focused and reviewable.
- **Human decisions.** Scope, trade-offs, privacy choices, limits and cost ceilings are mine, made from options with written recommendations. For example: no paid AI during development, photos never stored, and a $2 a month AI ceiling per person.

What this shows: turning an idea into specifications, directing an AI agent safely and productively, and keeping quality, security and privacy measurable at speed.

## Roadmap

| Phase | Scope | Status |
|---|---|---|
| 0 | Foundations: design system, navigation, English and Arabic | Done |
| 1 | Local core: onboarding, targets, logging, Today, weekly view, manual planner | Done |
| 2 | Accounts and sync, barcode lookup, kitchen list, expiry reminders, filters, taste votes | Done |
| 3 | AI planning, recipes, cooking mode, describe-what-you-ate, smart targets, nutrients | Done |
| 4 | Photo AI: photo logging, menus and dishes, fridge photos | In progress |
| 5 | Local prices, shopping list, budget swaps | Planned |
| 6 | Recipe import from short videos | Planned |
| 7 | Apple Health, widgets, shared households | Planned |
| 8 | Subscriptions, Android, Windows, web | Planned |
| 9 | Launch: TestFlight, real devices, reviews, live AI, App Store | Planned |
| After launch | More languages, and more countries with their own dishes and prices | Planned |

## Contact

**Raheem Koueider**, full-stack and mobile developer
[LinkedIn](https://www.linkedin.com/in/raheem-koueider) · raheem.koueider@gmail.com · [GitHub](https://github.com/raheemgk)

Code walkthroughs and read access to the private repository are available on request.
