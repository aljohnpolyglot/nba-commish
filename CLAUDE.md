# CLAUDE.md

## Communication
**Language: German (Deutsch).** All responses from Claude should be in German.

## STOP — How this user works (READ FIRST, OVERRIDES EVERYTHING BELOW)

**This project has plan files in `plans/` and `docs/superpowers/plans/`. When the user says "continue", "weiter", "resume", "mach weiter", or points to TODO.md / a plan file:**

1. **Read the plan file.**
2. **Pick the next open item.**
3. **Write the code. Commit.**
4. **Repeat.**

That is the whole workflow. No `AskUserQuestion`. No skill loading. No "subagent-driven-development". No 32-task tracker. No spec-review + quality-review subagents per file. No "let me brainstorm first". **No ceremony.**

If you feel the urge to invoke `superpowers:*` skills or dispatch reviewer subagents, **stop.** The user wrote the plan and wants direct implementation without unnecessary process overhead.

**Size the work to the request (2026-12-21, wins over every testing rule in this file).** A small UI fix means: read the component, fix it, run `npm run lint`, give a short reply. Do not add browser specs, save fixtures, screenshots, desktop/mobile matrices, simulation runs or doc entries for it. See "Testing — proportional" below for when more is warranted.

**Hard rules:**
- NEVER `git reset --hard` when there is uncommitted work. Use `git revert <commit>` or cherry-pick. The user works in a heavily-dirty worktree on purpose; reset destroys their progress.
- Test files are allowed when they protect meaningful calculations, simulations, state transitions, persistence or a regression that has happened before. Do not add them for small UI fixes or to inflate counts.
- NEVER bundle "parallel WIP" into a commit unless the user explicitly says so in *this* session — past approval doesn't carry over.
- Run the checks that fit the change yourself (see "Testing — proportional"); never ask the user to run normal verification. A small fix does not need the dev server, browser automation or simulations.
- **Performance maxxing** = make an existing workflow materially faster and more responsive while preserving the same gameplay result, deterministic ordering, state semantics, source fidelity, and visible output. It means optimization, caching, indexing, batching, lazy hydration, and cooperative rendering—not deleting work or changing results. Progress UI uses real milestones or heartbeats and never advances ahead of completed work.
- Temporary failing tests while investigating are fine. Leave generated saves, logs, screenshots, browser profiles and benchmark output untracked.
- Treat every user-named prototype/source folder as a read-only canonical reference, never as a second workspace to copy wholesale into this repo. Port only files demonstrably consumed by the main app and place them directly in established `src/`, `public/`, or canonical data paths. Never import nested `.gitignore`, `.env*`, API keys/tokens, AI Studio metadata/assets, prototype README, package manifests/locks, TypeScript/Vite/build config, `index.html`, duplicate app shells, duplicate runtime assets, or one-off helpers. Before handoff, audit the intake tree for nested app scaffolds, secret patterns, duplicate assets, and disposable scripts. Never print a discovered token again; redact it from documentation and leave secrets only in the existing local gitignored environment.
- BEFORE writing a new file, grep the codebase for the symbol/feature. If it already exists, extend it instead of duplicating.
- This game already has extensive shared helpers, utils, fetchers, and canonical data sources. Before adding any helper, mapping, lookup, or static dataset, search for and reuse the existing path. Never create parallel nationality/frequency, flag, team-name, logo, rating, date, roster-source, or league-settings logic when the game already provides it.
- **Existing UI first; do not overengineer.** Before creating a modal, panel, form, confirmation step, or task-specific workflow, find the equivalent live GM/game surface and route into it. Commissioner/offseason tasks are normally portals plus saved completion state, not replacement implementations. Keep the existing player-card actions, signing modal, draft view, league-history detail, governors-board meeting, settings screen, and other mature flows unchanged unless the user explicitly requests a redesign.
- When a task opens an existing destination, put task guidance and `Mark Done` on that destination page. Do not wrap the destination in a duplicate task modal, make the user click a second `Open ...` button, or invent a parallel "commissioner override/placement/review" mechanism.
- Never put implementation instructions in visible copy. Labels such as `chevrons only`, `workflow`, `resolver`, `oversight`, `portal`, `override path`, or similar developer notes belong in source/docs, not the game UI.
- Resolve player countries, country filters, and FIBA eligibility through the shared player-nationality parser. Never expose raw values such as `Albania / Turkey`, `Moldova / Ukraine`, or `Malaga, Spain` as one country option; dual nationality remains two filterable countries and birthplace strings contribute only their canonical country.
- Offseason UI copy must read like player-facing game text, not internal pipeline/dev-tool wording. Avoid labels like "Offseason Flow", "Phase", "task resolver", or other implementation language when the user will see it.
- Never expose hidden systems or internal mechanics in player-facing UI copy or normal user summaries. Avoid phrases like `exact internals`, `fuzz`, `fog`, `scout read`, `hidden formula`, `weight`, `band`, `roll`, `RNG`, `computed estimate`, or similar implementation disclosures unless the user explicitly asks for debugging/technical detail.
- Never describe visible UI in terms of data plumbing or merge mechanics. Player-facing copy must not say things like "loaded from gist", "blended with your save", "synced from archive", "written into history", "ingested", or similar provenance/process language. The UI should say what the screen means in basketball terms, not how the app assembled it.
- Multi-year/historical NBA starts are what-if branches, not a replay connection to real NBA history after the selected start date. After the branch, UI, AI-GM, Draft, Awards, HOF, Retired Jerseys, Records, contracts, and team achievements must not show or use later real-life outcomes, real draft positions, or hindsight provenance; only history completed before the start is visible.
- Trade history for AI, GM, and Commissioner trades uses saved structured movements (`transactionId`, canonical date, from/to team IDs, player IDs, draft-pick snapshots, and cash) as the source of truth. Free text is presentation and Social/News input only; Transaction filters, grouping, and Trade Details must not depend on its wording. Pick snapshots retain year, round, and original team so the eventual drafted player can be resolved.
- Signing and re-signing history mirrors the Player Movement envelope (type/date/description, team/player ID and slug, sort fields) and stores contract snapshot, length/type/option, contract years, salary stints, and `salaryReflected`. Player state and that structure are canonical. Factual Transactions state only the movement and contract terms; return/former-league/`previously with` storylines belong exclusively to Social/News and must never feed Transaction copy, parsers, or gameplay state. International tournament identities may become ordinary free agents. Only a verified future canonical draft class protects that person as a Draft Prospect until the class year; a legacy repair restores the draft year but never imports the later real-world pick or destination team.
- Historical NBA source priority: native/branch-safe data is the baseline for simulation, contracts, active rosters, and post-start outcomes. Richer full-file community roster data should still be used as cutoff-safe enrichment for pre-branch history surfaces when it is more detailed: prospect/player portraits, explicit retired jerseys, team seasons/playoff labels, franchise leader totals, source-only retired-player rows, and dated team identity. Do not replace branch results with later real-life facts, but do not drop richer pre-branch details just because the native row is sparse.
- Never show BBGM/internal ratings in visible UI. If a user-facing surface displays an OVR/rating number, it must be on the K2/2K scale; internal scales may only appear in explicit debug tooling or technical discussion the user asked for.
- Scouted player ratings must use the same canonical helpers from `src/utils/scoutingFuzz.ts` across every GM-facing surface. Free Agency market/Team Intel, Player Ratings, progression, Player Bio, and comparable OVR/POT views must not drift between scouted and exact K2 values or render raw ratings directly; player-facing copy must not name the internal variance.
- PBA/external OVR rule: real/imported PBA roster ratings are league-multiplier scaled like Euroleague, not repaired with `EXTERNAL_LEAGUE_OVR_CAP`. `ratings[].ovr` on external players may be raw/source-like; the canonical league-scaled OVR is `player.overallRating` from `computeLeagueOvr()` in `src/services/externalRosterService.shared.ts`, using `LEAGUE_MULTIPLIERS`. Never fix PBA display/import inflation by applying `EXTERNAL_LEAGUE_OVR_CAP.PBA` as a UI or real-roster cap; the known regression is many PBA players collapsing to 71 K2/2K. If PBA looks correct in Euro/external mode but wrong in PBA-isolated mode, inspect `fetchPBARoster`, `computeLeagueOvr`, `getDisplayOverall`/`getScoutedDisplayOverall`, and status/TID mapping before changing caps.
- Multi-league saves are a core use case. NBA, PBA, Euroleague, WNBA, and other leagues may coexist in the same save; fixes must preserve league buckets by `league`, `status`, TID ranges, `competitionId`/`uiMode`, and lifecycle state. Never repair one active league by overwriting, clearing, regenerating, or silently mutating another league's `players`, `teams`, `nonNBATeams`, awards, schedules, standings, playoffs, free agency, or rollover state.
- Gameplay/state fixes (not UI-only fixes) start with a quick mode blast-radius check: classify the touched path as league-scoped or shared and grep its callers across NBA, WNBA, PBA, Europe, college, fictional, historical/modern and GM/Commissioner/Career flows. Run extra modes only when the change touches shared state, lifecycle, simulation, saves or draft/offseason and the path actually branches by mode. Name the modes you checked; do not call unchecked modes bug-free.
- Fictional leagues have their own generated fictional logos and branding. Logo fixes for historical NBA, PBA, or modded real-world modes must be mode-scoped and must never globally replace fictional-team logos with NBA, BBGM, historical, or external-league assets.
- Mobile first. Every new or edited UI surface must work on narrow phone widths before desktop polish: no clipped modals, no fixed desktop grids on mobile, no hidden overflow without a usable vertical scroll path, and no horizontal-only table layouts unless a mobile card/list fallback also exists. This is a design rule, not a test mandate: check it by reading the code; small fixes need no screenshot run.
- NEVER hardcode gameplay/economy settings (salary cap, contract scales, league toggles, commissioner-configurable rules). Read them from `leagueStats`, setup payload/state, or commissioner settings flow.
- Fine controls always reuse the Signing/Euro negotiation pattern: start at a native recommended amount, adjust only through mobile-safe left/right chevrons, allow increases without an artificial gameplay cap, and never render a freely editable amount input. Persist a numeric amount and derive the recommendation from league-/era-appropriate save facts without exposing an internal formula in the UI.
- Youth-Academy-/Discovery-/Scouting-Karten rendern Positionen immer über `normalizePositionLabel()` aus `src/utils/positionUtils.ts`. Keine rohen Source-Kombinationen oder lokalen String-Replacements: `SF/PF` wird `F`, `PF/C` wird `FC`; reine Positionen wie `C` bleiben erhalten.
- Youth Academy ownership is not senior promotion. Unpromoted academy players must remain outside `isOnRoster`, Depth Chart, rotation, senior payroll/stats, and game eligibility even when academy ownership internally uses the club TID.
- Historical/what-if starts never import stats or awards from the active real-world season. An October 2015 start treats 2015/16 as branch state and may import only history completed through 2014/15; active Stats and Leaders read played branch box scores and all visible numeric outputs must remain finite.
- GM-mode Staff chat is role-scoped and shared across NBA, Euro, PBA, and fictional modes. Every saved member of the managed club's Staff must be selectable and receive only job-appropriate saved facts: medical Staff get current/branch injury reports, Academy Staff get assigned youth plus visible evaluations/focus/report provenance, coaches get senior-team context, and Regional Scouts get only their own mission availability/history/reports. Do not use generic courtesy replies for supported factual questions, leak hidden ratings or another Scout's work, or let generated text mutate gameplay state.
- Bug/feature lists and rolling master plans give every item an explicit honest status using the existing audit convention: `Fixed (worktree)`, `Partial`, `Open`, or `Verification pending`. `Fixed` never implies browser verification, commit, or shipment. Whenever status changes, synchronize the master plan/audit with `TODO.md`, `CHANGELOG.md`, and `README.md` when operating state changes. A small fix reported in chat needs no TODO/CHANGELOG/README entry unless the user asks or it is already listed there.
- Every new feature, revamp, audit, handoff, or plan Markdown file must include a concrete acceptance checklist from its first revision. Each item records `Fixed (worktree)`, `Partial`, `Open`, or `Verification pending`, the authoritative source/data path, and missing evidence. Narrative-only plans and one blanket `Fixed` status at the end are not acceptable; maintain the checklist during every implementation pass.

