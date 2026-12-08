# Changelog

Consumers pin an exact tag, so every entry here is something a bump can change under you.
Read it before moving a pin.

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Versioning: semver, where
the "API" is the workflow inputs, the action inputs, and the chart values.

## [v1.19.0] — 2026-12-08

### Changed

- **Ingress certificates request an RSA 4096 key by default.** The chart's default Ingress
  annotations now carry `cert-manager.io/private-key-algorithm: RSA` and
  `cert-manager.io/private-key-size: "4096"` next to the `letsencrypt-dns01` issuer. Until now
  every certificate used cert-manager's default, RSA 2048. The NSA's post-quantum advisory
  (PP-26-4956) asks for RSA 3072 or more; 4096 is used because it is a size cert-manager
  documents (RSA 2048, 4096 or 8192) and 3072 is not. SYS-4257.
  - **What a bump does:** on the app's next deploy cert-manager sees the key differs and
    reissues the certificate (1-2 minutes). The old certificate keeps serving until the new
    one is ready, and the ingress picks it up without a restart.
  - **Cost:** about 2.3x the CPU of RSA 3072 per full TLS handshake on the server side.
  - **To stay on RSA 2048:** set `cert-manager.io/private-key-size: "2048"` under
    `ingress.annotations` in the app's `deploy/values.yaml`.
  - The golden render changed by exactly these two annotations.

## [v1.18.1] — 2026-11-27

### Fixed

- **A failed first install no longer wedges the release.** On a first install,
  `--atomic` means uninstall-on-failure. Where CI's namespace RBAC cannot delete a
  ServiceAccount, that uninstall died with `failed to delete release`. The release was left
  in `uninstalling`, and every re-run failed with
  `UPGRADE FAILED: "<app>" has no deployed releases` until someone deleted Helm's records
  by hand. Seen on omnicasa-management2 production, 2026-11-27. Two changes in
  `actions/helm-deploy`:
  - A release that has never been live (a first install, or one whose every revision
    failed) deploys without `--atomic`, whatever the `atomic` input says. A failed one is
    left as `failed`, with its pods in the namespace for `k8s-diagnostics` to read, and
    the next deploy upgrades over it. Upgrades of a release that has been live are still
    atomic.
  - "Unstick a pending release" also handles `uninstalling`, and a `pending-install` with
    no live revision. `helm rollback` cannot help either, so it deletes the release's Helm
    records (`owner=helm,name=<release>` secrets) and the deploy installs fresh. The install
    adopts leftover objects through their ownership annotations. Needs `list` and `delete`
    on secrets, which the deployer Role already grants.

  What a bump changes under you: a failed deploy of a never-live release no longer cleans
  up after itself.
  Its pods stay in the namespace, serving nothing, until the next deploy.

## [v1.18.0] — 2026-11-23

### Added

- **Report-only security scans in `deploy.yml`, on by default: gitleaks and Trivy.** New
  input `security-scan`, default `true`: every caller gets the scans when it moves to this
  release, with no change to its workflow. Opt out with `security-scan: false`. When on:
  - the build job scans the pushed image digest with Trivy (vulnerabilities and secrets)
    and writes a CycloneDX SBOM, before "Shred build secrets";
  - a new job `Security scan (source)` runs gitleaks over the new commits and Trivy
    over the source tree, Dockerfile and Helm values, in parallel with the build. Gitleaks
    scans only the new commits of a PR or push (`base..head`); a manual run
    (`workflow_dispatch`) scans the full history, which is how to run the one-off full scan. No other
    job waits for it. It runs only on a call that builds, so a `build-only` call plus
    several `build: false` deploy calls of one commit scan it once.

  Findings go to the job summary, a `::warning` annotation and a `security-*` artifact
  (SARIF, JSON, SBOM, 30 days). Every scan step has `continue-on-error` and a timeout, so
  nothing can fail or gate the deploy; the image scan adds well under a minute before it.
  New actions `actions/gitleaks-scan` and `actions/trivy-scan`. Both download the release
  binary and check a SHA-256 kept in this repo, instead of using `gitleaks/gitleaks-action`
  (paid licence on org repos) or `aquasecurity/trivy-action` (tags hijacked in March 2026,
  CVE-2026-33634). A `.trivyignore` and a `.gitleaks.toml` in the caller repo are honoured.

  Needs no new permission or secret: `actions/upload-artifact` and a read-only token.

  What a bump changes under you: the build job is a minute or less longer (the image scan,
  measured at about 15 s on sang-demo), one extra job runs in parallel, and two artifacts
  per run are stored for 30 days. A caller that pins an exact tag gets none of this until
  it moves its pin.

## [v1.17.0] — 2026-11-07

### Changed

