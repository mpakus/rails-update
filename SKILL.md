---
name: rails-update
license: MIT
metadata:
  version: '1.3.0'
  author: 'Renat "MpaK" Ibragimov'
  author_url: https://aomega.co
description: >-
  Use when planning, implementing or auditing Ruby or Ruby on Rails upgrades,
  including multi-major jumps, security patches, dependency conflicts, removed
  APIs, hidden runtime regressions, data preservation, test and container parity,
  mixed-version deployments and rollback readiness. Applies to Ruby-only apps
  and existing Rails stacks.
---

# Rails update

Upgrade the application's runtime while preserving its observable behavior and
stored data. Find gaps through source tracing, transition-specific upstream
changes, and executable checks. A clean boot or an empty search cannot establish
that every hidden issue has been found.

## Establish the requested outcome

- **Analyze/plan:** inspect and produce a prioritized upgrade plan; do not edit
  application code or resolve a new lockfile.
- **Implement/fix:** make the smallest necessary compatibility changes and run
  their checks. A request to perform the upgrade already authorizes this work.
- **Audit an existing upgrade:** compare the specified revisions and test the
  changed behavior; fix findings only when that is also requested.

Honor the requested Ruby/Rails targets. If the user asks for the latest supported
versions, verify current official releases, support policy, and gem requirements.
Do not use a version from this skill or a previous application as the target.
An upgrade request alone does not authorize production mutations, publication,
credential rotation, destructive maintenance, or an architectural replacement.

## 1. Establish the actual baseline

Read repository instructions and architecture, database, testing, and operations
documents relevant to the change. Preserve existing work. Record the checkout,
branch, HEAD, requested SHA, dirty files, and the comparison base. Inspect exact
commits with `git show`; do not switch another person's checkout just to read it.
Verify ancestry before attributing an earlier fix to a requested snapshot. A
commit subject, branch name, or old audit does not establish the runtime.

For a repeated audit, distinguish the original upgrade tip, the current release
or integration tip, and the working checkout. Inspect follow-up fixes as well as
the original upgrade diff. Squashed/rebased copies may not share ancestry;
compare their relevant file contents before calling a fix missing or merged.
Verify that previously tested fixes survived integration; retained upgrade notes
can describe code that a later merge or cherry-pick replaced.

Use [scripts/runtime_snapshot.rb](scripts/runtime_snapshot.rb) when a reusable
JSON baseline would help. Run it with plain Ruby, not `bundle exec` or Rails
runner. It reads declared metadata without evaluating the Gemfile or booting Rails;
it does not prove the application, container or workers use that runtime.

Build a compact baseline with:

- Declared **and running** Ruby, Rails, Bundler, framework defaults and explicit
  overrides; gem lock platforms, Git dependency revisions and production groups.
- Runtime files, version-manager configuration, containers including every stage,
  CI jobs, workers, schedulers, Node/package locks, database adapter and server.
- Authentication, tenant boundaries, sessions, caches, stored serialization,
  attachments, jobs, report generators, assets, external binaries and integrations.
- Baseline focused/full tests, production-like boot, route/API behavior, schema
  structure and known warnings. Inspect test boot and seed scripts before running
  them; use an isolated test database and sandboxed external services.

For Ruby-only applications, substitute the gemspec, executable entrypoints, public
API, supported Ruby matrix, packaging and existing test task. Mark Rails-only
checks inapplicable with evidence; do not add Rails structure.

## 2. Choose testable checkpoints

For a security patch or advisory-driven update, read
[security patches](references/security-patches.md) before resolving dependencies.
It covers advisory applicability, coupled dependencies, runtime pins and native
policy checks even when the Ruby/Rails minor series stays unchanged.

For upgrades spanning multiple Rails major versions, a direct target request, or
an audit of a large combined upgrade commit, first read
[multi-major upgrades](references/multi-major.md). Distinguish committed endpoints,
locally tested checkpoints and deployed versions; one Git diff does not prove
that intermediate versions were never exercised.