## Lossless TODO / Changelog Reconciliation (Mandatory)

Cleaning `TODO.md`, an audit, handoff, or rolling master plan is a **semantic documentation migration**, never a text-cleanup exercise. Both invariants must hold:

> Everything in `TODO.md` still requires a concrete action.

> Every genuinely unfinished requirement from the original source survives with its current status and unique acceptance criteria.

For every cleanup or reconciliation pass:

- Inspect `git status` and create timestamped backups of every Markdown file that may change before writing. Preserve unrelated user/developer changes.
- Read the complete original/pre-cleanup backlog, the current cleanup target, `NEW_FEATURES.md`, and the relevant full `CHANGELOG.md` chronology. If the original source is missing or inaccessible, do not declare the shortened file authoritative; report the missing source as a blocker.
- Treat `CHANGELOG.md` as chronological evidence, not a keyword status dictionary. Later sessions may close or narrow earlier `Open`/`Partial` statements. `Fixed (worktree)` does not prove browser, save/reload, shipment, or commit acceptance unless that evidence is explicitly present.
- Before editing, build a requirement ledger. Give every substantive requirement a stable manual identity, original section/session, current semantic status, evidence, destination (`TODO`, `NEW_FEATURES`, or `CHANGELOG/already archived`), and whether the current cleanup preserved, merged, reclassified, or lost it. The final count of unresolved requirements without a disposition must be **0**.
- Determine status from the complete sentence and surrounding context, never merely from `[x]`, `[ ]`, `Fixed`, `Open`, `Partial`, `pending`, `deferred`, `verification`, or similar tokens. Search may locate candidates; regexes, parsers, keyword classifiers, migration scripts, and mass replacements must never decide semantic status.
- Assign each requirement exactly one semantic disposition: `Active Open`, `Partial`, `Verification only`, `Completed`, `Deferred/Future`, `External/User dependency`, or `Mixed`. When evidence is genuinely ambiguous, keep the concrete item open and visibly mark the uncertainty; never silently delete it.
- Split mixed entries by meaning. Confirm or concisely add the completed implementation in the changelog, retain a missing source/decision as Open/Dependency, and retain only the exact outstanding acceptance as Verification.
- A missing dataset, asset, credential, license path, or user approval is `Open / blocked dependency`, never `Verification pending`. An implemented foundation does not satisfy the missing dependency.
- Use `Verification pending` only when implementation actually exists. Each checkbox must be one coherent, independently completable acceptance package. Never compress unrelated systems, modes, or product boundaries into vague mega-checkboxes.
- Consolidate duplicates only when they represent the same remaining work. Preserve every unique exact-save path, Desktop/390×844, IndexedDB, Offline/404, Fast/Realistic, GM/Commissioner, cutoff, year boundary, league-isolation, negative-fixture, and concrete-source criterion.
- Remove a historical session dump from `TODO.md` when no action remains. If one subrequirement remains, keep only today's actionable remainder and required acceptance; completed history belongs in `CHANGELOG.md`.
- `NEW_FEATURES.md` is not a dumping ground. Genuine `Deferred`, future, and documentation-only ideas stay there. Work explicitly confirmed as `Priority Open`, an active to-do, or a real `Partial` implementation boundary remains granularly visible in `TODO.md`, even when its detailed specification also lives in `NEW_FEATURES.md`.
- A broad full-game, cross-mode, or QA item never subsumes a concrete open implementation requirement. Implementation and acceptance remain separate requirement identities.
- Before handoff, reread the final TODO top to bottom, reread changed changelog/new-feature portions, and inspect the final diff against both backups and the original source. Relocate every original Open/Partial/Dependency/Missing-Evidence candidate and manually verify its context against the ledger.
- Report original→rejected-cleanup→final lines/sections; Open, Partial, Verification, Deferred, Completed, and Dependency counts; mixed splits; duplicate consolidations; restored and status-corrected requirements; and `unresolved without disposition = 0`. Do not claim builds or tests for a Markdown-only pass.
- Do not create a permanent cleanup engine for these documents. Remove rejected temporary cleaners/previews after preserving any useful evidence; semantic review remains model/human reasoning.

