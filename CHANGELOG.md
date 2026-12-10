# Changelog

All notable changes to the Semaphore UI test automation project are documented in this file.

## [Unreleased]

### Changed

- Pinned the framework quality gate, core API/UI job and configuration matrix to Ubuntu 24.04.
  Playwright 1.53.1 cannot install Chromium on Ubuntu 26.04 selected by `ubuntu-latest`.

- Waits for Semaphore tasks, their output and their stop check the task at once and then every
  250 ms instead of first after 3 s and then every 3 s, so a test no longer spends at least 3 s on
  each task it runs. Reading the output of a finished task waits until Semaphore has stored all of
  it, since the application writes task output to the database every 500 ms after the status.

- The LDAPS profile now serves a certificate for `ldap` signed by a generated test CA that
  Semaphore trusts through `SSL_CERT_DIR`, so the profile passes with LDAP certificate
  verification, which Semaphore `develop` enables by default since `048df995`.

- Promoted the fixed shell-output, remote survey-secret, and enum-default canaries to positive
  regressions on the current application source. The SQLite gate now protects complete task output
  and enum validation; the daily persistent-runner profile protects remote secret delivery.
- Made the production-like profile run its server and persistent runner from the same resolved
  application image so two-sided application fixes are tested without mixing release versions.
- Corrected the schedule fixture to send Ansible `limit` as an array, withdrawing the former
  BUG-003 false positive after cron and `run_at` passed on `v2.19.12` and current `develop`.
- Test tasks no longer reuse Gradle `UP-TO-DATE` results from a different mutable application
  environment.
- Centralized test-parameter fixture construction in a type-safe `FixtureCatalog`, replacing the
  growing fixture-specific condition chain in `StepsParameterResolver` without reflection or marker
  interfaces.
- Fixture paths are relative to `test-environment/fixtures`: `fixture-init` places the folder contents at the root of the fixtures Git repository, so records use `ansible/smoke.yml` instead of `test-environment/fixtures/ansible/smoke.yml`.
- Branch-isolation fixture branches are created inline by the `parallel-tasks` Compose overlay in the shared `fixture-repository` volume before `fixture-git-init` publishes it, replacing the mounted `setup.sh` and its separate local repository.
- Fixtures are served by a local `fixture-git` HTTP service inside the Compose network instead of being cloned from GitHub; the default `git.fixtures.repository` is `http://fixture-git/fixtures.git`, CI no longer sets `TEST_REPOSITORY`/`TEST_BRANCH`, and the server/runner fixture volume mounts are removed.
- Updated Playwright Java from 1.53.0 to 1.64.0 and refreshed the verified dependency
  checksums. Chromium installation continues to use the same resolved Playwright version as
  the tests; this release also supports Ubuntu 26.04 runners.
- Updated release profiles from Semaphore `v2.19.8` to `v2.19.12` and the SQLite/PostgreSQL upgrade path from `v2.19.7 → v2.19.8` to `v2.19.8 → v2.19.12`.
- Profile suites run test classes sequentially while `v2.19.12` has a concurrent task-output collector race; task concurrency remains covered inside its dedicated scenario.
- The final post-upgrade API regression suite now follows the same sequential execution rule, preventing the known output collector race from masking migration results.

### Added

- API-token owner isolation through cookie and Bearer authentication: owner-only prefix lists,
  harmless foreign revocation, and successful revocation by the rightful owner. Disposable
  per-test accounts and secret-safe listing reports keep the checks isolated and safe on failure.
- `feature-host-config` profile with credential-mapping scenarios on containers only: a parent
  repository over HTTP whose submodules come over HTTPS (Basic Auth from a URL mapping), plain HTTP
  and SSH (key from a Host mapping), a failed clone without either mapping, the Ansible `git` module
  and a `roles/requirements.yml` role through the URL mapping, and a playbook on an SSH target
  container reached through a Host mapping. `git_https_fixture_dir` gives each HTTPS fixture its
  own generated certificate. The profile runs in the daily configuration matrix.
