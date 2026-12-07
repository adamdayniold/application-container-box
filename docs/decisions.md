# Decisions

Short notes on why the pipeline and the image work the way they do, and what each choice costs.

## Build once, promote by retag

**Decision:** An image is built once, on `stage`, and tagged `:sha-<commit>`. A release to `main` retags that same image as `:production` with `docker buildx imagetools create`. It does not rebuild.

**Why:** Production runs the exact artifact that was tested on `stage`. A rebuild could produce a different image from the same code. A retag is a registry-side copy: `:production` is an index that wraps the same amd64 manifest as `:sha-17539091...` (`sha256:270edd21...`), so the image is identical. The `main` promotion took 36 seconds, against about 3 minutes for a build.

**Trade-off:** The retag copies whatever `:sha-<commit>` holds, so production only has the platforms that were built on `stage`.

## Fast-forward only, never the GitHub merge button

**Decision:** `stage` is promoted to `main` from the command line with `git fetch` and `git merge --ff-only origin/stage`.

**Why:** A fast-forward keeps the same commit hash on both branches, so the image built for `stage` can be found by its `:sha-<commit>` tag. GitHub's merge, squash and rebase buttons all create a new commit, so no image would exist for it and the pipeline would rebuild.

**Trade-off:** GitHub has no fast-forward-only button, and a required pull request on `main` would block the fast-forward push. The `protect-main` ruleset therefore requires the `test` status check and linear history instead, with no force pushes, deletions or bypass. It has been enforced since the repository became public (2026-11-18). Nothing forces a review.

## The pipeline detects the path from the registry

**Decision:** On a push to `main`, the `detect` job checks whether `:sha-<commit>` exists in Docker Hub. If it does, `promote` retags it. If not, `hotfix` runs the checks, builds and pushes.

**Why:** No flag, branch name or tag convention to remember. The registry already holds the answer.

**Trade-off:** Pushing the same commit to `stage` and `main` at the same time is a race, because `detect` may run before `build-stage` finishes. It happened on 2026-11-08, and `main` took the hotfix path. Push to `stage` first and wait for the build.

**Checked on 2026-11-18, through a pull request:** a one-line Dockerfile comment on a `hotfix/*` branch, a PR to `main` (the `test` job ran on the PR), and a squash merge (a merge commit is refused by the linear-history rule). The new commit had no image, so `detect` chose `hotfix`, which ran lint, typecheck, Jest and `npm audit`, then built and pushed `:sha-<commit>` and `:production` from one build: both resolve to the same bare manifest (`fe8a888f...`). **The back-merge must be a rebase, not a merge (corrected 2026-11-19):** the hotfix is squash-merged, so `main` has a commit that `development` and `stage` lack. On 2026-11-18 it was brought back with `git merge origin/main` into `development`, which created the merge commit `bb0f2db`. Pushing the hotfix commit straight to `stage` would have made `build-stage` rebuild it and overwrite `:sha-<commit>`, which the merge avoided, but the merge commit then sat in `stage`'s history. On 2026-11-19 the next release (`git merge --ff-only origin/stage`, `git push origin main`) was rejected by the `protect-main` rule "This branch must not contain merge commits" (GH013, violation `bb0f2db`), because linear history forbids a push that brings in a merge commit. Fix: `git rebase origin/main` on `development` (the merge commit disappears and the other commits are replayed on top of the hotfix commit; the tree was identical, only the SHAs changed), then `git push --force-with-lease` to `development` and to `stage`. `stage` built the new SHA (`db3764f`), and `main` fast-forwarded without a rebuild; `:production` wraps the manifest `53a4c143...`, which is `:sha-db3764f...`. Rebasing is the only back-merge that keeps history linear. The costs are a force-push on two shared branches, new SHAs for any unreleased `development` commits (so `stage` rebuilds them), and one rule: do not back-merge while something on `stage` is being verified. If `development` has nothing of its own, the rebase only moves it to the hotfix commit, and the `build-stage` change below then finds the image and does not rebuild. The `hotfix` job got the Trivy scan on 2026-11-19 (commit `e956250`, now `db3764f` after the rebase). **Full run with the corrected procedure, 2026-11-20:** branch `hotfix/dockerfile-comment` from `origin/main` (`db3764f`), a one-line Dockerfile comment, PR #26, squash merge to `1fa8ac3`. The `main` run (44729734962) took the `hotfix` path: `detect` found no `:sha-1fa8ac3...`, `promote` was skipped, and `hotfix` ran the Trivy scan before the push. `:sha-1fa8ac3...` and `:production` are the same bare manifest (`ee20c4d2...36b5`). Back-merge: `git rebase origin/main` on `development` (one commit of its own, the docs commit, replayed as `f3d4137`; no merge commits), then `git push --force-with-lease` to `development` and `stage`; both runs were green (44730827442, 44731277286). Because `development` had a commit of its own, `stage` built `f3d4137` normally. The skip path of `build-stage` (image already exists) was therefore not exercised here; it applies only when `development` has nothing of its own, and was tested separately on 2026-11-19.