## Testing — proportional (rewritten 2026-12-21)

The mid-2026 policy that stood here (5× plan, "comprehensive testing" as priority 2, a headless full-game harness, required mode/era matrices, continuous multi-season runs and a ten-step completion standard) is retired. Current models fix contained bugs reliably, and that ceremony cost more than it caught. Match the checking to the risk of the change. Git history keeps the old text if a specific checklist is ever needed.

- **Small UI/display fixes** (layout, visibility, CSS, z-index, spacing, copy, icons, a display condition, showing an existing value): read the component, fix it, run `npm run lint` once, report in a few lines. No new Playwright/browser spec, no save fixtures, no screenshot sets, no desktop/mobile matrix, no simulation suites, no CHANGELOG/TODO/README entry unless the user asks. Name a possible edge case in the reply instead of building a test for it.
- **Contained logic fixes:** fix + lint, plus one focused existing or new `*.test.ts` only when the logic is non-trivial or has regressed before. If a bug has several plausible causes in offseason ordering, hydration, simulation, draft, calendar or multi-league state, reproduce it first (small test, exact save or `src/utils/debugCheats.ts`) rather than guessing.
- **Engine/state changes** (simulation, finances, standings, schedules, contracts, save/reload, offseason progression, shared multi-league state): focused tests plus one real run of the affected path (headless or real save). Multi-season or cross-mode runs only for broad engine changes or when the user asks.
- For state bugs use the existing audit scripts and `debugCheats` before building anything new. `NaN`, `Infinity`, duplicate IDs, orphaned roster entries, broken standings or stuck phases they report are real failures.
- Never weaken an assertion or production validation to make a test pass. Leave generated saves, logs, screenshots, browser profiles and benchmark output untracked.
- Normal repo-scoped work (edit, lint, build, test, dev server, local browser automation, temporary saves) needs no permission prompt. Destructive system-wide actions, external publishing and secrets still do.
- Report honestly and briefly: what ran, what passed, what was not checked.