- `run.sh start` / `exec` / `publish` / `stop` keep one runner container for a pipeline of separate Semaphore tasks (up, test, cleanup, publication), so they share one checkout's `build/` instead of each template's own; `exec test` records the outcome in `build/run-conclusion`, which `publish-external-results.sh` uses as the default `RUN_CONCLUSION`, and `RUN_URL` defaults to `SEMAPHORE_WORKFLOW_URL`, then to the task link `SEMAPHORE_TASK_DETAILS_URL`. The runner image now includes `python3`.
- BUG-010: an LDAP login with a local account's email returns `500` instead of `401` on Semaphore
  `develop` since `1201b3c1`. The LDAPS email-conflict test keeps its `4xx` assertion and stays red
  until the fix.
- Non-admin API-token authorization coverage for project isolation, guest mutation denial,
  membership revocation, and independent revocation of one token without invalidating a sibling
  token or the owner's cookie session. Token cleanup uses the creating user's session.
- Task-history pagination coverage for project and template lists, exact next-page headers,
  stable cursors after insertion, template filtering, and legacy limit/count compatibility.
- Cross-project task isolation coverage for task details, structured/raw output, template launch,
  and task stop, including foreign IDs in an accessible project and membership revocation in an
  existing session. Twelve API cases use disposable fixtures and verify mutation side effects.
- `scripts/publish-external-results.sh` and a `workflow_dispatch` job in `publish-pages.yml` that publish Allure results of runs outside GitHub runners: the server pushes raw results to an `orbantix-results/<run id>` branch, GitHub builds, archives and deploys the report and deletes the branch.
- Source filter (`GitHub` / `Orbantix`) on the Allure Pages history and an `archive --source` option that records where each run was executed; Orbantix runs are stored and redirected under `orbantix-<workflow>` keys so they never collide with GitHub runs.
- Project credential-mapping (`host_configs`) coverage: API contract for host and URL mappings
  (validation, credential-kind rules, duplicates, project scoping, role checks, referrer protection
  of the key, backup/restore by credential name) in every core profile; key-less Git clone, branch
  listing, Ansible SSH, per-host credential selection and HTTPS-to-SSH URL rewriting on the SSH
  profile; Basic Auth by URL prefix on the private HTTPS Git profile. Profile manifests may now
  name several comma-separated `test_class` values.
- Daily schedule lifecycle coverage for non-UTC cron execution, one-shot deactivation,
  `delete_after_run` cleanup, stored task parameters, and successful playbook output.
- Authentication lifecycle coverage for login metadata, logout invalidation/idempotency,
  self-service password changes, cross-user denial, and administrator password reset.
- A security-gap canary and source analysis proving that password changes leave other existing
  sessions authenticated.
- Full webhook integration configuration lifecycle coverage for integration list/get/update,
  project/integration aliases, matchers, and extracted values, including positive regression
  coverage for matcher update/delete and extracted-value delete.