**`build-stage` skips when the image already exists (added 2026-11-19):** on a push, `build-stage` runs the same registry check as `detect` (`docker buildx imagetools inspect <image>:sha-<commit>`). If the image exists, the scan build, the Trivy scan and the push are skipped, and one step runs `docker buildx imagetools create -t <image>:stage <image>:sha-<commit>`, so `:stage` follows the commit without a rebuild and `:sha-<commit>` keeps its digest. A manual run (`workflow_dispatch`) is never skipped, because rebuilding the same commit is the point of the arm64 option. Checked on `stage` with commit `865ce26`: the first run built, scanned and pushed (`:sha-865ce26...` is the manifest `229a0e5e...`); re-running the same run skipped the three build steps, ran the retag, left `:sha-865ce26...` at `229a0e5e...`, and `:stage` became an index whose single `linux/amd64` manifest is `229a0e5e...`. **Side effect:** `:stage` is an index after a retag, but a bare manifest after a build; nothing reads it, since the Helm chart pins `sha-<commit>`.

## amd64 by default, arm64 on demand

**Decision:** CI builds `linux/amd64`. `linux/arm64` is built only when ticked on a manual run of the workflow. The hotfix path is always amd64.

**Why:** The arm64 half ran under QEMU emulation and took 15 to 18 minutes. An amd64-only `stage` build takes about 3 minutes, and nothing the project runs on needs arm64.

**Trade-off:** An arm64 run rebuilds the same commit and replaces `:sha-<commit>` and `:stage` with a multi-arch index, so run it before promoting to `main`.

## Immutable SHA tags in the Helm chart

**Decision:** The Helm chart pins `sha-<commit>`, not `:stage`.

**Why:** With `:stage` and `pullPolicy: IfNotPresent`, the node kept an old cached image. An immutable tag pins every deploy to one known image, and a rollback is a revert of one commit.

**Trade-off:** The tag is bumped by hand after each `stage` build. Flux image automation could do it, but it needs a sortable tag from CI because commit hashes have no order.

## One image for every environment

**Decision:** The production image uses Next.js `standalone` output, runs as a non-root user, and reads its configuration (`MONGODB_URI`, `MONGODB_USERNAME`, `MONGODB_PASSWORD`, `MONGODB_DB`) from runtime environment variables.

**Why:** The same image runs on `stage` and in production, so nothing environment-specific is baked in. `NEXT_PUBLIC_*` variables are avoided because Next.js fixes them at build time. Standalone output keeps the image small, about 75 MB.

**Trade-off:** Any configuration that must reach the browser needs a different mechanism than `NEXT_PUBLIC_*`.

## Provenance and SBOM attestations are off

**Decision:** The build sets `provenance: false` and `sbom: false`.

**Why:** Attestations add extra manifest entries to the image index, which would complicate the retag. Without them, `:production` wraps exactly the image that `:sha-<commit>` points at.

**Trade-off:** The images carry no build provenance or SBOM attestations for now. Worth revisiting once the promotion path is settled.

## Metrics use the route pattern as a label

**Decision:** `http_requests_total` and `http_request_duration_seconds` are labelled with the fixed route pattern (for example `/api/contacts/[id]`), never the real URL. The health routes and `/api/metrics` itself are not counted.

**Why:** A label per contact id would create a new time series for every contact, and Prometheus memory would grow without limit. The kubelet calls the health routes every 10 seconds, and counting scrapes of `/api/metrics` would make the metrics measure themselves, so both would only add noise.

**Trade-off:** Two requests to different ids cannot be told apart in the metrics. That detail belongs in logs, not metrics.

## The contacts page derives its loading and error states

**Decision:** The page remembers which request its last list result belongs to (`loadResult = { key, error? }`, where the key is built from the reload counter, the page, the debounced search and the status filter) and derives everything else from it. Before the first result there is nothing to show, so the table says "Loading contacts…". A later request is one whose key differs from the last result's: the old rows stay, dimmed and marked `aria-busy`. A failed request shows an error row with a "Try again" button, not the "No contacts match" message, and the error only counts while it belongs to the current request, so it clears by itself on the next search, page change or retry. The stat cards show a dash until the summary has loaded, or when it fails, never a made-up 0. The red banner at the top is only for save and delete errors.