- **The deploy and rollback jobs run on the org runner by default, with no OVH allowlist
  round-trip.** `ci-runner01` (group `omnicasa-runners`, label `omnicasa-ovh`) has its
  egress IP permanently on both OVH allowlists, so a nodepool upscale no longer fails the
  deploy. New inputs on `deploy.yml` and `rollback.yml`: `deploy-runs-on` (JSON, default
  `{"group":"omnicasa-runners","labels":["omnicasa-ovh"]}`) and `ovh-allowlist` (default
  `false`). Only the job that holds `environment:` moves; resolve, test, build and notify
  stay on `runs-on`. The job also deletes `/tmp/kubeconfig` at the end, since the runner
  is persistent.

  To stay on a hosted runner, pass `deploy-runs-on: '"ubuntu-26.04"'` and
  `ovh-allowlist: true`. Existing callers move to the org runner when `v1` moves to this release.

## [v1.16.0] — 2026-10-23

### Added

- **Build & push prints the image's `node -v` to the log and the job summary.** After a
  successful `docker/build-push-action` it pulls the digest just pushed, runs
  `node -v` with the image's own entrypoint overridden, and writes the version. The
  step is print-only: `continue-on-error: true`, a 3-minute timeout, and a warning if
  the image has no `node` or the pull fails. Existing callers need no change.

## [v1.15.1] — 2026-10-11

### Changed

- **The OVH IP allowlist now waits out a nodepool upscale.** While a nodepool scales up, OVH
  answers the add with `400` and a message containing `UPSCALING`. That used to burn the 3
  attempts (about 10 seconds) and fail the deploy. Now `ovh-ip-restriction.sh` retries every
  15s on that error, on a separate time budget. Other errors keep the old 3-attempt behavior.

  The budget defaults to 900s. `ovh-ip-allowlist` takes a new `upscale-wait` input (seconds),
  and `deploy.yml` a new `ovh-upscale-wait` input that feeds both the add and remove steps.
  Existing callers need no change.

## [v1.15.0] — 2026-10-11

### Changed

- **`autoscaling.minReplicas` may now be `0`** (the schema minimum was `1`). With
  `autoscaling.enabled: true` the chart already omits `spec.replicas` from the Deployment, so
  KEDA owns the count and a Helm upgrade no longer resets it.

  Before, an app that wanted scale-to-zero had to turn the chart's ScaledObject off, ship its
  own through `extraManifests`, and set `replicaCount: 0`, which made every `helm upgrade` set
  the Deployment to zero and kill running work. Now it sets `minReplicas: 0` with an event
  trigger and no cpu/memory targets (KEDA cannot scale those from zero and rejects the
  ScaledObject). Existing values are unaffected: no default changes.

## [v1.14.1] — 2026-10-03

### Changed

- **`release.yml` no longer moves `v1`, and no longer fails trying.** It still refuses a
  tag that is not `vX.Y.Z` or absent from this file, still publishes the release notes,
  and now ends by pointing at the new `scripts/move-major.sh vX.Y.Z` — as a warning with
  a job summary, not a red run.

  The script is the one manual step in a release. It refuses a tag that is not reachable
  from `origin/main` (v1.12.0's failure) or that is older than the current `v1` (which
  would roll every consumer back — nothing in `release.yml` ever compared versions), and
  it confirms before pushing unless given `-y`.

  Why it cannot do it itself: GITHUB_TOKEN is a GitHub App token, and GitHub refuses to
  point a ref at a tree that touches `.github/workflows` unless the token holds a
  `workflows` permission — which is not a key a `permissions:` block can set, so the
  workflow cannot grant it to itself. Both routes are closed; the REST refs API is not a
  way around it:

  ```
  ! [remote rejected] v1 -> v1 (refusing to allow a GitHub App to create or update
    workflow `.github/workflows/ci.yml` without `workflows` permission)

  gh: Resource not accessible by integration (HTTP 403)   # PATCH /git/refs/tags/v1
  ```

  Nearly every release here changes a workflow, so this is the normal path rather than an
  edge case. Releasing v1.13.1 is where it surfaced: the tag was pushed, `v1` stayed on
  v1.13.0, the notes step never ran, and nothing said so except a red run — a release
  that announced itself and shipped to nobody. The same `git push` worked for v1.13.0 two
  days earlier, so enforcement tightened under us rather than anything changing in the
  diff.

  Automating it again needs a PAT or a GitHub App with Workflows: write — a stored
  credential that can rewrite CI, which is a larger decision than the one-line manual
  push it replaces. Not taken here.

  Nothing to do when bumping; this only affects cutting a release.

## [v1.14.0] — 2026-10-03

### Changed

- **Runners are pinned to `ubuntu-26.04`** — the `runs-on` input default in `deploy.yml`,
  `rollback.yml` and `branch-guard.yml`, and the hardcoded label in this repo's own
  `ci.yml` and `release.yml`.

  `ubuntu-latest` becomes 26.04 between 2026-10-19 and 2026-11-19, rolled out gradually.
  The end state is not the problem; the window is. Two runs of the same commit can land
  on different images, and because consumers track the floating `v1` tag, a production
  deploy would pick that up with no PR to review. A version label makes the move one
  reviewed change instead.

  A caller that needs the old image can still pass `runs-on: ubuntu-24.04`.