- `external` profile running the `core-sqlite-local` suite against a user-managed Semaphore from `API_BASE_URL`/`API_USERNAME`/`API_PASSWORD`; it starts only the fixture services (now in `compose.fixtures.yml`) and publishes `fixture-git` on `FIXTURE_GIT_PORT` for `TEST_REPOSITORY`.
- Manual shell-output defect profile proving that `v2.19.12` can lose either short `stdout` or `stderr` after task success, with Linux CI evidence and upstream fix trace.
- Read-only `externalTest` suite with explicit target credentials and no dependency on local task fixtures.
- API-token lifecycle coverage for creation, prefix-only listing, bearer authentication, project access, revocation, expiry validation, and secret-safe HTTP diagnostics.
- Supported local-user lifecycle coverage for create, update, delete, absence verification, and recreation; unsupported deactivate/reactivate semantics are documented explicitly.
- Private HTTPS Git profile with trusted self-signed TLS, Basic Auth, successful playbook execution, missing-credential failure, and credential-leak checks.
- Repository-backed Ansible file inventory execution and a canary for create/update path-validation inconsistency.
- INI and YAML static multi-group inventory execution proving that a template limit selects only the requested host group.
- Plan-only Terraform and OpenTofu execution with real workspace inventory selection and no external provider downloads.
- Terraform/OpenTofu `TF_VAR_*` secret injection from a Variable Group with hash-based execution proof and API/output/report leak checks.
- Build-to-Deploy template chaining with successful-build selection, persisted linkage, nested history version, and executor target/incoming version checks.
- Password-login security coverage for account-enumeration resistance, empty credentials, session-cookie absence, repeated failures, and recovery through a valid login.
- Project deletion coverage after a stopped task and a reproducer for deletion during execution causing continued automation and foreign-key errors.
- SSH access-key rotation coverage using isolated servers with distinct authorized keys.
- Browser-based OIDC discovery, callback, session, return-path, and external-user provisioning coverage through a pinned local Dex provider.
- OIDC repeat-login, logout, local-account collision, and unavailable-provider coverage.
- Pinned OpenLDAP LDAPS profile covering bind/search, provisioning, repeat login, logout, invalid credentials, and local-account collision.
- Dynamic one-off runner profile covering webhook start, task execution, finish callback, and the runner process lifecycle.
- Reproducer and source-level analysis for the `v2.19.8` defect where a successful one-off runner never exits.
- PostgreSQL/Dex OIDC profile behind pinned NGINX with TLS termination and a non-root `/semaphore` public URL.
- Explicit OIDC session-cookie checks for `HttpOnly`, HTTPS-dependent `Secure`, and path attributes.
- PostgreSQL encryption-keyring rotation coverage for hot reload, mixed-key reads, `vault check`, backup/rekey, retired-key removal, and post-rekey task execution.
- TOTP self-enrollment, login challenge, invalid passcode, recovery, and recovery-code rotation coverage.
- TOTP secret, passcode, and recovery-code redaction in both HTTP attachments and raw Allure step parameters.
- Browser TOTP enrollment through Security settings, QR rendering, challenge, invalid passcode, and recovery-form coverage with sensitive failure artifacts suppressed.
- Core browser smoke for password login, launching an API-provisioned executable template, and client-side project-name validation without a create request.
- Browser regression for #2293 covering Variable Group secret-name update payload, persisted UI/API state, preserved value execution, and plaintext protection.
- Variable Group API coverage for mixed JSON/ENV/secret values, secret rename persistence, task execution, masking, and empty-name validation.
- Survey-variable and launch-time override coverage for enum/int/string/env/secret values, template/task arguments, Ansible params, persistence, execution, and secret masking.
- Reproducer and upstream fix trace for the `v2.19.8` backend gap that accepts enum defaults outside their allowed survey values.
- Project queue coverage proving `max_parallel_tasks` admission at limits one and two with a parallel-capable template.
- Persistent runner routing coverage for exact tags, `used_runner_id`, capacity re-queueing, active-state recovery through a fresh task, and unmatched tags.
- Reproducer and source-level boundary for tasks failing instead of waiting when no matching active runner is available.
- Persistent-runner canary and upstream fix trace for survey secrets being lost during remote dispatch on `v2.19.8`.
- Webhook integration coverage for token authentication, project-alias matcher routing, body/header extraction, task linkage, and ignored invalid requests.
- Project backup/restore round-trip coverage for resource relinking, omitted task history and authentication secrets, and post-restore task execution.
- Documented Pro subscription boundaries for Workflows and external Secret Storage management in the Community image.
- Reproducer and source-level analysis for project restore accepting duplicate resource names because of an off-by-one validation boundary.
- GitHub Actions pull-request gate with framework checks and the SQLite core profile.
- Daily PostgreSQL, MySQL, MariaDB, persistent-runner, SSH, OIDC, LDAPS, TOTP, and encryption-rotation configuration matrix.
- Weekly and manually triggered SQLite/PostgreSQL/MySQL/MariaDB release-upgrade verification.
- CI artifacts containing JUnit, HTML, Allure, and failure diagnostics.
- Downloadable HTML site with a separate Allure report for every executed profile.

### Changed

- Fixture paths are relative to `test-environment/fixtures`: `fixture-init` places the folder contents at the root of the fixtures Git repository, so records use `ansible/smoke.yml` instead of `test-environment/fixtures/ansible/smoke.yml`.
- Revalidated schedule, persistent-runner, and dynamic one-off runner defects against Semaphore
  `v2.19.12` and updated their current-stable evidence and next actions.

## [0.1.0]

### Added

- Bookwright-based Java 21 API automation foundation for Semaphore UI.
- Managed Docker Compose profiles for SQLite, PostgreSQL, MySQL, MariaDB, and a persistent remote runner.
- Critical workflow, RBAC, secrets, Git, schedules, task lifecycle, and configuration coverage.
- Two-phase release-upgrade profiles for SQLite and PostgreSQL.