**Why:** Before this, a failed list looked exactly like an empty search result, and the cards showed 0 whenever the summary was missing. A `loading` flag set at the start of an effect would mean setting state synchronously inside an effect (which React's lint rules warn about) and a second piece of state to reset the error. Comparing keys is derived state: there is nothing to reset, and a result from an old request can never be mistaken for the current one.

**Trade-off:** The key is a string built by hand, so a new input to the list query has to be added to the key and to the effect's dependencies, or the busy state stops matching. If a reload fails after an earlier success, the cards keep their last numbers (only the first load shows dashes). Late answers from superseded requests are ignored, not aborted: the browser still finishes them. There is no automatic retry, only the button.

## Structured request logs, without bodies

**Decision:** The app writes one JSON line per request (`time`, `level`, `msg`, `method`, `route`, `status`, `duration_ms`, and `error` when a handler throws) from the same wrapper that records the metrics. The level follows the status: 5xx is `error`, 4xx is `warn`, anything else is `info`. Request bodies, the health routes and `/api/metrics` are not logged. `LOG_LEVEL=silent` turns the logger off.

**Why:** Alloy ships stdout to Loki, and `| json` turns each field into something to filter on. Bodies hold names and emails, and the kubelet probes would drown the useful lines (the same reasoning as for the metrics). `route` is the pattern, not the real URL.

**Trade-off:** A hand-written logger of about 10 lines instead of a library such as pino: nothing to bundle or explain, but no log levels beyond `silent`, no redaction helpers and no request ids. Worth revisiting if the app grows.

## Emails are unique, enforced by an index and checked in code

**Decision:** Creating or updating a contact fails with `409` when another contact already has the same email, ignoring case (`Ada@x.com` equals `ada@x.com`). Two things enforce it. The data layer first looks for an existing email with a case-insensitive collation (the fast path, and the way a clear error is produced). Behind it, a unique index on `email` with the same collation makes MongoDB itself refuse a second copy; a duplicate-key error (code `11000`) from the insert or the update is turned into the same `409`. On update the contact being edited is excluded from the lookup, so saving it with its own email still works. Emails are stored trimmed, and the validator also requires an email shape and caps field lengths (100 characters, 254 for the email).

**Where the index is created:** The app has no startup step, so `getDb()` creates it right after the first successful connect, inside the cached connection promise. That runs once per process, and `createIndex` does nothing if the index already exists. A failed connect still clears the cache and is retried.

**Why:** A contacts list with silent duplicates is the first thing a user would hit. The lookup alone is not atomic: two simultaneous requests with the same new email can both pass it. Only the database can close that gap. The error is recognised by its `code`, not with `instanceof`, because the contacts tests mock the whole `mongodb` module.

**Trade-off:** If the database already holds duplicate emails, MongoDB cannot build the index. The app then logs a warning (`could not create the unique email index`) and keeps running with the lookup alone, so the race protection is missing until the duplicates are removed and the app restarts; the index is not retried while the process lives. Failing to start was the alternative; it was rejected because a data problem should not take the whole app down. Duplicates that were already there are never deleted automatically.

**Checked against a real MongoDB** (`docker compose` and `curl`): the index appears as `email_1` with `unique: true` and the collation; a duplicate in a different case gives `409` on `POST` and `PUT`; ten parallel `POST`s with one new email give one `201`, nine `409`s and one stored document; with duplicates in the database the app logs the warning and still answers `200`; after removing them and restarting, the index is built.

## The contact list is paged, searched and filtered on the server

**Decision:** `GET /api/contacts` takes `page`, `limit`, `q` and `status` and returns `{ items, total, page, limit }`. The page is capped at 100 contacts, defaults to 20, and the UI asks for 10. Bad parameters fall back to the defaults instead of failing the request. The search is a case-insensitive regex over name, email, company and role, with the user's text escaped first, so a search for `(` is just a search. The stat cards come from a separate `GET /api/contacts/summary` (three count queries), because they describe the whole workspace and must not change when someone searches or filters. The page waits 300 ms after the last keystroke before searching, goes back to page 1 whenever the search or filter changes, jumps to page 1 after a create, and steps back one page when a delete empties the last page.

**Why:** The list used to return every contact, and the browser did the searching, filtering and counting, so the response grew with the data and the stat cards would have shown only the loaded page the moment it was paged. Moving the query to the server keeps the response size fixed. Splitting the totals into their own endpoint keeps the cards honest.

**Trade-off:** The regex search cannot use an index, so it scans the collection; that is fine for a demo-sized list and would need a text index or a search service beyond that. The summary costs three queries on every page load and after each change. The page and the count run as two queries, so a contact added in between can make the total off by one for a moment. `GET /api/contacts` changed from a plain array to an object, which is safe here only because the UI and the API ship in the same image.

## The image is scanned before it is pushed, and npm is removed from the runtime

**Decision:** `build-stage` builds the `linux/amd64` image into the runner's Docker daemon, scans it with Trivy (`CRITICAL` and `HIGH`, fixable findings only) and fails the job on any result. Only then does the existing step build again and push `:sha-<commit>` and `:stage`; the second build reuses the layer cache. The Trivy action is pinned to a commit SHA (with the version in a comment). In the `prod` stage of the `Dockerfile`, npm, npx, Yarn and corepack are deleted.

**Why:** With build once, promote by retag, the registry copy is the production artifact, so the scan has to happen before anything is pushed. Scanning after the push would let a bad image be promoted before anyone read the result. The first local scan found six HIGH findings, all in packages bundled with npm in the official Node image (`brace-expansion` and `undici`), none in the app or the Alpine layer. The app never runs npm, so removing it fixes today's findings and the next ones, which a `.trivyignore` or waiting for a newer Node image would not.

**Trade-off:** Fixable-only (`ignore-unfixed`) means a vulnerability with no published fix does not block a build, so the gate is a floor, not a guarantee. A new CVE in the base image can fail a `stage` build that changed nothing; the response is a bump of the pinned Node image. Deleting files in a later layer does not shrink the image, because they stay in the base layers (Trivy reads the merged filesystem, so the findings do go away). There is no npm inside the production container for debugging. The scan runs on `stage` builds and, since 2026-11-19, on the `hotfix` path (before anything is pushed); `promote` copies an image that was scanned when it was built. The multi-arch (arm64) image is not scanned separately, only the amd64 one.

**Checked:** a local `docker build` and `docker run` of the `prod` stage: `command -v npm` finds nothing, Trivy exits `0`, and `/api/health` answers `200`. The `stage` run built, scanned and pushed in about 4 minutes, and the cluster runs the same image by its digest.

## Graceful shutdown is handled by Next.js, and was measured

**Decision:** The app has no `SIGTERM` handler of its own. The production image runs `node server.js` directly, so Node is PID 1 and receives the signal, and the Next.js server registers its own `SIGINT` and `SIGTERM` handlers: it lets in-flight requests finish and exits with code 143. `NEXT_MANUAL_SIG_HANDLE` is not set.

**Why:** Setting `NEXT_MANUAL_SIG_HANDLE` turns Next's own cleanup off, so a handler of our own would have to reimplement the draining. That is more code and more risk for no gain, because the built-in behaviour already does what Kubernetes needs when it stops a pod.

**Trade-off:** The MongoDB client is not closed explicitly. When the process exits the operating system drops its sockets, so MongoDB sees a dropped connection instead of a clean disconnect. For this app that has no visible effect. If it ever matters, the place for a `client.close()` is an `instrumentation.ts` hook (not tried).

**Checked on 2026-11-20:** `docker run` of the `:production` image with a dummy `MONGODB_URI`, then `docker stop`: it took 0.15 seconds and the container exited with code 143 (128 + `SIGTERM`), so Docker's 10-second kill fallback was not needed. The container had served no requests, so this shows that the signal is handled and the exit is prompt; that an in-flight request finishes first comes from Next's documented behaviour and was not tested.

## The pod runs non-root, read-only and with the default seccomp profile

**Decision:** The webapp container in the Helm chart (`mywebapp-k8s-helm`, `charts/mywebapp/templates/deployment.yaml`) sets `runAsNonRoot: true`, `runAsUser: 1001`, `runAsGroup: 1001`, `readOnlyRootFilesystem: true`, `allowPrivilegeEscalation: false` and `capabilities.drop: ["ALL"]`. The pod sets `seccompProfile: RuntimeDefault`. No writable volume is mounted.

**Why:** The image already runs as a non-root user, but Kubernetes did not enforce it. These settings limit what an attacker could do after getting code execution inside the app: they cannot write to the image filesystem, gain privileges, use Linux capabilities, or call the syscalls the runtime's default profile blocks. The app needs none of that: the Next.js `standalone` server only reads its files, and it keeps no cache or temp files at runtime.

**Trade-off:** `runAsUser: 1001` is hard-coded in the chart and must stay equal to the `nextjs` uid in this repo's `Dockerfile`. Changing one without the other makes the pod fail to start (or run as the wrong user). If the app ever needs to write (an image cache, uploads), the fix is an `emptyDir` mounted at that one path, not turning the read-only filesystem off.

**Checked on 2026-11-21:** first locally, with `docker run --read-only --cap-drop ALL --security-opt no-new-privileges --user 1001:1001` on the `:production` image and a dummy `MONGODB_URI`: `/api/health`, `/` and `/api/metrics` answered `200`, `/api/contacts` answered `500` (no database, as expected), and the logs had no `EROFS` or `EACCES`. Then in the cluster, after the Helm change was merged and Flux synced: the pod was `1/1 Running` with 0 restarts, `id` showed `uid=1001(nextjs) gid=1001(nodejs)`, `touch /x` failed with "Read-only file system", the pod spec showed `seccompProfile: RuntimeDefault`, and `curl -k https://webapp.local/api/contacts` returned the 20 stored contacts. The settings live in the Helm repo, so this repo only documents them.

## Credentials are passed as driver options, not inside the URI

**Decision:** If `MONGODB_USERNAME` and `MONGODB_PASSWORD` are both set, `app/lib/mongodb.ts` passes them to `new MongoClient(uri, { auth: { username, password } })`. `MONGODB_URI` then only needs the host. If either variable is missing, the app behaves as before and uses whatever credentials the URI contains.

**Why:** The Helm chart and `docker-compose.yaml` build the URI as `mongodb://user:password@host`. Kubernetes and compose substitute the values as plain text, so a password containing `@ : / %` produces an invalid URI and every request fails. Encoding it in the app (`encodeURIComponent`) would not help, because the app only ever sees the finished URI. The `auth` option takes the strings as they are, with no encoding step at all. A second benefit: the driver's `ERR_INVALID_URL` message quotes a piece of the URI, so a bad password used to leak a fragment of itself into the app log.

**Trade-off:** Two ways to configure the same thing. The old URI form is kept so the app can ship before the chart and compose file change, and nothing breaks in between. Credentials in both places is allowed but pointless: the options win. `docker-compose.yaml` and the Helm chart (`charts/mywebapp/templates/deployment.yaml`: `MONGODB_USERNAME` and `MONGODB_PASSWORD` from the sealed secret, `MONGODB_URI` with the host only) were both switched on 2026-11-21, so no setup in these repos builds the credentials into the URI any more. The chart has to be released after the image: an old image ignores the new variables and would try to connect without credentials.

**Checked on 2026-11-21:** against a real MongoDB 8.0 with `docker compose` and the password `p@ss:w/rd%`. With the credentials in the URI, `GET /api/contacts` answered `500` and the log showed `ERR_INVALID_URL` (`input: 'iLoveJS://ss:w'`; the driver swaps in a placeholder scheme while parsing). With `MONGODB_URI=mongodb://mongodb:27017` plus the two variables it answered `200`. With the wrong password in the URI and the right one in the variables it also answered `200`, so the options take precedence. A unit test covers that the app passes the options. The same day, with `docker-compose.yaml` switched to the new form (no credentials in the URI, two separate variables) and no override file, `docker compose up` with the password `p@ss:w/rd%` in `.env` answered `200` on `GET /api/contacts`. In the cluster, the chart bump to `sha-8e5329f...` rolled out (one pod `1/1 Running`, 0 restarts, Image ID `sha256:706678af...2ec1`, equal to the `stage` build), `printenv` showed `MONGODB_URI=mongodb://mongo-service:27017` and the username as its own variable, and `https://webapp.local/api/contacts` returned the 20 stored contacts. That proves the new path works in the cluster; the cluster's real password has no special characters, so the special-character case was proven in compose only. Then `main` was fast-forwarded, and `:production` wraps the same manifest `706678af...2ec1`.

## Install scripts are denied for two dev-only packages

**Decision:** `package.json` has an `allowScripts` block that sets `@parcel/watcher` and `unrs-resolver` to `false`, so npm does not run their install scripts.

**Why:** npm warned that these two packages have install scripts nobody had reviewed. Both are dev-only (Jest and ESLint tooling: `jest-haste-map`, `jest-resolve` and `eslint-config-next`'s import resolver) and neither is in the image. Their scripts are fallbacks: `@parcel/watcher` compiles from source only when no prebuilt binary exists, and `unrs-resolver` only checks that its platform binding is present. On `linux-x64`, which is WSL and the GitHub runners, the prebuilt binaries (`@parcel/watcher-linux-x64-glibc`, `@unrs/resolver-binding-linux-x64-gnu`) are installed, so the scripts add nothing. An install script runs arbitrary code on the developer's machine and in CI, so running fewer of them is the safer default.

**Trade-off:** on a platform without a prebuilt binary, `npm ci` could fail or a tool could lack its fallback. The fix then is to set that one package to `true`. The entries have no version, so a Dependabot bump does not bring the warning back.

**Checked on 2026-11-22:** with both denied, `npm install-scripts ls` reports no unreviewed scripts, `npm ci` ends without the warning, 57 tests, lint and `tsc` pass, and the CI `test` and Docker `build-dev` jobs on `development` are green. Found while doing it: `npm install-scripts deny ... --dry-run` wrote the entries to `package.json` anyway, so trust `git diff`, not the flag.

## `test-exclude` is overridden to version 8; `whatwg-encoding` is left alone

**Decision:** `package.json` has `"overrides": { "test-exclude": "^8.0.0" }`. It makes the coverage tooling (`jest` → `@jest/transform` → `babel-plugin-istanbul` → `test-exclude`) use `glob@13`, the version Jest's reporters already use, instead of the deprecated `glob@10.5.0`. `whatwg-encoding@3.1.1` (deprecated, pulled in by `jsdom@26` through `jest-environment-jsdom`) is not overridden.

**Why:** Both are dev-only and neither is in the image (`npm audit --omit=dev` reports 0). The `glob` override is small and its only user is the coverage report, so it is cheap to test. The `jsdom` fix would mean forcing jsdom 26 to 31 under every page test, and Jest does not support jsdom 31 yet (`jest-environment-jsdom@30.5.2` pins `^26.1.0`), so a cosmetic deprecation notice is not worth risking the tests that gate every release.

**Trade-off:** The override forces a major version that `babel-plugin-istanbul` has not declared. It is only exercised by `npm run coverage`. Dependabot will not say when it becomes unnecessary: **delete the override once `babel-plugin-istanbul` depends on `test-exclude ^8` itself** (check with `npm view babel-plugin-istanbul dependencies.test-exclude`). Remove it the same way for `whatwg-encoding` when `jest-environment-jsdom` moves to a newer `jsdom`.

**Checked on 2026-11-22:** after the override `npm ls glob` shows no `glob@10`, 22 packages were removed, `npm run coverage` ran (99.68% statements and lines) and the 57 tests, lint and `tsc` passed. The CI `test` and Docker `build-dev` jobs on `development` are green.

## Dependabot's Node 26 pull request is closed on purpose

**Decision:** The pull request that bumps the `node` image in the `Dockerfile` from `24.22.2-alpine3.24` to `26.13.1-alpine3.24` is closed with `@dependabot ignore this major version`. The runtime stays on Node 24 LTS until the whole toolchain moves at once.

**Why:** Node 24 is not set in one place. It is in `.nvmrc` (which CI reads), `engines` and `@types/node ^24` in `package.json`, and the `Dockerfile`. Dependabot would only change the `Dockerfile`, so the image would run Node 26 while lint, type checks and tests ran on Node 24, which breaks the rule that development, CI and the image use one version. Node 26 is a supported LTS, so the upgrade is wanted later, as one deliberate change across all of those places.

**Trade-off:** The ignore rule did not stick the first time (an earlier Node 26 pull request was closed the same way and a new one appeared with the next patch release), so expect it to come back. If it does, add an explicit `ignore:` entry for the major version to `.github/dependabot.yaml`; that file only takes effect once it is on `main`, so it goes out with a release.

**Checked on 2026-11-22:** the two other open pull requests were handled differently. `@testing-library/user-event` (patch, dev-only) was merged after its checks passed. `mongodb` 7.6.0 to 7.9.0 is a production dependency whose unit tests mock the driver, so a green check proved little: it was merged, then run against a real MongoDB 8.0 with `docker compose` (password `p@ss:w/rd%`, driver `7.9.0` inside the container, `200` on the list, the `email_1` unique index with the case-insensitive collation, `201` on create, `409` on a duplicate in another case, `200` on update with its own email, `204` on delete) before the release through `stage` (Trivy passed), the Helm tag bump (pod `1/1 Running`, Image ID equal to the `stage` digest) and `main`.

**Checked on 2026-12-04:** `mongodb` 7.9.1, a security release, was run against MongoDB 8.0 with `docker compose` (driver `7.9.1` inside the container, `200` on the list, `201` on create, `409` on a duplicate in another case, `200` on update, `204` on delete), then released through `stage` (Trivy passed), the Helm tag bump (pod `1/1 Running`, Image ID equal to the `stage` digest) and `main`.

## ESLint stays on 9, and the dev-only audit findings are accepted

**Decision:** ESLint stays on the 9.x line, and the `npm audit` findings that remain (18 on 2026-12-04, down from 24; all moderate, all in dev tooling) are accepted for now. Neither is forgotten: both have a condition for revisiting.

**Why ESLint stays on 9:** `eslint-config-next@16.4.6` declares `eslint >=9.0.0`, but the plugins it installs have their own limits, and three of them are at their latest release without ESLint 10 support: `eslint-plugin-react@7.37.5` (up to `^9.7`), `eslint-plugin-import@2.32.0` (up to `^9`) and `eslint-plugin-jsx-a11y@6.10.2` (up to `^9`). Installing ESLint 10 would need `--legacy-peer-deps` or `overrides`, which would run it with plugins that say they do not support it, and ESLint 10 removed older plugin APIs, so lint could break or quietly skip rules. The "no longer supported" notice for 9.x is only a notice. This is an inference from the declared peer ranges; the install was not tried.

**Why the audit findings are accepted:** `npm audit --omit=dev` reports 0, so nothing is in the image. The 24 findings come from two root causes. One is `minimatch@10.2.6` (denial of service through a crafted pattern, GHSA-g3hv-75wg-m249, fixed in 11.0.1), which sits inside `glob`, `test-exclude` and `typescript-estree`; the rest of the list are packages that depend on it. They run only on our own files in CI and on a developer machine. The fix npm offers (`npm audit fix --force`) is a downgrade to `jest@29.7.0`, which trades the test framework for a moderate dev-only warning.

**Trade-off:** `npm audit` is not clean, and the project shows a "no longer supported" notice for ESLint. A single `overrides` entry for `minimatch` would probably clear most of the list, as the `test-exclude` override did for `glob`, but it forces a major version that Jest and ESLint have not tested.

**When to revisit:** ESLint, when `npm view eslint-plugin-react peerDependencies.eslint` (and the same for `eslint-plugin-import` and `eslint-plugin-jsx-a11y`) lists `^10`; Dependabot should then offer it, and it goes in as its own commit. Audit, after the next Jest or `typescript-eslint` release, with `npm audit`; if the list is still there and a clean audit matters, try the `minimatch` override and run tests, lint, `tsc` and `npm run coverage` before keeping it.

**Checked on 2026-11-22:** `npm audit --json` listed 24 packages (all moderate, `fixAvailable` pointing at `jest@29.7.0` or a `typescript-eslint` update), and `npm view` showed the plugin peer ranges above. The reasoning about the audit findings above describes that day.

**Update, 2026-12-04:** new advisories added a critical (`cross-spawn`, Windows only) and a high (`ws`), both in dev dependencies. `npm audit fix`, without `--force`, changed only the lockfile and fixed both. It also moved `typescript-eslint` to 8.74.0, which uses a fixed `minimatch`, so 18 moderate findings remain, from `glob` and `minimatch` inside Jest's tooling. The forced fix npm now offers is still a Jest downgrade (`jest@30.4.2`). `npm audit --omit=dev` stayed at 0. CI audits production dependencies only, so it did not report the two new findings.

## Only listed fields are stored

**Decision:** `createContact` and `updateContact` copy `name`, `email`, `company`, `role` and `status` out of the request, through one helper (`editableFields` in `app/lib/contacts.ts`). Anything else a client sends is dropped. `_id` and `color` are set by the server.

**Why:** The validator checked that the required fields were present and well formed, but it did not remove extra ones, and the data layer spread the whole input into the document. A client could therefore choose the `_id` of a new contact (a string there would break reading it back), set `color`, or add any field of its own; an update could change `color` or add fields. This was found by reading the code. Listing what is allowed is safer than listing what is forbidden, because a field nobody thought of is refused by default.

**Trade-off:** A new editable field has to be added to the helper as well as to the types and the validator, or it is silently not saved. Extra fields are ignored rather than rejected with `400`, so a client with a typo in a field name gets no hint beyond the missing required field. The change does not clean up documents written before it.

**Checked on 2026-12-03:** two unit tests, each seen failing first, send `_id`, `color` and `admin` on create and on update. Then against a real MongoDB with `docker compose` and `curl`: a `POST` and a `PUT` carrying those fields answered with a server-generated `id`, an unchanged `color` and no `admin`; the `PUT` still saved the new `role` and `status`; and `findOne` in `mongosh` showed the stored document with an `ObjectId` and no extra field.

**Released on 2026-12-03:** through `stage`, the Helm tag bump and `main`. In the cluster the same `POST` and `PUT` ignored the extra fields, and the pod and `:production` run the manifest `stage` built (`sha256:f40f695c...1085`).

## Some Alpine packages are upgraded in the runtime stage

**Decision:** The `prod` stage of the `Dockerfile` runs `apk upgrade --no-cache busybox busybox-binsh ssl_client libssl3 libcrypto3`. The Node base image stays pinned to `node:24.22.2-alpine3.24`.

**Why:** On 2026-12-03 Trivy blocked a `stage` build with seven HIGH findings in these five packages (`busybox` 1.37.0-r31 and OpenSSL 3.5.9-r0), all with published fixes, and none in the app's own packages. The release being blocked contained a bug fix and had changed no dependency. The usual response, bumping the pinned Node image, would not have helped: `node:24.23.0-alpine3.24` still shipped the old versions. Alpine already had the fixed ones. Upgrading only the named packages changes less than a full `apk upgrade`, and ignoring the findings would have shipped known, fixable vulnerabilities.

**Trade-off:** This layer takes whatever Alpine offers when it is built, so the same commit built on another day can differ; the pushed image is still fixed by its digest. The build cache can reuse the layer while the line and everything above it stay the same, so it does not pick up later fixes by itself, and a new finding means changing it again. **Delete the line once the pinned Node image includes these versions or newer** (check with `docker run --rm node:<tag> apk list --installed`).

**Checked on 2026-12-03:** a local build of the `prod` stage showed `busybox` 1.37.0-r32 and OpenSSL 3.5.10-r0, and a local Trivy run (`CRITICAL`, `HIGH`, fixable only) exited `0` with no findings. Then the `stage` run built, scanned and pushed the image, the cluster rolled it out (one pod `1/1 Running`, 0 restarts), and `main` retagged the same manifest as `:production`.

**Checked again on 2026-12-07:** `node:24.23.0-alpine3.24` (digest `sha256:da569d43...1a4c`) still had the same seven HIGH findings, so the line stays.

## Metrics use `@prometheus-io/client` instead of `prom-client`

**Decision:** `app/lib/metrics.ts` imports from `@prometheus-io/client` `^0.16.1`. `prom-client` 15.1.3 is removed.

**Why:** `prom-client` is deprecated, and its npm page says it "has been replaced by `@prometheus-io/client`". It is the same code, now maintained as a Prometheus subproject (`prometheus/client_js`, Apache-2.0), so it gets the fixes and `prom-client` no longer will. The breaking changes in 0.16.0 are the package name, dropped support for Node 16 to 23, cluster and worker-thread messages, exemplars, the `MetricType` type and subclassed metrics. The app uses none of those beyond the import, and it runs on Node 24, which the new package supports. `Registry`, `Counter`, `Histogram`, `collectDefaultMetrics` and `startTimer` behave as before, the registry still defaults to the Prometheus text format, and the metric names on the Grafana dashboard (`http_requests_total`, `http_request_duration_seconds`) do not change.

**Trade-off:** The package is before 1.0. The caret in `^0.16.1` allows only 0.16 patches, so a 0.17 release, which may break things, comes as a separate Dependabot pull request; read its changelog first. Two new default metrics, `nodejs_eventloop_utilization_summary` and `nodejs_eventloop_utilization_histogram`, add a few more series per pod. They are not on the dashboard.

**Checked on 2026-12-07:** a test asserting `nodejs_eventloop_utilization_summary` on `/api/metrics` failed with `prom-client` and passed after the switch. 59 tests, lint, `tsc` and `next build` passed, and `npm audit --omit=dev` reported 0. A local `prod` image, run without a database, answered `200` on `/api/health`, showed both new metrics, and counted a failing `/api/contacts` request as `http_requests_total{method="GET",route="/api/contacts",status="500"} 1`. The `development` run was green.

**Released on 2026-12-07:** through `stage` (Trivy passed), the Helm tag bump and `main`. In the cluster one pod is `1/1 Running` with 0 restarts, its Image ID is the manifest `stage` built (`sha256:f6ff8b5e...53cd`), the API answers `200`, Prometheus reports `up` = `1` for the pod, and `nodejs_eventloop_utilization_summary` arrives from it. `:production` wraps the same manifest.