- **`actions/setup-cluster` now fails if `helm` on PATH is not v3.** The 26.04 image
  preinstalls Helm 4 at `/usr/local/bin/helm`. `setup-helm` prepends its pinned v3.19.0,
  so the pin wins — but a PATH-order regression would otherwise be invisible: Helm 4
  applies server-side and dropped `--atomic`, so deploys stay green while silently
  losing automatic rollback. The `Verify toolchain` step asserts the major instead of
  only printing it.

  kubectl is unaffected in substance — 26.04 preinstalls 1.37.1, the action pins 1.31.0,
  and only the pinned client is ever on PATH.

  An app repo that pins `ubuntu-26.04` in its own workflows and lints them will need the
  same `.github/actionlint.yaml` entry added here: no actionlint release knows the label
  yet, so `runs-on` fails the `runner-label` check without it.

## [v1.13.1] — 2026-10-03

### Changed

- **Every third-party action now runs on node24.** GitHub deprecated node20 on the
  runners: a node20 action is already being forced onto node24 and annotated for it, and
  stops working when node20 is removed. Bumped `docker/build-push-action` 6 → 7,
  `actions/setup-node` 4 → 7, `azure/setup-helm` 4.2.0 → 5.0.1 and `azure/setup-kubectl`
  4 → 5.

  No input, chart value or workflow API changed, and the helm and kubectl versions stay
  pinned by `actions/setup-cluster`'s own inputs, so the new majors' defaults are not
  reachable. `build-push-action@v7` drops the `DOCKER_BUILD_NO_SUMMARY` and
  `DOCKER_BUILD_EXPORT_RETENTION_DAYS` envs, which this repo never set, and
  `setup-node@v5` caches automatically — the test job already passes `cache: npm`.

  Nothing to do when bumping, on a GitHub-hosted runner. A self-hosted runner needs
  Actions Runner v2.327.1 or later, which is what node24 requires; no Omnicasa caller
  overrides `runs-on` today.

## [v1.13.0] — 2026-10-01

### Added

- **Production deploys and rollbacks now post to Slack as well as Teams.** New
  `actions/slack-notify` sends a Block Kit message to a Slack incoming webhook, reading
  `SLACK_WEBHOOK_DEPLOYMENTS_ALL` (every production run) and
  `SLACK_WEBHOOK_DEPLOYMENTS_FAILED` (failures and cancellations). Its input contract is
  identical to `actions/teams-notify`, and a blank webhook is still a no-op.

  Nothing to do when bumping: a repo not on either org secret's access list sees no
  change. Moving a repo from Teams to Slack is an access-list edit, not a code change —
  the two transports are independent and either can be left unset.

### Fixed

- **A cancelled production run was reported as a success.** Both notify jobs classified
  the run with `contains(needs.*.result, 'failure')`, which is false when a job's result
  is `cancelled`. Cancelling a production deploy therefore posted
  "✅ Production deploy succeeded" to the deploys channel and nothing at all to the
  alerts channel. Cancellation is now its own outcome: ⛔, amber, and routed to the
  alert channels alongside failures. A failure anywhere still outranks a cancellation.

  **This lands for existing Teams consumers on bump**, not only for Slack. If anything
  downstream keys off the old title strings, note they changed shape. The title is now
  `<emoji> <repo> — Production deploy succeeded|failed|cancelled`, built from one verb,
  with a single ⛔ for both bad outcomes rather than ⚠️ in the deploys channel and 🚨 in
  the alerts channel for the same run. `Failed at:` is now `Stopped at:`, `App:` is now
  `Namespace/App:`, and a fact whose value is empty — `Image tag:` on a run that failed
  before the build — is dropped rather than printed as a bare label.

- **A dead notification webhook suppressed every later one.** A step with a custom `if:`
  keeps GitHub's implicit `success()`, and `curl -sSf` fails the step on any HTTP error,
  so the notify steps were serially coupled. An expired Power Automate webhook on the
  deploys channel therefore skipped the alerts channel too — on a failed production
  deploy, on-call was told nothing. Present since v1.9.0. Each post now runs on
  `always()`, guarded on the classifier having produced a result.

### Changed

- The four notification steps per workflow now read a single `Classify outcome` step's
  outputs instead of each re-deriving the result inline. Same posts, one place to change
  them. Both `notify` jobs are renamed `Notify (production)`.

## [v1.12.1] — 2026-09-20

No content change from v1.12.0 — the two tags have identical trees.

v1.12.0 was tagged on the release branch commit rather than on the squash-merge
commit that landed on `main`, so it was unreachable from any branch and
`git describe` on a main commit could not find it. This re-tags the same content
at `main`, and moves `v1` onto a commit that is actually in main's history.

