# Hasad (حصاد)

**A nutrition, meal-planning and food-budget app made for many languages and many countries' home cooking.**

Hasad tracks what you eat against your calorie and macro targets, knows what food you already have at home, plans your week around it, and keeps an eye on what you spend. AI helps with planning and logging, but the app itself checks every number the AI suggests. It starts with English and Arabic, and with Egyptian dishes and prices; more languages and more countries' dishes come after launch.

> **Status:** in development, iOS first. Phases 0 to 7 of a 9-phase plan are done; Phase 8 (a paid tier, Android and a web app) is in progress. The code is in a private repository; I'm glad to give interviewers read access or walk through it on a call ([contact](#contact)).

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
    <td><img src="screenshots/en-light-shop.png" width="220" alt="Shop: the week's list at one store against the weekly budget, with a price-drop note and a cheaper swap; every price is a tagged example"></td>
    <td><img src="screenshots/en-dark-today.png" width="220" alt="Today in the dark theme"></td>
    <td><img src="screenshots/en-light-household.png" width="220" alt="Household: two people share the kitchen and the shopping list; everything else stays each person's own"></td>
  </tr>
  <tr>
    <td align="center"><sub>What you can make, and almost-there meals</sub></td>
    <td align="center"><sub>Shopping list and budget</sub></td>
    <td align="center"><sub>Dark theme</sub></td>
    <td align="center"><sub>A shared household</sub></td>
  </tr>
</table>

<sub>Screenshots from the iOS Simulator with made-up demo data. Until launch every price is a tagged example at a made-up store.</sub>

## At a glance

| | |
|---|---|
| Platform | Flutter (iOS first; Android and a web app being built now, Windows after launch, all from the same codebase) |
| Backend | Supabase: Postgres with row-level security, auth, and a TypeScript (Deno) edge function as the AI gateway |
| Local data | Drift (SQLite), offline first; the account is optional and only adds backup and sync |
| Languages | English and Arabic so far (every screen mirrors right to left in Arabic), built so a new language is mostly a new translation file; light and dark themes |
| Countries | Egypt first: its home dishes, and money in Egyptian pounds. Every amount is stored with its currency, from data, so more countries and their dishes can follow after launch |
| Tests | 4,400+ Flutter tests, 147 gateway tests and a 603-check access-rule test, run in CI on every push |
| Pace | 476 commits from 15 Oct to 3 Dec 2026, in phases with written "done when" checks |

## What it does (built so far)

