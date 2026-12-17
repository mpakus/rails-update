# Changelog

## Unreleased

## 1.3.0 — 2026-12-17

### Added

- A deployment and rollback rehearsal for overlapping releases, audit history,
  signed attachments, cache invalidation and database copies. The upgrade record
  now captures both read directions and the last safe point to switch back.
- Form checks for pages opened before deployment, ordered checkbox values,
  nested record identity, AJAX notices, redirects and session polling.
- Worker checks for changed exception messages, repeated calls in one process,
  ambiguous provider responses, CSV imports, failed batches and cron exit codes.
  The handover covers shared Redis lists and locks alongside isolated job queues.
- Failure probes for missing indexes, delayed migrations, decimal rounding,
  cross-database callbacks, encrypted fields and attachment replacement.

### Clarified

- Compare the same failing cases on both runtimes before attributing a defect
  to the upgrade. Record local checks and provider confirmation separately.
  Helper CLIs and evidence formats are unchanged.

## 1.2.0 — 2026-11-09

### Added

- Security-patch workflow covering the complete advisory release, effective
  exposure, patched version floors, coupled gems and per-platform lockfiles.
- Active Storage checks for ImageMagick policy enforcement, filename/content-type
  handling, custom framework overrides and deployment-specific remediation.
- Ruby patch pin inventory, installer/build-index diagnosis and precise attribution
  of regex fixes to their first patched release.
- Fresh-bundle tooling fixtures and native-interpreter checks when tests change
  `HOME`, so local gem caches and version-manager shims cannot hide CI failures.
- Framework-defaults decision ledger, staged activation, cookie rotation and
  cache reader/writer checks for deployment overlap and rollback.
- Regression guidance for attribute aliases, HTTP media types and button verbs,
  request exception handling, configured job adapters and test preparation hooks.

### Clarified

- Preserve existing settings only where supported by the target. Historical
  cache format recipes must be checked against the selected Rails implementation.
- Security patch installation, regression evidence, host policy verification and
  incident remediation are separate outcomes. Helper CLIs and formats are unchanged.

## 1.1.0 — 2026-10-23

### Added

- Old-runtime queued-job fixtures, legacy mail readers, keyword/positional-hash
  compatibility, retry checks and explicit drain/rollback criteria.
- Bundler settings across deployment processes and checks for every deployed
  environment, database mode, pool, migration path and ledger.
- Deferred attribute-type preservation, raw-value checks on unrelated writes,
  missing-column diagnosis and historical encryption fixtures.
- Active Storage controller, callback, transformation, schema and old-writer
  compatibility checks; template-buffer and complete-mail rendering checks.
- DatabaseCleaner worker-visibility diagnosis and failing-shard reproduction,
  including verification that earlier fixes survive later branch integration.
- Narrow dependency-bound patches with provenance and asset parity, Ruby 4
  duplicate-key guards, Bundler version output and warning attribution.

### Clarified

- Error insertion, association requiredness and uniqueness behavior must be
  verified against effective configuration and the actual adapter.
- Local repairs, integrated code, historical CI and release acceptance remain
  separate evidence. Helper CLIs and evidence formats are unchanged.

## 1.0.0 — 2026-10-21

First versioned release of the existing skill; earlier publications followed
`main` without version tags.

### Added

- Multi-major Rails upgrade guidance covering Rails 5.2 through 8.1, including
  direct-target audits and the difference between Git, test and deployment history.
- An upgrade record template for checkpoint evidence, dependency decisions,
  follow-up fixes and rollout/rollback gates.
- Worker/scheduler launcher checks and explicit coverage of all Ruby boundaries
  when an older runtime jumps to Ruby 4.
- Devise major-upgrade checks for signing-key lookup and cold first requests.
- Package version metadata and a documented installation pinned to the release.
- Chat invocation and practical planning, implementation, audit and report examples.

### Included from earlier unversioned updates

- Add Ruby 4 compatibility guidance, regression recipes and a frozen-bundle
  checker using semantic Ruby version requirements.
- Record helper-process YJIT/ZJIT state; keep report generation independent of
  the full CGI library removed from Ruby 4's default distribution.
- Add form persistence checks for rendered input names, checkbox clearing,
  nested deletion, callbacks, dates, uploads and tenant boundaries.
- Check coupled Ruby/JavaScript dependency upgrades and individual CI job
  results, including skipped tests on deployment branches.
- Add package-path checks, a Ruby/Linux/macOS CI matrix and release instructions.
- License the skill and helpers under MIT.

The helpers collect selected evidence; they do not certify application upgrades
or run application commands without explicit selection.
