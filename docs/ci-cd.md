# CI/CD

## What runs today

### `ci.yml` — on every push to `main`/`develop`/`feature/**`/`hotfix/**` and every PR
- `ci/install` — `npm ci`
- `ci/lint-typecheck` — `eslint`
- `ci/test` — `jest` (the same suite `.husky/pre-commit` already runs locally; this is the server-side backstop for a skipped or missing hook)
- `ci/commitlint` — PR-only, lints commit messages in the PR range
- `ci/eas-build` — push to `develop` or `main` only, after `ci/lint-typecheck` and `ci/test` pass (details below)

### `ci/eas-build` — the Android build and GitHub Release
Replaced the separate `eas-build.yml` workflow on 2026-09-17. That workflow
was triggered by `workflow_run`, which GitHub only registers from the default
branch's copy of the workflow. `main` was still the bare initial commit, so it
never ran once. A job inside `ci.yml` gated with `needs:` runs from the pushed
branch's own copy and gives the same "only build a commit that passed
lint/test" guarantee.

- `develop` → `preview` profile, published as a **pre-release** tagged `v<expo.version>-dev.<run number>`. One per merge; never becomes "latest".
- `main` → `production` profile, published as a full release tagged `v<expo.version>`. **Fails if that tag already exists** — bump `expo.version` in `app.json` before every push to `main`, so an APK inspectors already installed is never silently replaced.
- Before building, refuses to run unless `EXPO_PUBLIC_SUPABASE_URL`, `EXPO_PUBLIC_SUPABASE_ANON_KEY` and `EXPO_PUBLIC_APP_ENV` all exist in the EAS environment named after the profile (`eas env:list --environment <profile>`). A build without them bakes in empty strings and force-closes on launch, which is how `v1.0.4-dev.56` shipped.
- Runs `eas build --wait`, downloads the artifact, and attaches it to the release as `inspectplus.apk`. The stable link `https://github.com/<repo>/releases/latest/download/inspectplus.apk` always points at the newest `main` release, and the in-app update check (`src/features/updates/checkForUpdate.ts`) reads the same releases.
- Android only for now — iOS has no Apple Developer account/credentials configured yet (see below).

### `supabase-db.yml` — on push to `develop`/`feature/**`/`hotfix/**` and every PR
- Starts a local Supabase stack, resets the DB, runs `supabase test db`

## EAS project

- Project: `@jonathanremonte/inspectplus` (id in `app.json` → `extra.eas.projectId`)
- Profiles (`eas.json`):
  - `development` — dev client, internal distribution
  - `preview` — internal distribution, used for `develop` builds
  - `production` — used for `main` builds, auto-incrementing build number
- **Native dependencies.** `@maplibre/maplibre-react-native` (map picker,
  since 2026-09-17) is autolinked at build time — nothing under `android/`
  is hand-edited for it. Any branch that adds it needs a fresh APK before
  Metro can load the app: an older APK fails at import with a
  missing-native-module error.
- **Barangay boundary bundle.** `src/data/mimaropaBoundaries.json` is
  generated, not hand-edited: `node scripts/build-barangay-boundaries.js` downloads the PSGC
  2023 medres files from `faeldon/philippines-json-maps` (MIT) and refuses
  to write unless every polygon maps to exactly one dropdown barangay in
  `src/data/mimaropaLocations.ts` and vice versa. Re-run it after changing
  that dataset or `scripts/barangayNameMatch.js`.

## One-time manual setup (not automated — do these once)

1. **`EXPO_TOKEN` repo secret.** Generate an Expo access token (expo.dev → account settings → Access Tokens), then:
   ```bash
   gh secret set EXPO_TOKEN
   ```
   Without this, `ci/eas-build` fails at its first `eas-cli` step with an auth error.

2. **EAS environment variables.** Set the three variables `ci/eas-build` checks for in both the `preview` and `production` EAS environments (`eas env:create --environment <profile> --name <NAME> ...`). Which backend `production` points at is covered in [`production-deployment.md`](production-deployment.md), Phase 5.

3. **Android production signing.** `android/app/build.gradle` still points the `release` build type at the debug keystore — fine for local `expo run:android`, not fine for a real Play Store release. Run once, interactively, from a machine logged into the right EAS/Expo account:
   ```bash
   eas credentials
   ```
   and generate/upload a real Android keystore under EAS-managed credentials. Do this before the first `production`-profile build is expected to matter (e.g. before an actual Play Store submission), since EAS-managed credentials are what the cloud build profiles use — not the gradle file.

## Backward compatibility for older installed app versions

Already implemented, not deferred — see `docs/sync-contract.md`'s
"Backward Compatibility Rules" section for the full rationale:

- **Additive-only schema/RPC discipline** — a documented rule, not enforced
  by tooling.
- **App-side min-version gate** — `app_config.min_supported_app_version`,
  read by `assertAppVersionSupported` (`src/services/sync/appVersionGate.ts`)
  on every `runManagedSync` call. Blocks sync with a clear "update required"
  alert when the installed app is below the floor; never blocks offline app
  usage.

Still deferred, with an explicit trigger to revisit each:
- **Contract tests pinned to shipped app versions** — once a real version
  has actually shipped through this EAS pipeline, add fixtures to
  `supabase test db` replaying that version's exact payload shapes.
- **RPC versioning** (`push_changes_v2`, etc.) — only if a genuinely
  non-additive change becomes unavoidable despite the additive-only rule.
- **EAS Update (OTA)** — only after the min-version gate has been proven
  against a real release, since OTA can otherwise widen version skew faster
  than store releases would.

## Explicitly not set up yet

- **Store submission** (`eas submit`) — needs an Apple Developer Program membership + App Store Connect API key, and a Google Play Console service account JSON. Neither exists yet. Once they do, add `submit` profiles to `eas.json` and a submit step to the workflow.
- **iOS builds** — bundle identifier (`com.inspectplus`) is set so the app is ready, but no Apple credentials exist, so `ci/eas-build` doesn't attempt an iOS build. Add a separate iOS step or job once Apple Developer access exists (its output isn't an APK, so the release step doesn't carry over as-is).
- **Staging Supabase project** — everything, including CI's `supabase db reset`, currently runs against a local ephemeral stack for tests, but real migrations still go straight to the one production Supabase project. A staging project + promotion workflow is a separate follow-up.