Use the [Rails upgrade guide](https://guides.rubyonrails.org/upgrading_ruby_on_rails.html)
and release notes for **each crossed version**. Prefer one Rails minor series per
checkpoint, at a compatible patch release, with a separate Ruby checkpoint when
the support ranges permit. Choose a Ruby bridge from the actual intersection of
Rails, Bundler, native gems and deployment support; never hardcode a bridge.
Before the next hop, test the current series' compatible patch and resolve its
deprecations on the exercised paths. Keep warning output and the command's exit
status; do not silence warnings globally or treat an empty log as coverage.
If the requested or existing upgrade goes directly to the target, review every
crossed transition and record unexecuted checkpoints honestly. Do not force
intermediate production deployments or invent historical test passes.

Keep the existing `config.load_defaults` and deliberate overrides during the
version change where supported; record required compatibility exceptions.
New defaults, cache/cookie formats, queue/storage replacements, and business
behavior need their own tested changes. When these settings or mixed-version
processes are involved, read [framework defaults and shared formats](references/framework-defaults.md).
Do not introduce a new application stack merely because a generator recommends it.
Old defaults do not restore removed APIs, classic autoloading or old gem behavior.

Update only the named gems needed for the checkpoint. Review transitive changes,
licenses and native platform resolution. Prefer a compatible maintained release,
then an existing local pattern or native API, before a narrowly scoped patch.
Inspect `app:update` output in a disposable copy or supported preview mode;
merge individual required changes instead of overwriting configuration.

Do not downgrade an already upgraded application just to reconstruct historical
checkpoints. Audit its final state and use an isolated baseline when comparison
is needed. Old test results remain historical evidence.

## 3. Search for the gaps that boot misses

Use the [compatibility catalog](references/compatibility.md). Read its section
index first, then the sections matching the detected stack and version crossing.
For every applicable area, record a concrete check or why it cannot yet run.
For any transition crossing Ruby 4.0, also read [Ruby 4 checks and regression specs](references/ruby-4.md),
including the opt-in gem requirement checker and changed library contracts.
For apps with forms or nested records, read [form persistence checks](references/forms.md).
Verify the rendered payload and reloaded data as well as the response.
For queued mail, workers, scheduled exports or provider integrations, read
[jobs and retries](references/queued-jobs.md). Test retained payloads, decisions
after failure and the effect of a second attempt.
Search the whole mechanism, including controllers, concerns, helpers, components,
templates, services, jobs, tasks, engines, initializers and tests. Use repository
search or `rg`; use a reference index only if it is available and relevant.

For each candidate:

1. Read the callee, every caller and the target-version implementation or official
   API. Search hits are leads, not confirmed defects.
2. Trace the actual user path through authorization, parameters, persistence,
   response rendering and any queued work or external tool.
3. Reproduce on synthetic or sanitized data. Add the smallest regression check
   that observes behavior, not just a mock of the replacement API.
4. Fix the shared cause, then check sibling paths: create/update, HTML/JS/JSON,
   synchronous/queued reports, admin/ordinary user, and every supported variant.
   Record those entrypoints and their checks before editing; a regression spec
   for one service does not cover the controllers and jobs that dispatch to it.
5. Search again and classify remaining matches. Do not hide the error by removing
   a validation, broadening permissions, disabling an integration, stubbing the
   failing path, or deleting its test.

Keep a small finding ledger in the existing upgrade document (or create one if
needed): `location | symptom/trigger | baseline or regression | cause | fix |
verification | remaining gate`. Distinguish confirmed failures, source-confirmed
risks, hypotheses, pre-existing debt, and unavailable evidence. Continue safe,
independent work when one external gate is blocked.
For a multi-major upgrade, adapt the [upgrade record template](references/upgrade-record.md)
to preserve the transition, dependency and evidence decisions in one document.

## 4. Preserve the persisted contracts

Read [verification and release gates](references/verification.md) before database,
job, authentication, or deployment checks. Never run destructive seeds, cleanup
jobs, schema loads or database resets against an existing working database as a
diagnostic. Inspect initializer side effects before even a Rails runner or route
command: boot may register jobs or contact external services.

Do not edit applied migrations or hand-edit generated schema dumps. Distinguish
schema/annotation representation changes from structural changes. If a data
change is necessary, use an additive, reversible, scoped migration with a separate
backfill and fidelity checks. Unknown ownership is not permission to reassign or
delete data. Existing retention rules are business contracts, not upgrade repairs.

Exercise old persisted enum values, YAML/JSON, audit history, job payloads, signed
data and attachment metadata through their application readers. For rolling or
parallel deployments, database moves or rollback to a previous build, use the
[rollout rehearsal](references/rollout-rehearsal.md). Identify who can still
write, which version can recover pending work and when switchback becomes unsafe.
Keep sensitive fixtures, tokens, keys and dumps out of source and evidence.
Report discovered secrets by path only.

## 5. Verify and report the actual result

Apply the relevant matrix in [verification.md](references/verification.md).
Run focused checks first, then the full suite for an upgrade. Use the same coverage,
test-distribution, dependency groups and compiled assets as CI. A Ruby patch,
lockfile, base-image or late source change invalidates affected earlier evidence.
Reproduce a failing shard's file set and load order as well as the full suite;
global test state can hide failures when more files load. Verify supported
database modes, deployed environment configs and fresh deployment processes
separately from the default test environment.
Inspect individual CI jobs on the tested SHA and review pending examples for
untested behavior. Run the same failing case on the baseline and candidate with
matching fixtures, flags and order when possible. Report pre-existing defects
separately and leave attribution open when the baseline cannot be exercised.
Keep unrelated business-rule changes out of compatibility repairs.

For repeatable local evidence, use [scripts/verify_upgrade.rb](scripts/verify_upgrade.rb)
with explicitly selected, reviewed commands, then [scripts/upgrade_report.rb](scripts/upgrade_report.rb)
to summarize the baseline and results. Follow the [helper instructions](references/verification.md#ruby-helpers).
No command checks are selected automatically; a generated report is not release approval.

Deliver the requested changes and a concise report containing:

- Exact revision/runtime/defaults reached and compatibility fixes made.
- Focused tests, full suite, lint, security scans, boot/routes, assets, browser/API,
  jobs, native container and database fidelity results **separately**.
- Each remaining failure or unverified gate, its impact and the next concrete
  action. Report tool unavailability as blocked, not passed.
- Release/rollback readiness and documentation changes. Deployment readiness
  requires current evidence for every required gate; never claim zero hidden gaps.

Use the project's existing tools and test framework. Shell examples in the
references use ordinary commands; honor local wrappers such as RTK when required.
This skill requires no particular editor, connector, index server, or agent API.