- **Logging:** search, recents and quick picks; barcode lookup (Hasad's own list, then Open Food Facts); describe a meal in words, typed or spoken; or take a photo of the meal. Either way, you check the foods it found before anything is logged.
- **Photos:** log a meal from a photo, check a restaurant menu or a delivery dish against what's left of your day (up to two best fits, picked by code), or add several kitchen foods from one photo of your fridge. Every answer is labelled as an estimate with a confidence word, easy to correct, and **photos are never stored**.
- **Today:** calories and macros left, a 7-day chart, today's food budget, and what's planned next.
- **Kitchen:** the food you have at home, with expiry dates, "use first" and reminders. It shows meals you can make now, and meals missing only one or two items.
- **Planning:** a Monday-to-Sunday planner, by hand or with AI Auto-plan and Swap. Also cooking mode with timers, and leftovers and meal prep.
- **Shopping and budget:** your week's plan becomes a shopping list, minus what's already in your kitchen, in whole packs at the one store where the whole list costs least, with a total against your weekly budget. Every price shows its store and how old it is (older than 30 days counts as an estimate). Cheaper swaps with the same protein, a cheaper store for single items, 6 months of price history and price-drop notes, all worked out by code and never applied without a yes. Until launch every price is a tagged example at a made-up store.
- **Recipes from reels:** share a cooking reel or video to Hasad from another app, or paste its link or caption, and get a recipe you can edit, with what you have and what you need (with prices), Add to plan and Add to Shop. The creator is always credited, and **no video or caption is kept**. YouTube links fill in their title and channel; reading the spoken words of your own video is built but switched off until legal advice.
- **Apple Health:** your weight comes in from Health, and what you log (and the weights you type) goes out to it, never written twice. A weight read from Health stays on the phone: it never reaches Hasad's online copy or AI, and changes nothing by itself.
- **Widgets:** calories left as a ring and your next meal, on the Home Screen and the Lock Screen, in both languages.
- **A shared household:** up to six adults share the kitchen and the shopping list, joined with a one-time code that works for 48 hours. Each phone adds only the ingredients its own plan needs; everyone's targets, logs and plan stay their own.
- **Smart targets:** targets worked out from the profile. Rebalancing after a big meal, a weekly check-in and adaptive targets all follow plain rules inside fixed safety limits.
- **Food rules:** allergy, halal and diet filters enforced in code everywhere, with tests for every allergen.
- **Taste:** thumbs up or down on foods and recipes, which reorders suggestions.
- **Nutrients:** a fibre card and gentle iron and calcium notes.
- **Ramadan fasting mode:** suhoor and iftar planning. It's built but switched off until launch.

**Next:** a paid tier (Hasad Plus), Android and a web app (Phase 8, in progress); launch (9). Windows and an Apple Watch app come after launch.

## Engineering highlights

### "AI proposes, the app verifies"
The AI never supplies a number the app trusts. It may only choose foods from the list the app sends, by key, with gram amounts. Hasad then:
- works out every calorie and macro from its own food database (117 of 150 foods verified against USDA data, the rest marked as estimates), and every price from its own price list;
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
- **Test sets:** a 100-person meal-plan set and smaller sets for recipes, descriptions, fasting plans and photos (free-licence food photos and made-up menus, matched by fingerprint).
- **Wrong-answer sets:** they prove each check catches its mistake.
- **Cost estimate tool:** compares models against a $2 a month ceiling per person.
- **Samples never leak:** sample answers are tagged on screen and can never reach a release build (enforced by a test and a build check).
- **Live mode:** it's written and tested with a fake. Connecting the real model is the last step before launch.

### Photos without keeping photos
- **Cleaned on the phone:** a photo is shrunk and stripped of its hidden data (location, time, camera details) by Hasad's own code before it leaves the phone; only a tag saying which way up it is stays. The gateway refuses any photo that still carries more.
- **Sent once, never stored:** not on the phone, not on the server, not in the cache or the usage logs (they count tokens from the photo's size, never its bytes). A read-only check across every online table found no photo in any row.
- **Same rules as text AI:** the AI may only name foods from the person's allowed list, with grams and a confidence level; code works out every number, and nothing is logged or added until the person confirms.
- **Honest about accuracy:** a scoring tool measures photo estimates against weighed meals. Until launch it runs on sample answers with made-up "true" numbers, so it proves the tool, not the accuracy; the real test (100 weighed meals, within 20% of calories) runs with the live model before launch.

### Honest prices
- **A curated list, never scraped:** no grocery store offers a public price API, so prices come from a list the project keeps: shared, read-only tables anyone can read and only an import changes, with a copy on the phone so everything works offline. Store prices are never copied with a tool.
- **Store and age on every price:** a price older than 30 days counts as an estimate ("~"), and so does any total that includes it.
- **What you buy isn't what you eat:** the list turns the cooked rice in a plan into raw rice to buy, with factors worked out from USDA raw and cooked values by the import tool, never typed.
- **Examples can't leak:** until launch every price is an example at a made-up store, tagged on screen and unknown in a release build, and a build check fails while any example price is inside the app.
- **Money in any currency:** amounts are whole minor units with a currency code from data, so a second country is mostly new data files.

### Recipes from reels, with nothing kept
- **Links and text only:** Hasad's own small Swift share extension accepts a link and text, never a video or a file, and hands them over through a shared folder that holds one item for at most 24 hours. YouTube's free details (the title and channel) come from one allow-listed address; Instagram, TikTok and Facebook captions are pasted.
- **Checked by code:** the AI may only use foods from the app's list, and code refuses a recipe whose steps copy the caption (8 English or 6 Arabic words in a row) or whose caption names none of its foods (also by emoji, Franco-Arabic spelling or a short Arabic name).
- **Proved, not promised:** every test caption carries a made-up marker word. After the whole flow, tests and a byte-by-byte search of the simulator's app folders, plus a count of the online rows, must find it nowhere. That search caught iOS's app-switcher snapshot holding a pasted caption, so Hasad now covers its screen with its launch screen whenever it goes to the background.
- **Always credited:** each saved recipe keeps the platform, the creator's name and the link, with tracking parts removed.

### Sharing only what's shared
- **Apple Health:** Hasad asks only to read weight and to write what it logs. Everything it writes carries a sync id, so an edit replaces the entry and nothing is written twice. A weight read from Health stays on the phone: never backed up, never sent to AI, never in logs.
- **Households:** members share only the kitchen and the shopping list. Each phone adds just the ingredients its plan needs, never meals or names. Every household table has row-level security for current members only, and the access-rule check covers members, outsiders, removed members and invite codes.
- **Two phones, one list:** the later change wins for an item, with a guard so a phone whose clock runs ahead can't always win.

### Offline first, with sync
- **No account needed:** everything works signed out and offline.
- **Sync:** an optional account syncs through a small engine (newest change wins, delete markers, an offline queue), and a first sign-in asks which profile to keep when the phone's and the account's differ.
- **Migrations:** the phone database is at schema version 17, with generated migration tests.
- **Access rules:** every online table has row-level security, and an automated check signs in as two test accounts to prove neither can reach the other's rows.

### Built for many languages and countries
- **Languages:** no text is hard-coded. Every text goes through translation files, English and Arabic so far (about 1,800 strings each), and layouts use start and end, so right-to-left languages are a full mirror. A new language is mostly a new file.
- **Countries:** the food list and its dishes come from data files, not code, and the country is a setting. Egypt is the first; a project rule keeps the currency, prices and dish list replaceable, so more countries can follow.
- **Design system:** colours, type and spacing come only from design tokens.
- **Accessibility:** tests check tap targets of at least 44 px, text scaling up to 2x and right-to-left layout across the app's screens.

### Ready for more platforms
Camera, notifications, speech, sharing, links, Apple Health and widgets sit behind interfaces in one folder, with "not available" versions. Feature code never touches a platform API directly, and import-boundary tests enforce it. Android and a web app are being built on these interfaces now.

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
- **Design before code.** No screen is built without an approved preview: 421 preview boards so far, covering English and Arabic, light and dark.
- **Guardrails as code.** A project rules file sets 24 hard rules, for example: design tokens only, no hard-coded text, every paid feature behind an entitlements check, platform code behind interfaces, and AI numbers checked by code. Tests and import-boundary checks enforce them, and CI runs format, analyze and all tests on every push.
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
| 4 | Photo AI: photo logging, menus and dishes, fridge photos | Done |
| 5 | Local prices, shopping list, budget swaps | Done |
| 6 | Recipe import from cooking reels and videos | Done |
| 7 | Apple Health, widgets, shared households | Done |
| 8 | A paid tier (Hasad Plus), Android, a web app | In progress |
| 9 | Launch: TestFlight, real devices, reviews, live AI, App Store and Google Play | Planned |
| After launch | More languages, more countries with their own dishes and prices, Windows, and an Apple Watch app | Planned |

## Contact

**Raheem Koueider**, full-stack and mobile developer
[LinkedIn](https://www.linkedin.com/in/raheem-koueider) · raheem.koueider@gmail.com · [GitHub](https://github.com/raheemgk)

Code walkthroughs and read access to the private repository are available on request.
