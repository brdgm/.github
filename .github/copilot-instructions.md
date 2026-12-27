# brdgm.me Solo Helper Applications - Copilot Instructions

## Architecture Overview

This workspace contains **board game solo helper applications** built with Vue 3 + TypeScript. Each `*-solo-helper` project is a PWA that replaces the physical solo/automa components (card decks, AI boards, dice, ...) of a board game and guides the player through the solo rules against an AI opponent (the "bot"). They are published at `https://brdgm.me/<appDeployName>/`.

### Key Components

- **brdgm-commons**: Shared library with components and utilities used by all apps (see [brdgm-commons Integration](#brdgm-commons-integration))
- **Solo Helper Projects** (`*-solo-helper`): One Vue 3 PWA per board game
- **brdgm.github.io**: Deployment target and game index website (`games-index.json`, `resources/images/games/<appDeployName>.webp`)
- **.github**: Central Copilot instructions, skills and release-drafter config. CI/CD logic lives in shared GitHub Actions (`brdgm/github-action-build`, `-deploy`, `-release`, `-test-e2e`, `-release-drafter`) and `brdgm/renovate-config`
- **brdgm-resources** (private): Internal resources, incl. the game sources and the app plan per app in `apps/<appDeployName>/` (see [Game Resources](#game-resources-brdgm-resources))

## Game Resources (brdgm-resources)

Rulebook PDFs, scans of the solo cards and solo components, their Markdown transcriptions, the glossary and the confirmed app plan are stored in the **private** repo `brdgm/brdgm-resources` (usually checked out next to the app repos), one folder per app:

```
brdgm-resources/apps/<appDeployName>/
├── rules/          # rulebook PDFs + transcriptions (solo-rules-en.md, solo-rules-de.md, rules-en.md, ...)
├── cards/          # card scans / print-and-play files + <deck>-cards.md
├── components/     # solo board and other solo components (scans) + <component>.md
├── images/         # optional page renders/crops
├── glossary.md     # EN/DE terms and {icon-name}s
└── app-plan.md     # confirmed app plan incl. implementation status
```

- The resource folder uses the app's `appDeployName` from `package.json`, without the `-solo-helper` suffix of the app repo.
- These files are **never stored in the public app repos** and never referenced by app code, tests or build. Do not copy longer rules passages into code or comments.
- When working on an app, look for its folder there: it is the primary source for rules, solo cards, terms and the decisions of the plan. Prefer it over guessing or re-reading PDFs. Keep `app-plan.md` up to date when decisions change.
- Only apps created with the `create-solo-helper-app` skill (2026 onwards, e.g. `sixty-below`) have such a folder. Older apps have none - that is fine, just continue without it. Exception: `apps/south-tigris/german-translation.md` contains the rules for the German texts of the three `south-tigris-*` apps - read it before changing their `de.json`.
- **Repo not in the workspace**: if `brdgm-resources` is not part of the workspace and the app has (or may have) a resources folder - i.e. it was created with the skill, or is newer than the apps listed in [Reference Implementations](#reference-implementations-important), or the GitHub tools show `apps/<appDeployName>` in `brdgm/brdgm-resources` - ask the user (ask-questions tool) to add `brdgm-resources` to the workspace before working with rules, cards or the plan. Do not continue on guessed rules.

## Reference Implementations (Important)

The apps were created over several years (2022 → today). **Implementation quality, structure and solution approaches improved significantly over time. The old apps are NOT good references.**

When looking for a template for a new feature, a pattern, or the skeleton of a new app:

1. **Always look at the latest implementations first.**
2. Only fall back to older apps if no similar feature exists in the latest ones - and then adapt the solution to the current patterns instead of copying it as-is.
3. Never introduce patterns found only in legacy apps into newer apps.
4. The rules in this file take precedence over existing code - even the preferred references contain a few deviations (e.g. `Object.values(Expansion)` in `ExpansionsSetup.vue` instead of `getAllEnumValues`). Do not copy such deviations into new code.
5. Take **architecture, look & feel and usage patterns** from the references, but write the code below according to the [Code Quality Guidelines](#code-quality-guidelines). Known code smells that appear even in recent apps are listed there in the "Do Not Copy" tables.

| Category | Apps (newest first) |
|----------|---------------------|
| ✅ **Preferred references** (2025–2026) | `south-tigris-scholars`, `south-tigris-inventors`, `south-tigris-wayfarers`, `galactic-cruise`, `maracaibo`, `seti`, `grand-austria-hotel` |
| ⚠️ Acceptable fallback (2024 – early 2025) | `clans-of-caledonia`, `thiefdom`, `millennia`, `civolution`, `barrage`, `age-of-innovation`, `apiary`, `el-burro`, `gaia-project`, `welcome-to-the-moon`, `fractal` |
| 🚧 **In development - not a reference yet** | `bloomworks` (solo mode not finished) |
| ❌ **Legacy - do not use as template** (2022–2023) | `dinogenics`, `carnegie`, `roll-for-the-galaxy`, `ultimate-railroads`, `praga-caput-regni`, `autobahn`, `weather-machine`, `skymines`, `joan-of-arc-orleans`, `terra-mystica`, `stroganov`, `ark-nova`, `rurik`, `monumental`, `blitzkrieg` |

The creation date of an app can be checked with `git log --reverse --format=%ad --date=short` (first line) in the app repository. Apps created after this list was written are even better references.

Typical signs of a legacy implementation: store id `${name}.store`, no `tests/unit/helper/` mock helpers, game logic implemented inside views, no `NavigationState`/`RouteCalculator`, view names like `RoundPlayer`/`RoundBot`.

### Where to Find Good Examples

| Need | Look at |
|------|---------|
| Minimal, clean app skeleton | `south-tigris-scholars`, `seti` |
| Card deck with draw/discard/reshuffle and persistence | `CardDeck.ts` in `south-tigris-scholars`, `seti` |
| Bot action with "Executed" / "Not Possible" steps (`.../bot/action/:action` routes) | `seti` (`RoundTurnBot.vue`), `south-tigris-scholars` (`TurnBot.vue`) |
| Complex turn order, passing, `RouteCalculator` | `seti` (`RouteCalculator.ts`, `getTurnOrder.ts`), `grand-austria-hotel` |
| Rounds + turns, round start screens | `grand-austria-hotel` (`RoundStart.vue`, `TurnPlayer.vue`, `TurnBot.vue`), `south-tigris-inventors` (`RoundStart.vue`) |
| Pre/post steps or fixed phases per round | `grand-austria-hotel` (`RoundStart`, `RoundEnd`), `galactic-cruise` (`TurnPlayerAdvanceShips`, `EndOfRound`), `clans-of-caledonia`, `millennia` |
| Setup randomizer (random tiles/goals) | `seti` (`getRandomGoldScoreTileSetup`, `SetupGameBoard.vue`), `galactic-cruise` (`getActionSetup`, `getDevelopmentSetup`) |
| Multiple selectable bot variants in one app | `maracaibo` (`jacques/`, `jean/` subfolders) |
| Action display with rules help modal | `ActionBox.vue` + `components/*/action/Action*.vue` in `south-tigris-scholars`, `seti` |
| Difficulty level slider, expansion toggles | `components/setup/DifficultyLevel.vue`, `ExpansionsSetup.vue` in `seti` |
| Simple final scoring table (default) | `south-tigris-scholars`, `seti` (`GameEnd.vue`, `FinalScoring.vue`) |
| End-of-game amount entry + anonymous game stats (Karma Games apps only) | `clans-of-caledonia`, `thiefdom`, `millennia` (`EndOfGameAmounts.vue`, `FinalScoring.vue`) |
| Rules / FAQ modals | `galactic-cruise` (`components/rules/`) |
| Bot status side bar (display only, no editable values) | `SideBar.vue` in `seti`, `galactic-cruise`, `south-tigris-scholars` |

## Consistency Across Apps

- New apps should **look and behave like the existing (latest) apps**: same skeleton, same screen flow (home → setup → turns → end of game), same header/footer, same button styles, same footer buttons, same credits modal, same i18n keys for shared texts.
- Reuse the same patterns where appropriate. If a different pattern or a new UI element fits the game's use case clearly better, it may be introduced - keep it consistent with the overall look & feel.
- **Reuse as much as possible from brdgm-commons**. If a generic utility/component is needed that does not exist yet, consider adding it to brdgm-commons instead of the app.
- To create a new app, use the `create-solo-helper-app` skill (`.github/skills/create-solo-helper-app/SKILL.md`).

## Project Structure

Structure of the latest apps (subfolder names of `components/` vary slightly: `round/` or `turn/`):

```
src/
├── App.vue                 # AppHeader, AppFooter, router-view, error/PWA-update/credits modals
├── main.ts                 # createApp + Pinia (persistedstate) + router + i18n + bootstrap
├── i18n.ts                 # vue-i18n (legacy: false), messages from @intlify/unplugin-vue-i18n
├── router/index.ts         # Routes + createRouterMatomoTracking from brdgm-commons
├── store/state.ts          # Pinia store + all persistence interfaces
├── services/               # Game logic (no UI code, unit tested)
│   ├── enum/               # Game constants as TypeScript enums (one enum per file, default export)
│   ├── Card.ts             # Card interface (+ CardAction)
│   ├── Cards.ts            # Static card list, get(id) / getAll()
│   ├── CardDeck.ts         # Card deck with new() / fromPersistence() / toPersistence()
│   ├── BotActions.ts       # Bot logic for current card/turn
│   └── RouteCalculator.ts  # Next/back routes (when turn order is non-trivial)
├── util/                   # NavigationState.ts + small single-function helpers (getXxx.ts)
├── views/                  # Route components
├── components/
│   ├── structure/          # AppIcon, FooterButtons wrapper, shared display components
│   ├── setup/              # DifficultyLevel, ExpansionsSetup, other setup options
│   ├── round/ or turn/     # SideBar, DebugInfo, BotAction, ActionBox, action/Action*.vue
│   └── scoring/            # FinalScoring, FinalAmounts
├── assets/                 # game-<name>.webp, kofi_button_dark.png, icons/<type>/<name>.svg|webp
└── locales/                # en.json (master) + translations
tests/
├── unit/                   # Mirrors src/ (services/, util/), helper/ with mockXxx functions
└── e2e/                    # Playwright smoke test and focused integration tests
```

Typical views: `AppHome`, `SetupApp`/`SetupGame` (options like difficulty, expansions), `SetupBot`/`SetupGameBoard` (setup instructions), `TurnPlayer`/`TurnBot` or `RoundTurnPlayer`/`RoundTurnBot`, optional `RoundStart`/`RoundEnd` or phase views, `GameEnd`/`EndOfGame` (+ `EndOfGameAmounts` for Karma Games apps), `NotFound`.

## Development Workflows

```bash
npm install
npm run dev                  # Vite dev server on port 8080
npm run build                # Production build (dist/)
npm run test:unit run        # Vitest unit tests (single run)
npm run test:coverage        # Unit tests with coverage
npm run test:e2e             # Playwright e2e tests
npm run lint                 # ESLint with --fix (also validates locale JSON files against en.json)
npm run generate-pwa-assets  # Generate PWA icons from public/img/icons/app-icon.png
```

### Key Dependencies
- **Vue 3** + **TypeScript** (strict) + **Vite**
- **Pinia** with `pinia-plugin-persistedstate`
- **Vue Router** (hash history) via brdgm-commons
- **Bootstrap 5** (+ `@popperjs/core`), **Vue I18n**, **Vite PWA**, **lodash** (e.g. `shuffle`, `cloneDeep`)
- Vitest + chai + jsdom for unit tests, Playwright for e2e tests
- No type checker runs in the build (`vite build` only strips types, ESLint is not type-aware) - keep the code free of TypeScript errors in the editor (Vue - Official extension). Recent apps pass `vue-tsc --noEmit` without errors.

### Branching, Build & Deployment
- Default branch `develop`; `master` holds released versions. Features are developed in branches and merged via PR.
- **Ask before any action on GitHub**: make changes (branches, commits) only locally. Push, create/close/merge PRs, comment, trigger workflows or change any other GitHub state only after the user explicitly confirms it - this applies to bulk changes across many repos as well.
- Always squash-merge PRs. After a PR is merged, check the local repository; if it is still on the merged PR branch, switch to its default branch and delete the local PR branch. Do not discard uncommitted changes or unrelated commits: if cleanup is unsafe, stop and ask. Before force-deleting a squash-merged branch, verify its local tip matches the merged PR's head.
- Each project has `appDeployName` in `package.json`; Vite base path is `/${appDeployName}/`.
- Workflows in `.github/workflows/` (`build.yml`, `test-e2e.yml`, `deploy.yml`, `release.yml`, `release-drafter.yml`) only delegate to the shared `brdgm/github-action-*` actions - copy them unchanged from a recent app (`stats-*` inputs in `deploy.yml`/`release.yml` only for Karma Games apps).
- A `languages.json` is generated at build time from `src/locales/` for the brdgm.github.io game index.

## Critical Patterns

### State Management (`store/state.ts`)
- `export const useStateStore = defineStore(\`${name}.state\`, { ..., persist: true })` with `name` from `package.json` (legacy apps use `.store` - do not copy).
- State always contains `language`, `baseFontSize`, `setup` (game options, incl. `debugMode?`) and the game progression (`turns: Turn[]` or `rounds: Round[]` with nested turns).
- Declare every top-level persisted property in the initial state, including optional properties such as `finalScoringAmount: undefined`; adding them later to the store does not persist them.
- Actions: `resetGame()`, `storeTurn(turn)` / `storeRound(round)` / `storeRoundTurn(turn)`. Storing a turn **removes all later turns** (`filter(item => item.turn < turn.turn)`) so going back and changing a decision recalculates the future.
- All persistence interfaces (`BotPersistence`, `CardDeckPersistence`, ...) are defined and exported in `state.ts`. Persist only plain data and **IDs** (e.g. card IDs), never class instances.

### Navigation & Routing
- Router: `createRouterMatomoTracking(routes, \`${name}.route\`, appDeployName, version, 'AppHome')` - hash history, last route restored from localStorage, Matomo page tracking. Always include a catch-all `NotFound` route.
- Route params carry the game position, e.g. `/turn/:turn/player`, `/round/:round/turn/:turn/bot`, `/turn/:turn/bot/action/:action`.
- `App.vue` renders `<router-view :key="$route.fullPath"/>`, so each view is re-created on every navigation.
- **`util/NavigationState.ts`**: Constructed in each view's `setup()` via `new NavigationState(route, state)`. Reads route params with `getIntRouteParam`, restores bot state from the persisted previous turn (or initial setup), and executes the deterministic bot step (e.g. drawing the next card). Views never keep game progression in local state.
- On "Next": build the turn object (incl. `xxx.toPersistence()`), call `state.storeTurn(...)`, then `router.push(nextRoute)`. "Back" just navigates to the previous route - state is re-derived from the store.
- The first game screen immediately after "Start Game" has only "Abort Game", never "Back" to setup, even when returning to it from a later screen. Later game screens have both "Back" and "Abort Game"; the final scoring screen uses "End Game" instead of "Abort Game". The first setup screen also has no "Back".
- **Every decision can be undone with "Back"**: "Back" leads to the previous screen the player actually saw, and that screen shows the state **before its own decision**, so the player can decide again (e.g. after a misclick). Each screen derives its state only from the persisted state of the previous step (previous turn/round, or the decisions of the earlier steps of the same turn) - never from the stored result of its own decision. Watch out when a decision on step N completes the turn and the app jumps directly to the next turn: "Back" from there must return to step N without that decision, never to a "result" screen with the decision already applied. The reference apps follow this (`seti`, `south-tigris-scholars`: "Back" to the bot turn re-derives it from the previous turn). Cover it with `RouteCalculator`/`NavigationState` unit tests and a representative "Back" check in an integration test.
- Use `services/RouteCalculator.ts` when next/back routes depend on turn order or passing.

### Game Services
- **Enums**: one enum per file in `services/enum/`, string values in kebab-case (`WINDOW_BOX = 'window-box'`) - they are reused as i18n keys, icon file names and component name suffixes. Numeric enums for levels (`DifficultyLevel.LEVEL_1 = 1`).
- **Cards**: `Card.ts` interface, `Cards.ts` with a static card array, a `Map` and `get(id)` using `findMandatory` + `getAll(...)`. Each solo card has a unique `id` that matches its identifier on the physical card - a number (`12`) or a combination of letters and numbers (`A1`, `B12`, e.g. for different card types, decks or variants); `number` or `string` as fits. If the cards have no printed identifier, use an own documented scheme.
- **Stateful services** (`CardDeck`, other bot state): private constructor, state held in internal Vue `ref()`s (so the UI updates when a view calls e.g. `draw()`), getters returning `readonly` data, `static new(...)` (fresh/shuffled), `static fromPersistence(p)` and `toPersistence()`. Apart from `ref`/`readonly`, services and utils are independent of Vue: they never import components/views, `useStateStore()`, the router or i18n - views pass the needed data in.
- **BotActions**: Derives the bot actions for the current turn deterministically from navigation state/card; no UI code.
- **Difficulty levels**: `util/getDifficultyLevelSettings.ts` maps each level to a settings object (`switch` + `throw` on invalid level).
- Small pure helpers go into `util/getXxx.ts` (one default-exported function per file, each with unit tests). This includes non-trivial **VP/scoring formulas** (e.g. `getCardVP.ts` in `south-tigris-wayfarers`, `calculateTieredScores.ts` in `clans-of-caledonia`) - scoring components only bind inputs and sum up.
- Throw `TranslatableError` (brdgm-commons) for errors that should be shown translated to the user; `App.vue` shows captured errors in a modal.

### UI Patterns
- `components/structure/FooterButtons.vue`: app wrapper around commons `FooterButtons` with props `backButtonRouteTo` and `endGameButtonType` (`abortGame` during a game, `endGame` on the final screen); calls `state.resetGame()` and routes home.
- `components/structure/AppIcon.vue`: `<AppIcon type="action" :name="action.action"/>` → `src/assets/icons/<type>/<name>.<extension>`. Icons are extracted from the rulebook: **SVG** if vector graphics are available, otherwise **WebP** (set the `extension` default in `AppIcon.vue` to the predominant format). Icon file names equal the enum values.
- `BotAction.vue` renders `<component :is="\`action-${action.action}\`">` dispatching to one `action/ActionXxx.vue` per action enum value; each wraps `ActionBox.vue`, which shows the essential resolved action and opens a `ModalDialog` with execution help (`#instruction` slot, unique modal ID via Vue's `useId()` in `setup()`; older apps use `nanoid`). See [Action Boxes and Execution Help](#action-boxes-and-execution-help).
- `SideBar.vue` (floating right) shows round/turn and bot status; `DebugInfo.vue` dumps navigation state when `state.setup.debugMode` is enabled (checkbox in the credits modal); see [Debug View and State Download](#debug-view-and-state-download).
- **Button colors** (`btn btn-lg` for flow buttons) depend on the options offered on the screen:
  - Only one way to continue: a single blue button (`btn-primary`, e.g. "Next").
  - Success or failure: green (`btn-success`, e.g. "Executed") and red (`btn-danger`, e.g. "Not Possible" or another reason for the failure). **Never combine a blue button with a red one** - if there is a red button, the button to continue is green, also when it is labeled "Next".
  - Failures that are edge cases and will hardly ever happen (e.g. "Crater is full", a supply that is practically never empty): red outlined (`btn-outline-danger`) instead of filled, so they do not distract from the likely options.
- Headings `h1` per view, `h3 class="mt-4 mb-3"` for setup sections.
- Prefer Bootstrap utility classes; scoped SCSS only for game-specific layout.
- **Layout must not depend on the text length of one language.** Never tune widths or breakpoints to the English texts, other languages are often longer. Let the content determine the width. If a label and its input do not fit side by side with the label on one line, move the input below instead of squeezing the label. Related inputs stay aligned and move together.

### Debug View and State Download

Apply these requirements when creating a new app or adding/updating its debug view:

- Show `DebugInfo.vue` only when `state.setup.debugMode` is enabled. Make it available during gameplay and on **all scoring screens**, including any amounts-entry step, so problems can be analyzed during or after a game.
- Keep the entire debug view **English-only**, including labels and buttons. Do not use i18n or add locale keys for debug UI.
- Add a **Download state** button at the **bottom of the debug view, below the debug text**.
- Download a readable JSON file containing the **complete application store state**, including setup, full turn/round history and saved scoring amounts, plus the app name/version, current route and export timestamp. Include the current bot/market or equivalent navigation-state snapshot so changes not yet persisted by pressing Next are available too. Serialize services via their persistence methods, not their internal reactive fields.
- Use a descriptive filename with the app deploy name and a filesystem-safe timestamp. Download locally; do not upload or send the state automatically. Release temporary object URLs after the download has started.
- Do **not** add dedicated E2E tests or extend the smoke test solely for debug UI/state downloads. Verify the download and JSON contents with a focused manual/browser check.
- Do **not** add a README section for this developer-only feature.

### Action Boxes and Execution Help

Design for a player who already knows the rules: the app has resolved the bot's decisions; the player needs to carry out the result, not repeat that decision process. Apply this consistently to **all actions**, including fallbacks and automated status tiles when the confirmed plan includes them.

- **Action box = concise result/reminder.** Show the resolved action name or meaningful solo card icons, amounts, selected resources, concrete target and essential placement details. Keep turn-specific physical tasks visible, including secondary placements such as an extra billboard token. Prefer short labels (e.g. "Token: top right", "Billboard: floor 4") to full instructional sentences. Do not copy the entire physical card: omit unresolved parameters such as "Floor ?", selection priorities, tie breakers and fallback explanations when the app has already resolved them.
- **Help dialog = how to execute this turn.** Move routine explanatory sentences out of the box and into the dialog. Use the resolved target and quantities, and show the relevant icons there too so the dialog is understandable on its own. Explain what to take from the supply, where to place/move components and any special physical handling. Do not reproduce the full action rulebook, internal decision rules, scoring formulas or alternative branches already handled by the app. Include a priority/condition only when the player must still evaluate it from untracked board state.
- **Do not ask the player to do automated work again.** When helpful, briefly state what the app has already recorded (e.g. VP, market or garden changes). For an automated status tile, help should say that no physical board action is needed and the player can continue; it should not teach deck handling or internal selection rules. Keep required physical follow-up steps visible or on their own screen.
- **The bot takes it, the player discards it.** If the app tracks a component the bot takes, do not tell the player to "take" it. Write that the bot takes or gains it, what the player has to check (e.g. its VP), and where the component goes (discard, back to the supply). Show this on the screen before the input, not only in the help dialog.
- **Sidebar = compact ongoing status, not a duplicate card view.** Do not show the current/discard card merely because the physical solo board has a slot for it. Preserve information useful for the player's decisions in compact form (counts, track positions, relevant symbols); show a card only if its content is genuinely needed. If passing is tracked in the sidebar, omit decorative PASS banners on action boxes; still show the bot's actual passing turn when the flow calls for it.
- **Visual variants should be subtle.** Keep difficulty/expansion identification recognizable without thick borders dominating the action. Prefer the normal border width with a variant color (e.g. a 2px orange outline) over a wide colored frame.

### Internationalization
- `src/locales/en.json` is master; German (`de.json`) in most apps, other languages are community-contributed.
- Detailed conventions: `.github/instructions/i18n.instructions.md`.

### End Game Scoring and Game Statistics
- Default: simple final scoring screen (`GameEnd.vue` + `components/scoring/FinalScoring.vue`): one column for the player and one for the bot, one row per scoring category of the base game. The player's VP are entered per category with `NumberInput`, the bot's amounts are pre-filled from tracked state or entered, and VP are calculated.
- **Only apps for Karma Games titles** (`bloomworks`, `clans-of-caledonia`, `millennia`, `thiefdom`) record anonymous game statistics: `EndOfGameAmounts` → `EndOfGame`, `postGameStats(data, import.meta.env.VITE_STATS_FORM_URL, import.meta.env.VITE_STATS_FIELD_MAPPING)` in `FinalScoring.vue` `mounted()` guarded by `state.gameStatsSend`, and `stats-*` inputs in `deploy.yml`/`release.yml`. Initialize `finalScoringAmount: undefined` and `gameStatsSend: false` in the persisted store state, and reset both for a new game. Do not add statistics to other apps.

## brdgm-commons Integration

**Always use brdgm-commons** instead of duplicating functionality. Import directly from source: `@brdgm/brdgm-commons/src/...`. Use the latest released version of `@brdgm/brdgm-commons` (see `version` in `brdgm-commons/package.json`) for new apps.

### Components

| Import (`@brdgm/brdgm-commons/src/...`) | Purpose |
|-----------------------------------------|---------|
| `components/structure/AppHeader.vue` | Fixed header with brdgm.me logo, game title, language selector (emits `setLocale`) |
| `components/structure/AppFooter.vue` | Fixed footer with credits link, version, zoom buttons (emits `zoomFontSize`) |
| `components/structure/FooterButtons.vue` | Back button + end/abort game button with confirm modal (wrap it in the app's own `FooterButtons.vue`) |
| `components/structure/ModalDialog.vue` | Bootstrap modal |
| `components/form/NumberInput.vue` | Numeric input |

### Bootstrap Modals
Always use `ModalDialog` when a modal is needed - never write custom modal markup:

```vue
<ModalDialog id="myModal" :title="t('myModal.title')">
  <template #body>
    <p v-html="t('myModal.content')"/>
  </template>
</ModalDialog>
```

Props: `id` (required), `title`, `centered` (default `true`), `scrollable`, `sizeSm`/`sizeLg`/`sizeXl`, `fullscreen`/`fullscreenSmDown`/.../`fullscreenXxlDown`, `closeI18nKey` (default `action.close`). Slots: `header`, `body`, `footer`. Open via `data-bs-toggle="modal" data-bs-target="#myModal"` or programmatically with `showModal`.

### Number Inputs
For small numbers entered during the game use `NumberStepper` (text field with -/+ buttons) inside `NumberStepperGroup`, see `components/structure/` in `shackleton-base` (not part of brdgm-commons). Do not use dropdowns for numbers. Prefill inputs with the default or last known value if it rarely changes.

For larger numbers, e.g. final scoring, use `NumberInput` - never a plain `<input type="number">`:

```vue
<NumberInput v-model="score" :min="0" :max="100"/>
```

Props: `min` (default `0`), `max` (default `9999`). Supports `v-model` (value may be `undefined` → use `toNumber`) and sum expressions (e.g. `1 + 2 - 3`).

### Utilities

| Import (`@brdgm/brdgm-commons/src/util/...`) | Purpose |
|----------------------------------------------|---------|
| `array/findMandatory` | `findMandatory(array, predicate)` - find item or throw |
| `map/findMandatory` | `findMandatory(map, key)` - get item or throw |
| `array/toggleArrayItem` | Add item if missing, otherwise remove it |
| `enum/getAllEnumValues` | All values of a string or number enum |
| `enum/getPrioritizedEnumValues` | All enum values, starting with the given value (keeps cyclic order) |
| `random/randomEnum`, `randomEnumDifferentValue`, `randomEnumMultiDifferentValue` | Random enum value(s), optionally excluding values / distinct |
| `random/rollDice`, `rollDiceDifferentValue`, `rollDiceMultiDifferentValue` | Roll die (1..sides), optionally excluding values / distinct |
| `form/toNumber` | Convert optional form value to number (`undefined` → `0`) |
| `modal/showModal` | `showModal(id)`, `showModalIfExist(id)`, `showModalPreselectTab(modalId, tabId)` |
| `tab/enableTabLinksInContent` | Make `<a href="#tab-id" data-custom-toggle="tab">` links switch Bootstrap tabs |
| `router/createRouterMatomoTracking` | Router with route persistence + Matomo tracking |
| `router/getIntRouteParam` | Read numeric route param (`0` if missing) |
| `error/TranslatableError`, `error/getErrorMessage` | Errors with i18n key + params, message resolution |
| `serviceWorker/onRegisteredSWCheckForUpdate` | Periodic PWA update check (used in `App.vue`) |
| `stats/postGameStats` | Post anonymous game stats to a Google Form |

Rules:
- Never use `Object.values()` or manual lists to enumerate enums - use `getAllEnumValues` / `getPrioritizedEnumValues`.
- Never use `Math.random()` directly for enum values or dice - use the random helpers. Use lodash `shuffle` for shuffling decks.
- Never use `array.find(...)!` or `map.get(...)!` for items that must exist - use `findMandatory`.

## Testing Strategy

- **Unit tests**: Vitest (globals enabled - `describe`/`it` without import) for everything in `services/` and `util/`, including `NavigationState`. Vue components are usually not unit tested.
- Tests mirror `src/` in `tests/unit/` (e.g. `tests/unit/services/CardDeck.spec.ts` with `describe('services/CardDeck', ...)`).
- **Assertions**: `chai` (`import { expect } from 'chai'`, e.g. `expect(result).to.eq(expected)`, `.to.eql(...)` for deep equality). Use the most specific assertion, as SonarCloud flags generic ones: `.to.have.lengthOf(n)` for lengths, `.to.throw('message')` with the expected message (see `typescript.instructions.md`).
- **Mock helpers**: Reusable `mockXxx(params?)` functions in `tests/unit/helper/` (`mockState`, `mockTurn`/`mockRound`, `mockRouteLocation`, `mockCardDeck`, `mockBotPersistence`, ...), each with an optional `MockXxxParams` interface and sensible defaults. Always check this folder first and reuse/extend existing helpers instead of creating local helper functions in test files.
- Use fixed card IDs via `CardDeck.fromPersistence(...)` / mock helpers to make tests deterministic.
- **Smoke test**: `tests/e2e/smoke-test.spec.ts` contains one short representative journey from home through setup and gameplay. Reach scoring and end the game if this requires few steps; otherwise abort after representative steps. For an unfinished app, cover the implemented main flow and abort. Update it when that journey changes, not for every feature.
- **Integration tests**: Use separately named Playwright files in `tests/e2e/` for important workflows and UI/state interactions that unit tests cannot adequately cover, such as a representative undo or scoring flow. Prefer unit tests for rules, calculations and edge cases; do not duplicate their combinations or test every minor detail through the UI. Use deterministic state when needed, and run all Playwright tests in the existing E2E job. Test functional behavior, not layout, spacing or responsive appearance; check visual changes in the browser instead.
- **No live statistics from tests**: No test, including unit and smoke/E2E tests, may send game statistics to a live endpoint. Unit tests must mock the statistics sender in shared setup; tests of the sender itself must mock its network transport. For smoke/E2E tests, intercept statistics requests in shared setup for every test before any navigation, including requests from additional pages; do not rely on individual tests remembering to mock them. Block service workers in Playwright so they cannot bypass request interception. When testing final scoring, verify that the statistics request is intercepted rather than sent.
- **Coverage**: Istanbul (lcov), analyzed by SonarCloud.

## Code Style

- **No semicolons** at line ends in TypeScript/JavaScript (ESLint rule `'semi': ['error', 'never']`).
- **Single quotes** for strings and imports in TypeScript/JavaScript (convention, not enforced by ESLint). Template literals for interpolation.
- **Vue 3 Options API** with `<script lang="ts">` and `defineComponent` - see [vue-components.instructions.md](instructions/vue-components.instructions.md). Do **not** use `<script setup>`.
- Typed props: `type: Object as PropType<CardAction>`, class props like `type: NavigationState`.
- Explicit return types on computed properties and methods (`backButtonRouteTo() : string`) - required for correct `this` typing in the Options API.
- Imports via `@/` alias; one default export per file; JSDoc comments on services and non-trivial functions.
- TypeScript strict mode; prefer immutable/functional logic in services (`readonly` getters, `toSorted`, `map`/`filter`/`reduce`).
- 2-space indentation, UTF-8, final newline (`.editorconfig`).

### File Encoding (UTF-8)

All files (code, locale JSON, Markdown in `brdgm-resources`) are **UTF-8 without BOM**. German texts (ä, ö, ü, ß), `°`, `★`, typographic quotes etc. must survive every edit - a single `?` or `Ã¤` in `de.json` or a transcription is a bug.

- Create and change files with the **file create/edit tools** - never via shell output. In Windows PowerShell 5.1:
  - Piping text into a native process (`'@ | python -`, `... | node`) uses `$OutputEncoding` (ASCII) and turns every non-ASCII character into `?`.
  - `Set-Content`/`Out-File -Encoding UTF8` writes a BOM, `>`/`Out-File` without encoding writes UTF-16, `Get-Content` without `-Encoding UTF8` reads UTF-8 as ANSI (`Ã¤`).
- If a script is really needed (bulk JSON changes, checks): write the script file with the create tool, run it with `python -X utf8 script.py`, and open files with `encoding='utf-8'` (`json.dump(..., ensure_ascii=False)`). Never put non-ASCII text inline into a PowerShell command or here-string.
- After changing locale files or transcriptions, **verify** that no characters were replaced: search the changed files for `[A-Za-zäöü]\?[a-zäöüß]`, `Ã`, `Â`, `â€` and `\uFFFD` - there must be no hits (except URLs with query strings). Fix every hit before finishing.

## Code Quality Guidelines

The look & feel and usage patterns stay the same as in the existing apps, but new code follows best practices that take precedence over patterns found in existing apps (based on an audit of the apps since 2024). They live in separate instruction files - **read them before writing or reviewing code**, even when copying from a reference app:

- [vue-components.instructions.md](instructions/vue-components.instructions.md) (`.vue`): Options API rules (why it is kept, `setup()`/`data()`/`computed`/`methods` split), props, typed emits, `v-model` via computed get/set, no DOM access, `useId()` for modal IDs, accessibility, `v-for` keys, component size, smells not to copy.
- [typescript.instructions.md](instructions/typescript.instructions.md) (`src/**/*.ts`, `tests/**/*.ts`): layering of services/util, reactivity in stateful services, VP formulas in `util/` with tests, strict typing, ESLint config, smells not to copy.
- [i18n.instructions.md](instructions/i18n.instructions.md) (locales, views, components): translation keys and markup.

## Common Tasks

- **New app**: Use the `create-solo-helper-app` skill. It guides through the usual order: sources and analysis of the solo rules and **all solo cards** (stored in `brdgm-resources`) → detailed, user-confirmed plan (what the app automates vs. what the player does, views, sidebar; saved as `app-plan.md` in `brdgm-resources`) → skeleton → assets/icons → card definitions → core services (`CardDeck`) → setup screens, player/bot turn views and end game scoring → game statistics (Karma Games only).
- **New game feature**: Check the app's [Game Resources](#game-resources-brdgm-resources) folder (if it exists) for the rules and the plan → find the closest feature in the preferred reference apps → add enums/services/utils with unit tests → extend `state.ts` persistence → adapt `NavigationState` → add/extend views and components → add `en.json` (and `de.json` if present) keys.
- **Bot behavior**: Implement deterministically in `services/BotActions.ts` (or dedicated services), driven by `NavigationState`; cover with unit tests.
- **Translations**: New locale = new JSON file in `src/locales/` with identical keys to `en.json` (lint validates keys and placeholders).
- **PWA icons**: Replace `public/img/icons/app-icon.png`, run `npm run generate-pwa-assets`.

## Subagent Model Selection

The user explicitly wants the agent to choose the model for every subagent (`model` parameter of the `task` tool) by task type, to use tokens and model prices efficiently. Use the **latest version** of the three Claude families. Currently these are `claude-haiku-5.5`, `claude-sonnet-5.5` and `claude-opus-5.5`; switch to newer versions of the same family as soon as they are offered.

| Task type | Model | Examples |
|-----------|-------|----------|
| **Mechanical**: well specified, output easy to verify, no judgement | **Haiku** | Running lint/unit tests/build/e2e and reporting failures (`task` agent), file inventories and searches (`explore` agent), verbatim transcription of a **text-layer** PDF, bulk renames, applying a precisely described change, checking encoding/page markers |
| **Coding with judgement**: also image reading | **Sonnet** | Implementing an implementation step (services, components, tests) following the guidelines, debugging failing tests, code review, transcribing **scans, card sheets and solo boards** from images, extracting/identifying icons |
| **Hard reasoning** | **Opus** | Analyzing solo rules and cards for ambiguities and conflicts, app plans and architecture, complex bot decision logic with many edge cases, reviewing plans/designs (`rubber-duck`), a task that already failed with Sonnet |

Rules:

- **Images**: anything that reads rules or values from images (scans, card photos, board renders) needs at least **Sonnet**. Haiku is only for trivial image checks (e.g. "is the page empty").
- **Long context**: split the work into small, bounded tasks with exact inputs (see the `create-solo-helper-app` skill) instead of long contexts. Use `context_tier: "long_context"` only if the input cannot be split (e.g. cross-checking a complete rulebook), with the model required by the task type.
- **Start with the cheapest model that fits** the task type. If a result is not good enough (e.g. summarized instead of transcribed, missed rules, failing code), rerun a narrower task with the **next larger model** - do not retry with the same model.
- State the chosen model and the reason in one short line in the progress update when starting a subagent.
- A model named by the user in the current request always takes precedence.