## Workflow: AskUserQuestion only when truly needed

The `AskUserQuestion` rule in this section applies ONLY to genuinely novel architecture work where the plan file is silent. If the plan file or TODO answers the question, skip the prompt.

These bugs have shipped multiple times across sessions. Before writing code, scan this list and check whether your change is about to repeat one of them.

1. **Team name rendering — ALWAYS use the canonical helper.**

   `NBATeam.name` is **inconsistent**:
   - Real NBA teams: `name = "Houston Rockets"` (already contains region)
   - Expansion/legacy/some-imports: `name = "Blue Chips"` (nickname only)

   **Naive options both fail:**
   - `team.name` alone → "Blue Chips" with no city in expansion case
   - `${team.region} ${team.name}` → "Houston Houston Rockets" / "Miami Miami Heat" / "Golden State Golden State Warriors" in normal case

   **Always use** `getTeamFullName(team)` from `src/utils/teamNames.ts`. It checks `name.startsWith(region + ' ')` — returns name as-is when prefix already there, otherwise prefixes. Same module exposes `getTeamNickname(team)` for the inverse.

   ```ts
   import { getTeamFullName } from '../utils/teamNames';
   <h2>{getTeamFullName(team)}</h2>          // "Houston Rockets" or "Las Vegas Blue Chips"
   ```

   **Defense at write-side too:** when constructing a new team object (e.g. in `APPLY_EXPANSION_REALIGNMENT` reducer), set `name: \`${spec.region} ${spec.name}\`` so downstream code that uses `team.name` directly still gets a sane string.

   **Never** write `${team.region} ${team.name}` inline. Cite this rule in any PR review where you see the pattern.

   This also applies to **stored/result labels**, minigame/live-contest builders, history rows, option labels, and news snippets. Do not "just build a label" with `region + name`; if the source is an NBA/league team object, resolve through `getTeamFullName(team)` first. The recurring symptom is `Boston Boston Celtics` / `Los Angeles Los Angeles Lakers` in All-Star and contest summaries.