Nothing to do when bumping: a consumer already on v1.12.0 runs the same bytes.

## [v1.12.0] — 2026-09-20

### Changed

- **The branch guard now allows each long-lived branch into the other by default.**
  `allowed-into-main` gains `staging` and `allowed-into-staging` gains `main`, so a
  `staging` → `main` promotion PR and a `main` → `staging` hotfix resync both pass
  without a caller override. Previously either failed with
  `'staging' cannot target 'main'`, which silently stalled `omnicasa-webhook` a whole
  flow behind for two weeks. Branch kinds are unchanged, and this only ever *widens*
  what is accepted — no PR that passed before starts failing.

  A repo that wants the old, stricter rule sets `allowed-into-main` explicitly. Note
  that an override **replaces** the default rather than extending it, so it must relist
  every kind it still wants.

## [v1.11.0] — 2026-09-19

### Added

- **`githubOnly` manifest key: pin app keys to the GitHub Environment.** Names listed
  there are never taken from a `secretSources` tier. If Doppler holds one, the deploy
  fails (regardless of `onError`), naming the key so it can be deleted from Doppler.
  `APP_DOMAIN` and the manifest's `domainVar` are always included. Enforced in both
  `actions/doppler-secrets` and `render-values`; checked by `validate-manifest.py`. See
  [env-contract.md](docs/env-contract.md#precedence-and-safety-rules-the-merge-enforces).

### Changed

- **A platform key or `APP_DOMAIN` in a Doppler config now fails the deploy.** Platform
  keys used to be dropped with a warning, and `APP_DOMAIN` from Doppler used to override
  the ingress host. Before bumping, delete any `OVH_*`, `KUBECONFIG_BASE64`,
  `IMAGE_PULL_SECRET_NAME`, `APP_DOMAIN` (or your `domainVar`) key from the app's
  Doppler configs.
- **Default `replicaCount` is now `2` in every environment.** Applies to the chart
  default and to `templates/values.yaml`. An app whose `deploy/values.yaml` (or
  `deploy/values.<env>.yaml`) still sets `replicaCount: 1` keeps one replica; drop
  or raise that key to pick up the new default. Doubles pod requests per app.

## [v1.10.0] — 2026-09-06

### Added

- **Optional Doppler-backed secret tier for app keys.** A manifest's
  `secretSources` block maps each GitHub Environment to a Doppler config;
  `actions/doppler-secrets` fetches it via a GitHub OIDC exchange (no static
  Doppler token stored anywhere) and `render-values` merges it over the
  GitHub-resolved values, Doppler winning by name. Platform keys (`OVH_*`,
  `KUBECONFIG_BASE64`, `IMAGE_PULL_SECRET_NAME`) are denied in both the fetcher
  and the merge and can never be overridden this way. Fails the deploy by
  default if a configured fetch fails (`onError: warn` opts out). Deploy-time
  only — build args and rollback are unaffected. See
  [env-contract.md](docs/env-contract.md#tier-2--doppler-optional).

## [v1.9.2] — 2026-09-06

### Changed

- **Teams alert cards are more useful at a glance.** The title now names the
  repository (`⚠️ omnicasa/app — Production deploy failed`) and is itself a
  clickable link to the run, in addition to the existing "Open run" button. The
  fact list is trimmed: `Repository` is dropped (already in the title), `App` is
  one line (`<namespace> / <app>`), and the per-job breakdown collapses to a
  single `Failed at: <job>` line that's blank — and dropped — on success.

### Fixed

- **A failure in "Render Helm values" (deploy) or "Read app and namespace from
  the manifest" (rollback) crashed the Diagnostics step instead of skipping it.**
  `k8s-diagnostics` requires namespace/release and errors on blank ones; the
  Diagnostics step ran on any earlier failure in the job, including the one that
  produces those values. Gated on the producing step's own outcome instead.
  Found live while exercising the Teams alert path on `sang-demo` with a
  deliberately-missing `required:` manifest key.

- **`helm-rollback` could leave a release stuck in `pending-rollback`, and hid the
  revision on a failed rollback.** Found live: a rollback onto an unhealthy revision
  timed out and left the release locked, blocking every later operation.
  `helm rollback` has no `--atomic` (no Helm 3 version does), so unlike
  `helm-deploy` it had no recovery. It now runs the same "unstick a pending
  release" step `helm-deploy` runs before its upgrade, and adds
  `--cleanup-on-fail` (the closest rollback gets to atomic).

  Separately, the `revision` output was only captured after a successful
  rollback — a failed one exited before `helm status` ran, so the alert reported
  no revision at all. It's now captured either way, so on-call sees where the
  release actually landed.

## [v1.9.1] — 2026-09-05

### Fixed

- **The `notify` job added in v1.9.0 broke every caller's deploy/rollback.**
  `failure()` was used inside a `with:` field to pick the Teams message status and
  title. GitHub only allows `success()`/`failure()`/`always()`/`cancelled()` at the
  top of an `if:` conditional; used anywhere else the caller fails to resolve with
  `Unrecognized function: 'failure'` before any job runs. Replaced with
  `contains(needs.*.result, 'failure')`, a plain function valid in either place.

  Anyone who pinned `v1.9.0` must move to `v1.9.1`; every deploy and rollback on that
  tag fails at workflow-resolution time, regardless of environment.

## [v1.9.0] — 2026-09-05

### Added

- **Production deploys and rollbacks can now notify Microsoft Teams.** `deploy.yml` and
  `rollback.yml` each gained a `notify` job, scoped to `production` only, via the new
  `actions/teams-notify`. Two channels: `MSTEAMS_WEBHOOK_URL_DEPLOYS` posts every
  production deploy or rollback, success or failure; `MSTEAMS_WEBHOOK_URL_ALERTS` posts
  failures only. Both are optional **organization**-scoped secrets — a repo without
  either just gets a blank webhook-url and the notify step no-ops.

  They must stay org-scoped rather than per-environment: the notify job declares no
  `environment:` on purpose, so a failure alert is never stuck waiting behind
  production's required-reviewer gate. See
  [multi-environment.md](docs/multi-environment.md#production-alerts-to-ms-teams).

  The webhook is a Power Automate "Workflows" incoming webhook, not the legacy Office
  365 Connector — Microsoft retired the latter, and it silently drops the Adaptive Card
  payload this sends.

  **Migration.** No repo has either secret today, so nothing changes for anyone on this
  bump until an org secret is created and granted.

### Changed

- **`prodtest` now builds its own image instead of promoting staging's.** Its default
  registry prefix moves from `staging` to `prodtest`, so the ref goes from
  `<registry>/staging/<app>:<sha>` to `<registry>/prodtest/<app>:<sha>`.
  `REPOSITORY_PREFIX` in `actions/resolve-target/target.py` is now empty; every
  environment reads its own name.

  Promotion was the better design and is still available — it just cannot be the
  *default* on an estate where stage-k8s and prod-k8s have separate OVH registries. A
  prodtest pod reaching for `staging/<app>` needs stage-registry credentials in a
  prod-k8s namespace, which no namespace here has, so the old default produced
  `ImagePullBackOff` on first use.

  **Migration.** No repo has `prodtest` enabled today, so nothing in the estate changes
  on this bump. A repo that DOES promote — any caller with a `build-only: true` job
  feeding prodtest, `templates/caller-deploy-4env.yml` included — must add:

  ```yaml
  environments:
    prodtest:
      repositoryPrefix: staging
  ```

  Without it the build pushes `staging/<app>` and the deploy pulls `prodtest/<app>`.
  `check-workflow.sh` now **fails** on that combination instead of letting it reach a
  cluster; the old warning, which fired when a repo did *not* promote, is gone because
  not promoting is now correct.

  The prodtest namespace is unaffected — still `prodtest-<app>`, from the separate
  `NAMESPACE_PREFIX` table.

## [v1.8.0] — 2026-09-04

### Changed

- **The chart's default `cert-manager.io/cluster-issuer` is now `letsencrypt-dns01`,
  was `letsencrypt`.** DNS-01 does not need the host reachable on :80, so it serves
  environments that are not publicly exposed and is the only solver that can issue a
  wildcard.

  This changes every release that does not set the annotation itself, on its next
  deploy — cert-manager sees a new issuer on the Ingress and re-issues. **Before moving
  a pin, confirm `letsencrypt-dns01` exists on the target cluster and its solver holds
  credentials for that app's zone.** If it does not, issuance fails while the existing
  certificate stays in the Secret, so the release goes green and nothing breaks until
  that certificate reaches renewal, weeks later.

  Both stage-k8s and prod-k8s were given the issuer before this release, so no Omnicasa
  app needs to act. The warning above is for a cluster added later.

  Apps that need HTTP-01 pin it back per environment:

  ```yaml
  # deploy/values.<environment>.yaml
  ingress:
    annotations:
      cert-manager.io/cluster-issuer: letsencrypt
  ```

  The golden render does not cover this: `tests/fixtures/omnicasa-tools` sets the
  annotation explicitly, so `tests/golden/omnicasa-tools.yaml` is unchanged and CI
  stays green either way.

## [v1.7.1] — 2026-08-21

### Fixed

- `render-build-args` emitted `secret-files` in the buildx **CLI** form
  `id=NAME,src=PATH`. `docker/build-push-action` splits each line on the first `=` and
  treats the remainder as the filename, so it looked for a file called
  `NAME,src=/path`, logged `##[warning]secret file ... not found`, and **carried on**.
  Every declared build secret then reached the Dockerfile as an empty string, and the
  build failed much later somewhere unrelated — for a Next.js app, as "Failed to
  collect page data" naming a route with nothing to do with the missing value.

  The correct form is `NAME=PATH`. CI now asserts it and rejects the CLI form, because
  the failure mode is a warning rather than an error and is otherwise invisible.

  Anyone on v1.7.0 using `buildArgs.secrets` must move to v1.7.1; `buildArgs.variables`
  was unaffected.

## [v1.7.0] — 2026-08-21

### Added

- **Manifest-driven docker build args.** A new `buildArgs:` block in
  `.github/deploy-manifest.yml` resolves build inputs from the target GitHub
  Environment, rendered by the new `actions/render-build-args` action inside the
  deploy workflow's build job:
  - `buildArgs.variables` → `--build-arg NAME=value`, read from `vars.*`
  - `buildArgs.secrets` → buildx `--secret id=NAME`, read from `secrets.*` and mounted
    as a file, so a credential the build genuinely needs is never written into the
    image metadata or the GHA cache. Each name needs a matching
    `RUN --mount=type=secret,id=<NAME>` in the app's Dockerfile.

  This exists because a caller **cannot** do it: `jobs.<id>.environment` is not allowed
  on a job that uses `uses:`, so every expression in that job's `with:` resolves at
  repository and organization scope and an environment variable reads as empty. The
  build job inside the reusable workflow does declare `environment:`, which is the only
  place an environment-scoped build input can be resolved. Resolves the open question
  in `docs/migration-backlog.md` item 2.

  Existing repos are unaffected: a manifest with no `buildArgs` block renders nothing,
  and the `build-args` workflow input keeps working — it is now merged with the
  manifest's rather than replaced by it. On a name set in both the manifest wins, with
  a warning, because only the manifest is resolved at the target environment's scope.

### Changed

- The `build-args` workflow input's description now states that it is evaluated in the
  caller, so it is only useful for a value identical in every environment.
- `scripts/validate-manifest.py` validates the new block: a name in both lists is an
  error, and so is a name in `env.secrets` passed as a build arg *variable*. It also
  reads the app's Dockerfile and **errors** when a declared `buildArgs.secrets` entry
  has no matching `--mount=type=secret,id=<NAME>` — without the mount the value is
  rendered, mounted and silently ignored, and the build succeeds without it. It warns
  when the Dockerfile has no `# syntax=` directive, which secret mounts require.

### Documentation

- `docs/env-contract.md` gains a **Build-time vs deploy-time** section.
- `docs/multi-environment.md` corrected: the OVH registry is **not** shared between
  stage-k8s and prod-k8s on this estate. Each cluster has its own, which means
  build-once-promote to `prodtest` needs a cross-registry mirror that does not exist
  yet. The previous text claimed a single shared registry and only the path prefix
  separating environments.

## [v1.6.1] — 2026-08-21

### Documentation

- `docs/onboarding.md` named the required status check **Branch guard**, which is the
  workflow's `name:` and not a check that exists. A reusable workflow reports as
  `<caller job> / <inner job name>`, so the string to require is `guard / Branch naming`.
  Added a table of the real check names for every caller, and a note that renaming a
  caller job renames its checks — which silently blocks every PR if that check was
  required.

### Changed

- Third-party action pins moved by Dependabot. All three are **major** bumps, so read
  this one before moving a pin:
  - `actions/checkout` 4 → 7, in `ci.yml`, `deploy.yml`, `release.yml` and `rollback.yml`
  - `docker/login-action` 3 → 4, in the deploy workflow's build job
  - `docker/setup-buildx-action` 3 → 4, in the same job

  No input to any reusable workflow, composite action or chart value changed, which is
  why this is a patch release.

  What CI does **not** cover: the deploy path itself. `ci.yml` lints, renders the chart
  and exercises the renderer, but never checks out on a `pull_request` deploy, never logs
  in to a registry and never builds an image — so all three of these actions are used in
  places the release gate does not reach. Two behaviours worth confirming against a real
  run before a production deploy relies on them:
  - `deploy.yml` passes `ref: ${{ github.event.pull_request.head.sha }}` to checkout,
    which is **empty on push events** and depends on empty meaning "the default ref".
  - `docker/login-action` still takes `registry` / `username` / `password` unchanged;
    that is the OVH registry auth in the build job.

  Roll back with the Release workflow — dispatch it with `tag: v1.6.0` — if a deploy
  fails at checkout, at `docker login` or at buildx setup.

## [v1.6.0] — 2026-08-21

### Added

- **Four-environment flow.** `dev`, `staging`, `prodtest` and `production` across two
  long-lived branches: a PR into `staging` deploys dev, the merge deploys staging and
  prodtest in parallel from one build, and a merge into `main` deploys production. One
  new template, `caller-deploy-4env.yml` — the branch guard and rollback callers are
  flow-agnostic and were widened in place rather than forked.
  See [docs/multi-environment.md](docs/multi-environment.md).
- **Namespace and registry-prefix conventions.** `dev` → `dev-<app>`, `prodtest` →
  `prodtest-<app>`; `staging` and `production` stay `<app>`. `prodtest` reads its image
  from `staging/<app>` because it promotes the artifact staging built rather than
  rebuilding the commit. An explicit `environments.<env>.namespace` is still taken
  verbatim and no prefix is added on top.
- **`enabled` on/off switch.** `environments.<env>.enabled: false` in the deploy manifest
  skips that environment's build and deploy with a green tick and a log line, instead of
  failing on credentials that were never created. A top-level `enabled: false` pauses
  every environment at once.
- `actions/resolve-target` — one implementation of "which app, which namespace, which
  registry repository, is it on", shared by the build job, the deploy job and the rollback
  workflow. It replaces three hand-rolled copies of that logic.
- `build-only` input on `deploy.yml`, plus an `image-tag` workflow output. One build job
  can now feed several deploy jobs, which is what lets staging and prodtest deploy the
  same bytes concurrently.
- `environment-branches` input on `deploy.yml`, defaulting to `production=main`. A run
  whose ref is not that branch cannot deploy that environment and fails in the
  credential-free `resolve` job with a message saying which branch to use. Closes the
  `workflow_dispatch` gap where the branch and the environment are two unconnected
  dropdowns. Only production is pinned by default: `staging` and `dev` deploy from PR
  head branches on one flow or the other, and `prodtest` is left open so a feature branch
  can be rehearsed on prod-k8s before it is merged. This is a second lock beside the
  GitHub deployment-branch policy, not a replacement: the policy is settings state that a
  new repo can silently lack.
- `allowed-into-staging` input on `branch-guard.yml`, and `staging` recognised as a PR
  base. Previously a PR into `staging` matched no policy and the guard skipped.
- `templates/caller-branch-guard.yml` now triggers on PRs into `staging` as well as
  `main`, and `templates/caller-rollback.yml` lists all four environments. Both are
  inert additions on the two-environment flow — no `staging` branch means no PR targets
  it — so one template serves both flows. Re-copy them to pick the change up; an
  existing copy keeps working unchanged.

### Documentation

- `docs/env-contract.md` gains a "which scope" section: what belongs at organization,
  repository and environment scope, why a key that differs anywhere must be set at
  environment scope everywhere, and why an app key at repository scope is the most likely
  route to prodtest writing to the production database.

### Fixed

- `release.yml` on `workflow_dispatch` checked out the branch selected in the Actions UI
  rather than the tag named in the `tag` input, so re-pointing `v1` at an older release —
  the rollback path — moved `v1` to that branch's HEAD instead, while the log announced
  the older tag. It now checks out the requested tag and names the target commit
  explicitly. A tag push was always correct and is unaffected.

### Changed

- The "resolved to an environment name" check moved from the deploy job into the new
  credential-free `resolve` job, so a caller that forgets `environment:` on a
  `pull_request` trigger fails in seconds rather than after a full image build.
- The deploy job is now handed the registry repository the build job pushed to, rather
  than recomputing it. Same resolver either way; passing it removes the question.
- `environments:` may override a fifth key, `enabled`. The other four are unchanged.

Nothing here changes behaviour for a repo on the two-environment flow: `staging` and
`production` resolve to the same namespaces and the same registry prefixes as before, and
`caller-deploy.yml`, `caller-deploy-no-staging.yml`, `caller-branch-guard.yml` and
`caller-rollback.yml` are untouched.

## [v1.5.0] — 2026-08-16

### Changed

- `branch-guard.yml` accepts two more branch kinds by default: `perf/` (speed or resource
  work with no behaviour change) and `ci/` (pipeline and workflow changes, previously
  forced into `chore/`). Both `allowed-into-main` and `allowed-into-develop` now default to
  `feat/,fix/,perf/,refactor/,chore/,ci/,hotfix/`.

  Widening only — no branch name that passed before fails now, so no consumer action is
  needed. A repo that pinned a narrower list via `allowed-into-main` keeps its own list.

## [v1.4.0] — 2026-08-14

Supersedes v1.3.0, which was tagged but never promoted to `v1` — its release run failed
the "unrecorded change" guard, so `v1` stayed on v1.2.0. Everything below is therefore
new to any consumer tracking `v1`, including the parts first tagged in v1.3.0.

### Added

- **`branch-guard.yml`** — a reusable workflow enforcing the house branch naming on
  pull requests. Default: `main` accepts `feat/`, `fix/`, `chore/`, `refactor/` and
  `hotfix/`. Both allow-lists are inputs. Unknown base branches are skipped rather
  than blocked, so adding a `release/*` flow later does not require touching this first.

- **`templates/caller-deploy.yml`** — the house flow. A PR into `main` deploys its head
  commit to staging; the merge to `main` deploys production. There is no `develop`
  branch: an integration branch means code lands somewhere shared before anyone has
  run it. `hotfix/*` takes the same route as everything else — it is a label, not a
  second pipeline, and gets no separate domain.

- **`templates/caller-deploy-no-staging.yml`** — the same, minus the staging lane, for
  a repo with no staging cluster entry. Switching later is a two-line change.

- **`templates/caller-branch-guard.yml`** — three-line caller for the guard.

### Deprecated

- `templates/caller-deploy-gitflow.yml`, `caller-deploy-1branch.yml` and
  `caller-deploy-2branch.yml` are superseded by the two templates above and carry a
  header saying so. They target a `develop` branch or the older naming. Nothing
  references them; they are kept only while repos migrate.

### Fixed

- `deploy.yml` is now pull-request-aware. Three things were wrong for PR triggers:

  - The image was tagged `github.sha`, which on a `pull_request` is the **merge**
    commit — a synthetic commit on no branch that changes whenever the base moves,
    so the tag could not be traced to anything. Now tags `pull_request.head.sha`.
  - `actions/checkout` took the merge ref while the tag named the head commit, so the
    image contents and its tag described different code. Both now use the head commit.
  - The environment fell back to `github.head_ref`, which on a PR is a branch name
    like `feat/login`, not an environment. That fallback is gone, and a new preflight
    step fails fast if the resolved environment looks like a branch ref (`42/merge`,
    `feat/login`) instead of resolving no secrets and failing obscurely later.

## [v1.3.0] — 2026-08-14 — do not use

Tagged, but `v1` was never moved to it: the release run failed because CHANGELOG.md had
no `v1.3.0` entry, so the tag exists while `v1` stayed on v1.2.0. Its branch flow —
`feat/* → develop → main`, with staging deployed from the PR into `develop` — was
replaced before it shipped. Pin v1.4.0 or `v1` instead.

## [v1.2.0] — 2026-08-14

### Added

- `helm-deploy` now captures unhealthy pods **during** the upgrade, not after it.

  A background loop snapshots pod phase, container state and reason, current and
  `--previous` logs, and warning events every 5s while `helm upgrade` runs, and prints
  the last snapshot to the log and the job summary if the upgrade fails.

  This closes a real hole: `helm upgrade --atomic` completes its rollback *before*
  returning non-zero, deleting the failed ReplicaSet, its pods and their logs. Anything
  that inspects the cluster after the failure — including the existing `k8s-diagnostics`
  step — finds it already gone. The only moment the evidence exists is during the
  upgrade.

- `kubectl rollout status` failures now print the same pod state and logs. This covers
  the case `--atomic` does not: a release helm considers successful whose pods never
  settle. Nothing has been deleted at that point, so the failing pods are still readable.

## [v1.1.0] — 2026-08-14

### Removed — breaking for any manifest using `migration:`

- `migration` is no longer a `deploy-manifest.yml` key. The chart reads `migration.*`
  from `deploy/values.yaml` and always did; the manifest copy was only ever used to emit
  an action output that nothing consumed. So `migration.enabled: true` in a manifest
  looked like the switch and did nothing.

  Both `render-values.py` and `validate-manifest.py` now **hard-fail** if the key is
  present, naming the fix, rather than ignoring it silently. Move `migration.*` into
  `deploy/values.yaml`.

  Also drops the unused `migration-enabled` output from the `render-values` action.

## [v1.0.0] — 2026-08-14

First release. `omnicasa-tools` is the only consumer.

### Added

- Reusable `deploy.yml` (`workflow_call`): test → build → deploy, reproducing the
  `Omnicasa-Oauth2-Consent-App` pipeline step for step.
- Reusable `rollback.yml`, sharing the deploy concurrency group so the two can never
  overlap on one release.
- Composite actions: `setup-cluster`, `ovh-ip-allowlist`, `render-values`, `helm-deploy`,
  `helm-rollback`, `k8s-diagnostics`.
- Unified chart `omnicasa-app`, vendored at `actions/helm-deploy/chart`.
- `scripts/check-workflow.sh` and `scripts/validate-manifest.py`.
- `docs/estate-audit.md` and `docs/migration-backlog.md` — the seven-repo audit that
  motivated this repo, kept so it need not be re-derived.

### Fixed (relative to the per-repo pipelines this replaces)

- `ovh-ip-restriction.sh` now checks the HTTP status. Previously a failed allowlist `add`
  exited 0 and surfaced ten minutes later as an opaque `kubectl` timeout.
- ConfigMap and Secret templates quote values properly. `{{ $key }}: "{{ $val }}"` produced
  invalid YAML for any value containing `"`, `:` or a newline.
- `PodDisruptionBudget` is opt-in. It used to render unconditionally at `maxUnavailable: 50%`,
  which blocks node drains on a single-replica Deployment.
- `concurrency.group` includes the repository, so repos do not serialise against each other.
- `chart.name` defaults to `.Release.Name`, not `.Chart.Name`. With a shared chart the old
  default would rewrite `app.kubernetes.io/name` and hit the immutable
  `Deployment.spec.selector`, failing every migration outright.