2. **`p.tid >= 0` is NOT the NBA-only filter.**
   External leagues use offsets: Euroleague +1000, PBA +2000, **WNBA +3000**, B-League +4000, Endesa +5000, G-League +6000, CBA +7000, NBL +8000. Correct filter is `p.tid >= 0 && p.tid < 100`. Add a `status`-not-in-(WNBA/Euroleague/…) check as defense-in-depth. Symptom: A'ja Wilson appears in NBA pools.

3. **`player.age` is unreliable — ALWAYS use `computeAge(player, simYear)` from `src/utils/helpers.ts`.**
   BBGM rosters set `born.year` consistently but not `age`. The helper handles `born.year` → `simYear - born.year`, falls back to `player.age`, then 25. Never inline the formula — use the helper so the fallback chain stays in one place. `simYear` comes from `state.leagueStats?.year`.

4. **Family-Lock: `relatives.length > 0` ≠ "has family on this roster".**
   `player.relatives` lists ALL known kin league-wide (BBGM-pid based, doesn't match our `internalId`). Use `hasFamilyOnRoster(player, roster)` from `utils/familyTies.ts` — it matches by name within the given roster. Symptom: Aaron Holiday locked on Houston because Justin Holiday is in the league elsewhere.

5. **BBGM logo URLs (don't guess, use the verified paths).**
   - **Primary:** `https://play.basketball-gm.com/img/logos-primary/{ABBREV}.svg` (200 direct)
   - **Secondary/alt:** `https://play.basketball-gm.com/img/logos-secondary/{ABBREV}.svg` (200 direct)
   - Convenience redirect: `/img/logos/{ABBREV}.png` → 302 → primary.svg
   - All abbrevs incl. SEA, LV, VAN, BUF, KC, SD, PIT, BAL, STL, MXC, HAR, ANA work.
   - When probing URLs always use `curl -I -L` (follow redirects). A bare HEAD on the redirect path returned 302 with no body and I incorrectly read that as "doesn't exist". When the user says "BBGM has it", they're right — keep probing patterns.

6. **`p.born.year` migration drift.** Old saves have `age` set but not `born.year`. Always `??`-chain: `born?.year ? leagueYear - born.year : (player.age ?? null)`.

7. **Don't assume Action-Tab is reachable in GM-Mode.**
   `Actions` is commissioner-only. Navigation via `OFFSEASON_ROW_TAB[row] = 'Actions'` lands the GM in nothing. Open the relevant Modal directly from the GM context (e.g. inside `OffseasonAufgabenSidebar`) instead.

8. **`OffseasonChecklistRow` exhaustive switches.**
   Every new Row in `OFFSEASON_ROW_ORDER` (e.g. `expansionDraft`) needs a `case` in `getStepConfirmSpec()` and any other exhaustive `switch (row)`. Missing case = `undefined` returned = silent click that does nothing.

9. **Don't cap searchable lists with `slice(0, 60)` for "perf".**
   205 logos × 1 lazy `<img>` = trivial. Cap killed UX (user couldn't find Hartford/Vancouver). Use `loading="lazy"` instead.

10. **Auto-Seed effects need a persistent seed-flag, not just an existence-check.**
    If you seed `state.expansionSchedule` and the user cancels, your existence-check (`!schedule`) re-fires and seeds again. Persist `auto<feature>Seeded: true` in `leagueStats` and check that flag.

11. **Offseason Aufgaben regressions — do not repeat these.**
    - Never compare raw `state.date` display strings to ISO dates. Always normalize with `normalizeDate()` or parse with `parseGameDate()` before comparisons. Symptom: `Jul 7, 2026 >= 2026-09-29` lexically evaluates wrong and skips Free Agency.
    - `faTagCounter > 0` means Free Agency is active. Do not mark `freeAgency` skipped before training camp; reducers and UI recovery must force it back to `in-progress`.
    - Timed footers (`Day 1/13`, transfer-window `Day 1/x`) should use a generic **Next Task** action, not "To Training Camp". It must stop at the next unresolved offseason task before camp.
    - Retired Players and Hall of Fame must stay visible in the NBA offseason checklist. The row click can simulate to its event date, but the row itself must not be hidden as a "grand reveal".
    - Retired/HOF views must derive the visible class year from the current calendar date in offseason, not blindly from `leagueStats.year - 1`.
    - My Free Agents should only reopen before FA opens. Never reopen it once phase is `moratorium`, `birdRights`, `openFA`, or `preCamp`.
    - Assistant GM must not bypass CBA. No-Bird/no-cap asking-price rows count as resolved blockers, are excluded from assistant offers, and should recompute only if cap clears before FA.
    - Expansion Draft row appears only when `expansionSchedule.year === leagueStats.year`; future expansions live in the pin, not as a skipped task row.

12. **CRITICAL: retired-jersey/player matching must never match blank IDs.**
    - Never compare `String(record.pid ?? '') === String(player.pid ?? '')` or equivalent. If both sides are missing, every old retired-jersey record matches every player on that team.
    - Same rule for `playerId`: only compare when both sides are non-empty.
    - Safe fallback is exact `record.text === player.name` only when the retired-jersey record explicitly has a player name.
    - Symptom: `JERSEYAUDIT` shows Chris Paul/Klay/Kevin Love as `skip_existing` with wrong historical team numbers and impossible `scheduledYear` values like 1967/1979/2000.
    - Raw alexnoob jersey fields live in `players[].stats[].jerseyNumber`; use those raw fields, not hardcoded fallback maps.

13. **Competition KPIs must respect qualification.**
    In competition detail views (for example EuroLeague), only render team-specific KPI/Outlook/Pressure widgets when the user team is actually part of that competition. If the team is not qualified, hide those widgets instead of showing placeholder percentages (like 46% qualification) that imply participation.

## Project

## Project
NBA Commissioner / GM simulator. React + TypeScript + Vite. Save persistence via `idb-keyval` in IndexedDB.

## Multi-season economy pipeline

The signing/cap system runs in this **execution order** inside `src/services/AIFreeAgentHandler.ts → runAIFreeAgencyRound`:

1. **Pass 1** — best-fit signings (cap space + MLE for top FAs)
2. **Pass 2** — two-way contracts (≤60 BBGM OVR fringe FAs) — **runs before fill** so the salary-ASC sort in Pass 4 doesn't vacuum the pool
3. **Pass 3** — non-guaranteed training camp (preseason only, Jul 1 – Oct 21)
4. **Pass 4** — minimum-roster enforcement (fill to 15-man, last-resort min-deal)
5. **Pass 5** — minimum-payroll floor enforcement (only helps teams with open roster slots)

**Critical:** if you reorder these passes, the two-way pool starves. Pass 4 sorts by salary ASC, which prefers the lowest-OVR FAs — exactly the players Pass 2 needs.

## Economy audit scripts

## Debug cheat entrypoint

`src/utils/debugCheats.ts` is the first place to inspect for in-app repro/diagnostics. When a TODO bug mentions PlayButton, phase drift, offseason, Euro mode, or stuck simulation state, check existing cheats (`STUCK`, `PHASEDUMP`, `EUROAUDIT`, `WARP`, `WARPSLOW`) and extend them with targeted output before guessing from UI symptoms.

Use `debugCheats` to narrow the failing phase/state first, then read the implicated paths and every dependency needed for reliable cross-system analysis. Do not artificially limit context when correctness or regression prevention requires a broader audit.

For PBA season/conference bugs, do not build save-repair or migration cheats unless the user explicitly asks for one. Resimulate fresh saves automatically; prioritize diagnostics (`PBASEASON`), reproducible tests, and forward fixes in the calendar, draft, import, award, All-Star, and conference lifecycle paths.

For every gameplay pass and bug-fix session, a bug is sufficiently fixed without a legacy-save healer when the forward fix prevents new games, or games continued through the corrected path, from producing the bad state and the real affected path has focused plus headless/Playwright verification. Supplied old saves may remain read-only diagnostic or reproduction evidence; do not add a load healer, migration, or reload-compatibility path solely to make them self-repair. Save/reload of state produced after the fix may still be tested, but it is not a reason to rewrite legacy state and is not a blanket acceptance requirement. Build a healer or migration only when persistence/reload is itself the reported bug or the user explicitly requests one.

Browser-console scripts validate fixes against a real save (`scripts/`):

- **`audit-economy.js`** — quick health check: rosters, two-ways, payroll floor, mega-contracts, lingering supermax flags. Paste in DevTools, auto-runs on newest save.
- **`audit-economy-deep.js`** — investigation script: FA pool by OVR bucket, per-team avg salary, under-rostered team transaction logs, floor-clearing forecast.
- **`audit-historical-nba.js`** — gzip-aware historical NBA read-only audit: rule flags, POT bounds, Play-In state, All-Star/Rising Stars event state, waivers, offseason order, awards, and standings.

Both auto-load the newest save from IndexedDB via `keyval-store`. To target a specific save: `await auditEconomy('nba_commish_save_<id>')`.

## Economy closeout

- **Minimum-payroll shortfall fixed in worktree.** Full standard rosters below the configured floor receive an exact one-time player distribution in the completed team-season record during rollover. It does not change contracts or external-league buckets.
- **Contract-season drift fixed in worktree.** Contract offers and limits use `leagueStats.year` first and only fall back to the latest player-stat season when no valid league year exists.

## Unit gotchas

- `contract.amount` — BBGM **thousands** (e.g. 12000 = $12M). Multiply ×1000 for USD.
- `minContractStaticAmount` — **millions** (e.g. 1.273). Multiply ×1,000,000 for USD.
- `overallRating` — **BBGM scale** (40–85). Use `convertTo2KRating` to compare against K2 (60–99).
- `yearsOfService` — `player.stats.filter(s => !s.playoffs && (s.gp ?? 0) > 0).length`. Not `age - 22`.

## Debugging save-state bugs

For data-corruption, contract, FA-pool, roster, Bird-Rights, mood, or trade bugs, inspect local or provided saves autonomously through `SaveManager`, the audit utilities, or the headless harness whenever possible. Preserve the exact save and diagnostic context before mutation. If the required user save is not locally accessible and its raw state is necessary to reproduce the issue, ask for the full DevTools output below instead of inferring state from screenshots.

**Critical ordering rule:** Always provide the full IndexedDB + gzip load snippet first. Never begin with a snippet that assumes `window.__lastSaveState` already exists. `window.__lastSaveState` is only valid after the user has successfully run the full load snippet in the current browser tab.

### Save format (critical — saves are GZIPPED)

- IndexedDB database: `keyval-store`, object store: `keyval`
- Save IDs follow pattern `nba_commish_<timestamp>_<id>` (e.g. `nba_commish_1778078108571_mvnxqj`)
- Metadata index key: `nba_commish_metadata` → array of `{ id, name, dateSaved, gameDate, commissionerName, day }`
- **Save value is `{ __gz: true, data: ArrayBuffer }` — gzipped JSON.** Reading it raw shows `{__gz, data}` with no `players` field. You must `DecompressionStream('gzip')` it first.
- `state` is **NOT** a global. `window.__lastSaveState` is also **NOT** guaranteed. Reading from IDB + decompressing is the first console path for every new save-debugging exchange.

See `src/services/SaveManager.ts` for the canonical compress/decompress helpers, and `scripts/audit-economy.js` for the audit-script pattern (older audit scripts predate the gzip wrapper — check before reusing).

### Standard snippet — load newest save and inspect a player

```js
// F12 → Console → paste, edit the LASTNAME:
(async () => {
  const db = await new Promise((res, rej) => {
    const r = indexedDB.open('keyval-store');
    r.onsuccess = () => res(r.result); r.onerror = () => rej(r.error);
  });
  const get = k => new Promise((res, rej) => {
    const r = db.transaction('keyval','readonly').objectStore('keyval').get(k);
    r.onsuccess = () => res(r.result); r.onerror = () => rej(r.error);
  });
  const meta = await get('nba_commish_metadata');
  const newest = [...meta].sort((a,b) => b.dateSaved - a.dateSaved)[0];
  const raw = await get(newest.id);
  // ── Gunzip ─────────────────────────────────────
  const ds = new DecompressionStream('gzip');
  const w = ds.writable.getWriter();
  w.write(raw.data); w.close();
  const state = JSON.parse(await new Response(ds.readable).text());
  // ── Inspect ────────────────────────────────────
  const p = state.players.find(p => p.name.includes('LASTNAME'));
  console.log({
    tid: p.tid, status: p.status,
    contract: p.contract, contractYears: p.contractYears,
    yearsWithTeam: p.yearsWithTeam, hasBirdRights: p.hasBirdRights,
    draftYear: p.draft?.year,
  });
  window.__lastSaveState = state; // keep around for follow-ups
})();
```

Only after this snippet has printed successfully in the same tab, `window.__lastSaveState` is hot. Follow-ups may then use `__lastSaveState.players.find(...)`; if the user reports `Cannot read properties of undefined (reading 'players')`, immediately give the full load snippet again.

**Console usage note:** paste the JavaScript block only. Do not paste surrounding prose like "Then run:" or quoted assistant text, or DevTools will throw a syntax error before the snippet executes.

### Adjust the destructure to the bug

- **Stats / Bird Rights / yearsOfService**: dump `p.stats` (full array — check for missing seasons or `playoffs:true` rows without matching regular row)
- **Trades**: `p.transactions`, plus `state.history.filter(h => h.text?.includes('PLAYER NAME'))`
- **Moods**: `p.moodTraits`, `p.morale`, `p.roleStability`
- **Cap / payroll**: dump the team's full roster (`state.players.filter(p => p.tid === TEAM_ID)` then map salaries)
- **FA pool**: `state.players.filter(p => p.tid === -1 && p.status === 'Free Agent')` — count + top-OVR sample
- **Schedule (mid-season trade verification)**: `state.schedule.filter(g => g.played && g.season === Y && (g.homeTeamId === T || g.awayTeamId === T))`

**Inspect the actual save state, don't infer it from UI screenshots.** UI components have their own filters that can hide or transform fields; only the raw state is authoritative.

## TODO.md is the working backlog

Always read `TODO.md` first. The MULTI-SEASON ECONOMY section tracks what's been fixed, what's open, and any newly-discovered bugs from audit runs.

## Don't

- Don't add error handling/fallbacks for impossible scenarios (see global instructions).
- Don't write multi-paragraph docstrings — one short line max.
- Enforce the hand-written file-size rule: keep files under 500 lines where practical, keep new files below that cap by default, and split growing legacy files instead of expanding them further unless there is a clear reason not to.
- Don't auto-run trim/cut logic without checking for the **family-ties protection** (`hasFamilyOnRoster`) — siblings/relatives are untouchable in nepotism passes.
