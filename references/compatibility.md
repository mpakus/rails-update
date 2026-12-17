# Compatibility catalog

Use the sections matching the inspected application. These are investigation
patterns, not automatic substitutions. Check the selected gem/Ruby/Rails version
before applying an example. For transitions beyond this catalog, inspect upstream
release notes and local dependency source; extend the finding ledger with the
new mechanism and a behavioral check.

## Section index

| Area | Search for / symptom |
| --- | --- |
| Runtime and dependencies | Runtime disagreement, Bundler configuration lifetime, dependency bounds, missing libraries, native builds |
| [Security patches](security-patches.md) | Advisory applicability, coupled gem minimums, runtime pins, native policy and filename handling |
| Removed APIs and loading | Keyword arguments, enums, autoloading, route fragments, framework monkey patches |
| Persistence and search | Connection pools, deferred attribute types, migration paths, YAML/JSON, association requiredness, SQL |
| Forms and rendering | Error objects, silent validation, [persisted form contracts](forms.md), strong parameters, format negotiation, mixed asset pipelines |
| Jobs, reports and files | [Old jobs, provider retries and cron](queued-jobs.md), Active Storage schema/callbacks, renderer state, binaries |
| Authentication and I18n | First-request authentication, SAML, stored sessions, reloadable translation models |
| Tests and delivery | Coverage boot, DatabaseCleaner/thread visibility, shard load order, seeds, missing gates |
| [Framework defaults and shared formats](framework-defaults.md) | Effective overrides, unsupported old settings, cookie rotation, cache overlap and rollback |
| [Deployment rehearsal](rollout-rehearsal.md) | Parallel releases, old audit readers, signed links, Redis ownership and database switchback |
| [Ruby 3.4 → 4.0](ruby-4.md) | CGI/bundled gems, process APIs, Ractors, HTTP headers, reflection, JIT and rollback specs |

## Runtime and dependencies

**Runtime disagreement.** Compare `.ruby-version`, `.tool-versions`/other runtime
configuration, Gemfile/gemspec, lockfile `RUBY VERSION`/`BUNDLED WITH`/`PLATFORMS`,
all Docker stages, CI, deployment scripts and worker images. Confirm `ruby -v`
and `bundle -v` in the process actually used for checks. A Ruby base image may be
the second `FROM`; a development image may pin a different Bundler. Use a matching
runtime before diagnosing `Bundler::RubyVersionMismatch`. Verify a frozen install
and boot in the production dependency groups, not only a developer bundle.

**Bundler configuration lifetime.** An inline `BUNDLE_PATH`, `BUNDLE_WITHOUT` or
`BUNDLE_DEPLOYMENT` affects only that process and its children. Inspect install,
precompile, migrations, web, workers and cron as separate launches. Persist the
intended settings with `bundle config set --local` in each release, or provide
them consistently through the deployment's managed environment. Check the runtime
user, working directory, `BUNDLE_APP_CONFIG`, recreated release directories and
shared-bundle symlink target. Use a clean disposable gem home and separate
processes for install and execution; globally installed gems can mask missing
configuration. See [Bundler configuration](https://bundler.io/man/bundle-config.1.html).

**Removed default/bundled libraries.** Search `require` and production dependency
paths for libraries such as `csv`, `benchmark`, `logger`, `base64`, `bigdecimal`,
`mutex_m`, `ostruct` and `drb`. Their packaging differs by Ruby version. Add an
explicit gem/require only when the target runtime and a real caller need it.
A required runtime library in the development group still breaks a production
image installed without that group. Prove a clean install and production boot.

**Native and transitive dependencies.** Review `pg`, Nokogiri, FFI, Psych,
ImageMagick, TLS libraries and architecture/platform lock entries. Resolve for
the actual Linux libc/architecture as well as the developer platform. Do not
universally enable `force_ruby_platform`, system libraries, insecure TLS, or an
old gem pin: each changes compatibility or security and needs its own evidence.
ZIP/spreadsheet consumers can constrain Rubyzip; change them together when needed
and test real archives/imports. Refresh advisories; old scan counts are not current.

**Dependencies spanning Ruby and JavaScript.** Trace the reverse dependency before
pinning a vulnerable transitive gem. A compatible fix may require its parent gem
and matching npm plugin, with changes in both lockfiles. For example, Vite Ruby
[checks plugin compatibility](https://vite-ruby.netlify.app/config/#skipcompatibilitycheck)
and offers a [coordinated upgrade command](https://vite-ruby.netlify.app/guide/development#command-line-interface).
Review that command's scope before using it; do not disable the compatibility check
or broadly update unrelated packages. Verify the advisory, dev proxy, JavaScript
tests, production build and served assets with the proxy disabled separately.

**APIs supplied indirectly by gems.** Before removing an integration gem, inspect
the lockfile dependencies that disappear with it and search their callers too.
Replacing a template integration with its core library can also remove a
pagination gem used by an unrelated index action. Prefer the app's existing
pagination API where equivalent; verify page boundaries, totals, ordering and
unpaginated exports. Check removed Railties/engines for helpers and vendor asset
paths. Absence of that integration's templates does not prove removal is safe.

**A stale upper bound is not proof of broken runtime behavior.** If no suitable
maintained release exists, a narrowly scoped vendored copy can preserve behavior.
Record the upstream version/revision, license, exact patch, tested upper bound
and removal condition. Test the affected behavior before widening a requirement;
do not silently edit installed gems or claim compatibility with the next Rails
series. An asset-wrapper gem can change browser behavior even at a patch release:
compare its shipped JS/CSS/translations by hash when only a dependency bound
needs changing, then retain the browser acceptance gate.

**Developer tools also cross the boundary.** Inspect RuboCop's supported Ruby
parser/`TargetRubyVersion`, plugin configuration, RSpec/RSwag, Brakeman,
Bundler Audit and database task hooks. An obsolete `annotate` dependency may call
removed `File.exists?` during a migration even when the app boots. Replace/remove
the hook only after finding its callers; verify the replacement task and review
generated annotations separately. Never suppress a tool failure and label it clean.

## Removed APIs and loading

When several major versions are crossed together, use the
[transition inventory](multi-major.md#review-the-crossed-boundaries) to avoid
checking only the final release's removals. Old framework defaults do not restore
removed APIs or dependency behavior.

Start with a targeted source search, using only directories present in the app:

```sh
rg -n -o 'update_attributes!?|File\.exists\?|Dir\.exists\?|URI\.(encode|escape)|\.to_s\(:|\.parent\b|Preloader\.new|Zip::Zip' app config lib
rg -n -o 'enum[[:space:]]+[A-Za-z_]+:|serialize[[:space:]]|meta_params|ruby2_keywords' app lib
rg -n -o 'connection_config|decorate_attribute_type|SchemaMigration|url_expires_in|ActionMailer::(Parameterized::)?DeliveryJob' app config lib spec
```

Exit 1 from `rg` means no matches; exit 2 is a search error. These examples neither
parse Ruby nor cover dynamic calls. Read callers, alternate syntax and wrappers.
The `-o` output avoids dumping whole source lines that might contain credentials.

| Candidate | Conditional repair | Proof |
| --- | --- | --- |
| Positional options hash reaches a keyword-only initializer/serializer | Forward `**options` only if the callee expects keywords; preserve positional hashes and normalize keys only when its API requires it | Real endpoint with pagination, metadata, empty results and nested serialization; examine all resource constructors |
| `update_attributes` / bang variant removed | Use `update` / `update!`, preserving callbacks, validations and return/exception behavior | Successful and invalid writes, including imports/tasks |
| `File.exists?` / `Dir.exists?` removed | Use `exist?` in owned source or update the offending dependency | Exercise the task that reaches it, not just Rails boot |
| `URI.encode` / `escape` removed | Encode a query value, path segment or complete URL with the appropriate API; they are different contracts | Spaces, Unicode, slashes, `+`, `&`, filename/header behavior |
| Formatted `to_s(:format)` removed | Use the applicable `to_fs(:format)` API without changing date/time-zone output | Existing report/audit text including nil and DST boundaries |
| Namespace `.parent` removed | Use supported `module_parent` where namespace lookup is intended | Nested controller/component behavior |
| Preloader constructor changed | On versions with this API, `ActiveRecord::Associations::Preloader.new(records: records, associations: associations).call` | Same associations and query behavior in the report using them |
| Old enum keyword form | Convert to `enum :status, mapping, prefix: true` where required; preserve stored mapping, defaults, predicates and scopes | Reload old integer/string values; API/form output and named scopes |
| Enum used only as a lookup with no backing attribute | Inspect schema and all generated-method callers; use a frozen mapping only if there was no persisted enum contract | Existing select options and every caller; do not invent a column to silence boot |
| `Zip::ZipOutputStream`/obsolete adapter | Use the supported Rubyzip API and remove a shim only after checking all callers | Parse the produced archive, assert names/content/encoding and attachment type |

**Configuration APIs.** Check deprecations in every environment, not just test.
For example, a removed `ActiveStorage::Service.url_expires_in=` call can survive
in production/staging configs after development is fixed. Use the target's
`config.active_storage.service_urls_expire_in` while preserving the intended TTL
([Rails configuration](https://guides.rubyonrails.org/configuring.html#config-active-storage-service-urls-expire-in)).
Evaluate each supported environment with isolated dependencies; configuration
evaluation is an early check, not proof of full boot or a real storage request.
Version-dependent changes include mailer `preview_path` to `preview_paths`, RSpec
`fixture_path` to `fixture_paths`, and RSwag `swagger_*` to `openapi_*` settings and
metadata. Update related tasks and consumers together, preserving docs routes,
schemas and authentication. Verify mail previews, fixture discovery, generated
OpenAPI and its served UI/JSON. Check logger load order, structured logging and
request logging: a booting process must still emit usable, redacted diagnostics.

**Zeitwerk and early loading.** Search acronyms, mismatched file constants,
`autoload_paths`, manual `require`, `class_eval`, initializers and empty files
under autoload roots. Check helper/config classes loaded before initializers.
Register needed inflections before the first consumer; give reloadable classes
their expected file and namespace. Use `to_prepare` for reloadable setup where
appropriate; require only truly early/non-reloadable code. Do not eagerly require
the whole application to mask a naming error. Test cold boot, eager load, reload,
and the first HTTP request in a fresh process.

**Routes and framework patches.** Inspect custom `Routing::Mapper#draw`, singular
resources declaring unsupported REST actions, malformed `only:` lists, and
duplicate paths. Prefer the supported native mechanism; compare route names,
verbs, paths and authorization before/after. Remove a patch only when the target
framework handles its actual use case. Apply the same review to database-drop,
Database Cleaner, logger, MIME registry and other internal patches. Never expose
a previously protected engine/docs/queue console to make routing pass.
For mounted Rack/Sinatra tools, check the engine's own host authorization too.
Request specs must use an intended allowed host; verify rejection separately
instead of disabling the host allowlist to fix a test-only default-host failure.

## Persistence and search

**Connection configuration and deferred types.** Replace removed
`connection_config` reads with the selected version's
`connection_db_config.configuration_hash`, making a new hash for overrides.
Preserve the owning model, role, schema search path and separate pools, including
when two pools use one database. Check alternate adapter/mode branches and test
helpers; success in the default mode does not exercise the alternate boot path.

For custom schema-dependent types, preserve deferred application. Rails 8.1's
internal `decorate_attributes(names) { |name, type| ... }` can replace an old
`decorate_attribute_type` hook when a supported public attribute declaration
cannot preserve the contract. Verify the installed implementation and pin its
regression checks; it is an undocumented API, not a universal replacement.
Test native booleans and integer-backed flags separately, including 0, 1, other
stored integers and NULL. Reload, perform an unrelated write, and compare raw
stored values before explicitly writing true/false. Include dirty tracking,
query scopes, zero-date/sentinel decoding and ordinary dates where used. Eager
schema reads or unconditional boolean casting can corrupt imported states.

**Migration discovery and generated attributes.** An undefined model predicate
delegated through a decorator can mean a missing database column. Inspect the
resolved connection, schema and migration ledger before adding a fallback method.
Native `db:migrate` only visits configured migration paths; a successful command
does not prove that a separate legacy directory ran. On a disposable upgrade
fixture missing the expected column, assert both the physical schema change and
the version recorded in the intended ledger. Custom migration code using
`ActiveRecord::SchemaMigration` as an Active Record model must be checked against
the target's pool-bound migration APIs; old calls such as class-level
`reset_column_information` no longer apply. Preserve historical versions and
schema ownership instead of reseeding a ledger to make a status check pass.

**Serialization.** Search `serialize`, `YAML.load`, `YAML.parse(...).to_ruby`,
`unsafe_load`, Psych aliases, `Marshal`, serialized job handlers and audit values.
For APIs requiring keyword options, use an explicit `coder:` without silently
changing the storage format. Preserve existing JSON/YAML null, empty, date/time,
symbol and nested collection behavior. Round-trip existing serialized fixtures
and new writes; a schema load cannot detect this regression.

Remove global `YAML.load = unsafe_load` behavior. Prefer a narrowly scoped safe
loader with only the classes/aliases the stored format requires. A legacy job
backend may require its own trusted object deserializer: document the storage
trust boundary and use its maintained implementation. Never apply unsafe loading
to a request, upload or other untrusted input; do not copy an isolated historical
`unsafe_load` fix to every YAML reader. Do not use `eval` to read Ruby-looking
history strings. A narrow parser must preserve unknown text, handle malformed
input and escape user content when displaying it.

For trusted configuration using YAML anchors, opt in locally with
`YAML.safe_load_file(path, aliases: true)`; aliases and permitted object classes
are separate decisions. For encryption-library changes, generate a synthetic
ciphertext fixture with the old library and fixed test-only keys, then decrypt
under the new library. A new-library round trip misses legacy unreadability;
never regenerate the old fixture with the new implementation.

If a destroy callback reads encrypted fields, destroy a synthetic record by ID
without reading its decrypted value first. A lazy accessor can fail on a frozen
record and a rescued exception can hide skipped cleanup. Observe the expected
request at the test transport and check the failure path.

**Associations.** Inspect actual foreign keys, `class_name`, `inverse_of`, touch,
nested attributes, validation conditions and `belongs_to_required_by_default`.
Preserve the application's requiredness, including draft and conditional states.
Uniqueness, formatting, a database FK and nullability do not establish a model
presence validation. Do not add `optional: true` or presence validation globally.
A namespaced association may need an explicit class instead of a data repair.
Prove both valid/invalid transitions, parent touching and tenant ownership.
Read the effective setting after defaults and overrides: a Rails upgrade does not
necessarily make every existing `belongs_to` required. Preserve intentional
optional associations and separately verify uniqueness case sensitivity with
the real adapter/collation; changed validator defaults can alter legacy behavior.

**Attribute aliases.** In [Rails 7.2](https://guides.rubyonrails.org/upgrading_ruby_on_rails.html#alias-attribute-now-bypasses-custom-methods-on-the-original-attribute),
`alias_attribute` bypasses custom methods on the original attribute. Inspect
aliases whose original reader/writer normalizes, masks or transforms values.
Test both names, writes followed by reload, and real serializer/form consumers.
A method alias or delegation may preserve custom behavior, but does not replace
the [attribute alias's query support](https://api.rubyonrails.org/classes/ActiveRecord/AttributeMethods/ClassMethods.html#method-i-alias_attribute).
Check alias-based queries, predicates and dirty tracking before choosing a repair;
do not mass-replace attribute aliases with `alias_method`.

**Ransack and SQL sorting.** Inspect all searchable/sortable models, associations,
custom ransackers and `auth_object` usage. Derive explicit allowlists from real
forms/API filters and existing role rules. A base-class return of
`authorizable_ransackable_attributes`, all columns or all associations bypasses
the intended review; it is not a universal fix. Test allowed and disallowed fields,
sensitive attributes, association traversal and cross-tenant queries.

`Arel.sql` marks SQL trusted; it does not sanitize it. Wrap only reviewed static
expressions, or construct from an explicit column/direction allowlist with correct
quoting/binds. Verify joined-table ambiguity, null/blank placement, numeric versus
lexical order, `DISTINCT`/pagination and stable tie ordering. Do not delete a sorting
test or merely fall back to ID order if sorting is a supported user feature.

**Joined bulk writes.** Search `update_all`, `delete_all` and the scopes feeding
them, especially scheduled status/retention tasks. A successful SELECT does not
prove the generated mutation SQL works. Rails changed joined UPDATE generation
for PostgreSQL/SQLite ([upstream change](https://github.com/rails/rails/commit/a6bc4b2c138d2ff44f3a56492453af2dee78a954));
reproduce with the target adapter and actual relation shape, including limits or
outer joins when used. Qualify ambiguous predicates with their intended table
using nested hashes or reviewed SQL. On disposable data, execute the real write
and assert exact affected IDs and unchanged excluded/other-tenant rows. Do not
drop a join, tenant filter or condition just to make the statement execute.

**Tenant boundaries.** Follow every record selector through requests, exports,
jobs, nested attributes and autocomplete. Resolve submitted IDs through the active
tenant/authorized parent. Permission checks alone do not scope a global `find`.
Include inactive, soft-deleted and indirect ownership cases; assert both denial
and absence of side effects for a second tenant. Do not automatically retrofit a
different tenancy architecture during a runtime upgrade.

## Forms and rendering

**HTTP types and button verbs.** Audit equality checks against request/response
`content_type`: parameters such as charset can be part of the header. Use
[`request.media_type`](https://api.rubyonrails.org/classes/ActionDispatch/Request.html#method-i-media_type)
or [`response.media_type`](https://api.rubyonrails.org/classes/ActionDispatch/Response.html#method-i-media_type)
when only the MIME type is intended; retain full-header assertions where charset
or parameters are contractual. Exercise JSON, multipart and download consumers.
For [`button_to`](https://api.rubyonrails.org/classes/ActionView/Helpers/UrlHelper.html#method-i-button_to)
with a model URL, inspect the inferred verb for persisted and new records. Specify
`method:` for a custom action when required by its route; test the rendered form's
action/hidden method and actual request instead of changing routes to fit the helper.

**Error objects.** Replace `errors[:field] << message` with
`errors.add(:field, message)`: mutating the returned messages array may leave the
record valid. Assert rejection, persisted state and rendered messages, not just
an in-memory error string. Modern `ActiveModel::Errors#each` yields error objects
rather than field-name/message pairs. Inspect every consumer, including JS ERB, helpers
and components. Use `error.attribute` and `error.message`, or
`errors.attribute_names` when only fields are needed. Never use `error.to_s` as a
DOM selector or pass the error object into `errors[error]`.

Preserve the actual nested-field selector convention (`.` to `_`, suffix, etc.);
there is no universal selector transformation. Cover invalid create **and** update,
base/nested errors, visible messages and focus/field highlighting. Enable
`render_views` in controller specs that assert response bodies. In a browser,
prove the rendered JavaScript executes: a 200 response can still show no feedback.

**Strong parameters and form state.** Submit the complete real form, including
checkbox fallbacks, multiparameter times, arrays, conditional fields and nested
attributes. Separate UI-only navigation fields from model attributes; account for
multiple parameter readers rather than blanket-permitting everything. Use exact
allowlists and server-derived user/tenant/facility scope. Inspect generated names
and IDs before removing a field: JavaScript may depend on its ID. Verify the saved
record and invalid response with unpermitted parameters raised in focused tests.
Use the [form persistence matrix](forms.md) for omitted versus empty values,
checkbox clearing, nested destruction, callback persistence, uploads and dates.

**Template and format resolution.** Replace inappropriate handler-suffixed logical
names (`partial.html.slim`, `layout.html.erb`) with logical names and explicit
`formats:` where necessary. Distinguish logical templates from real filesystem
files. A PDF request using an HTML partial needs explicit HTML lookup; a shared
layout must be available in the requested format. Check HTML/JS/JSON/PDF/XLSX and
notification branches that otherwise implicitly render a missing template.

Compile ERB/Slim using the installed engine, then render representative paths.
Check ternaries, parentheses, whitespace-sensitive helper calls, invalid table
markup, escaping and nested controls. Compilation alone misses missing helpers,
template lookup, wrong instance variables and broken JavaScript.

When a template engine changes output-buffer or helper APIs, test capture,
fragment caching, escaping and the resulting HTML structure. Haml helper calls
may need Rails tag/capture helpers. A renderer returning an output-buffer object
may need conversion at an external string-only adapter boundary. Check mail body
and layout separately; rendering a complete email body again as its own layout
can duplicate content. Preserve the original DOM and text using parsed fixtures.

**Asset compilation.** Check explicit Sprockets manifests, gem vendor asset paths,
and extensions needed for preprocessing, such as `.js.erb`. A newer dependency's
JavaScript may exceed the old minifier's syntax support; verify supported options
(for example Uglifier's harmony mode where applicable) before changing pipelines.
Test production compilation and the actual served asset, including error states
and PDF consumers. Do not treat a source-map warning as a failed build or suppress
a real compiler error because the development page loads.

When Sprockets and a bundler both publish `application.js`, inspect which source
the logical name resolves to. Give colliding entrypoints distinct names and update
manifests, normal/PDF layouts, standalone reports and engine consumers together.
Assert that the compiled asset contains the expected library and that a real
widget works with the dev proxy disabled; precompile success alone misses this.

**UJS/Turbo and rejected JavaScript responses.** For mixed legacy frontends, test
remote forms, method/confirm links, redirects, navigation/back and reconnecting
widgets; assert one intended write per action. Inspect duplicate event handlers
before changing frameworks. Exercise CSRF/cross-origin rejection as well as valid
XHR. If rejection happens after rendering, a rescue must discard the rendered
body and preserve the intended error status without triggering a second render.
Do not disable forgery protection to make the response test pass.

**Helpers and legacy widgets.** If a helper patches removed Action View internals
(for example country selection), first try a native form control with the existing
data/options helper. Preserve selected stored value, blank/default rules, name,
ID, classes and accessibility. Check both admin and ordinary forms. ViewComponent
may require `helpers.some_helper` instead of implicit helper inclusion; verify the
rendered markup and behavior rather than asserting an exact formatting string.

## Jobs, reports and files

For serialized mail, changed signatures, provider errors or long-running workers,
follow [queued-job compatibility](queued-jobs.md). Check retry decisions and
consecutive calls in the same process before attributing failures to the queue.

**Standalone rendering.** Trace request → parameter builder → dispatcher → job →
query → renderer → native tool → storage → authorized download. Background work
does not inherit `current_user`, request params or controller instance variables.
Pass authorized filters and stable identifiers, and re-establish the required
context inside the job without trusting client-supplied scope.

Prefer the supported application controller renderer over manual construction of
Action View internals. `locals: { :@results => data }` does not assign `@results`;
use `assigns: { results: data }` when the template reads that instance variable.
Retain actual locals, helper access, locale, host/protocol, layout and format;
spreadsheet templates generally must not receive an HTML layout. Fix every branch
of the job. A renderer-only test misses dispatcher/constant-lookup and queue bugs.

**PDF and external tools.** A successful binary `--version` is insufficient. In the
final image and actual architecture, render a representative PDF with fonts,
local assets, page headers/footers and the options the app uses. Parse its bytes,
check pages/text, and visually inspect layout. Check patched-Qt requirements,
OpenSSL ABI, glibc/musl, permissions and ARM/x86 mismatches. Do not add obsolete
crypto libraries or change rendering engines merely to make the command start.

**Uploads, archives and spreadsheets.** Preserve attachment API, metadata, storage
keys, styles, content type and existing URLs across a compatible gem replacement.
Exercise old-file download and new upload/processing in isolated storage. Image
codecs may be separately packaged (JPEG/WebP/HEIC); test real decoding, not just
ImageMagick presence. Flush/rewind temporary files before another reader uses
them, supply a required suffix, close/unlink them safely, and validate remote
responses before treating bytes as an archive. Parse XLS/XLSX/ZIP output and check
representative totals, dates and empty datasets; an HTTP 200 is insufficient.

**Active Storage across Rails generations.** Inventory app-side shadows of engine
controllers and transformer patches against the target engine. Preserve upload
authorization, CSRF behavior, mounted paths and inline/attachment disposition.
Test denied users create neither blob rows nor upload URLs. Exercise actual
upload completion before transformations: an application callback can precede
Active Storage's upload-after-commit callback even though the record exists.
Check old signed transformation payloads, any `combine_options` compatibility,
format-dependent variant keys and animated GIF frames. Variant regeneration is
different from loss of originals; keep original keys and objects intact.

In isolated storage, attempt to replace a fixture with invalid bytes, then fail
upload and processing separately. Reload the parent, verify the previous file
still downloads and inspect blob rows, stored objects and purge jobs. A database
rollback cannot undo storage writes. For multi-file fields, establish append or
replace semantics and test a second batch, blank submission and repeated direct
upload ID. Check owner timestamps and downstream jobs after analysis finishes.

If the old blob schema lacks `service_name`, map existing objects to their real
configured service(s) before backfilling. Preserve blob/attachment IDs and object
keys; verify old downloads, new writes and migration reversal on disposable data.
A NOT NULL service column without an old-writer-compatible default rejects older
Rails blob inserts. Before using such a migration, stop old web/worker writers or
design and test an expand/backfill/contract rollout. On rollback, restore schema
compatibility before restarting old writers; a reversible column migration alone
does not prove mixed-version writes safe. Review other target storage schema
requirements separately, including optional variant tracking if enabled.

**Workers and schedulers.** Test actual deserialization and execution through the
retained backend, old queued mail/job formats, queue names, retry behavior and
tenant/locale context. Separate build-time initialization from runtime recurring
registration: a build guard must not disable the real scheduler. Verify generated
cron, time zone/DST behavior, runtime user, environment, writable log directories
and a harmless scheduler check-in. A missing redirection directory can prevent
the job command from starting at all.

For retention/batch jobs, use synthetic data with multiple tenant policies,
direct/indirect parents, orphaned or removed types, soft-deleted rows and exact
cutoff boundaries. Prove intended preservation, repeatability and counts. Do not
execute cleanup to validate an upgrade, invent a default retention period, or
change deletion policy to make a compatibility test pass.

## Authentication and I18n

**Authentication starts before the first request.** Test a fresh process with real
middleware and route loading, not only warmed controller tests. Inspect Devise /
Warden strategy registration and any initializer that references application
mailers or mutates gem controllers. Prefer supported hooks or a routed subclass
over loading a controller just to monkey-patch it. Verify failed/successful login,
disabled/unconfirmed accounts, recovery, sign-out and persisted sessions/tokens.
When crossing [Devise 5](https://github.com/heartcombo/devise/blob/main/CHANGELOG.md),
check its changed secret-key lookup: unchanged environment variable names do not
prove the effective signing key stayed the same. Verify old reset/confirmation
tokens and session behavior without logging keys or tokens; do not rotate keys
merely to repair a compatibility failure.
When Rack changes a status symbol, assert the intended numeric response and browser
behavior before updating expectations; don't change behavior to match an alias.

For SAML, verify actual signature trust configuration and rollover certificates,
issuer, audience, recipient/ACS, time validity, replay handling and provisioning.
Test signed success and wrong-signature/issuer/audience/recipient failures through
the routed endpoint. Preserve company/role assignment and password-versus-SSO
policy. A fixture assertion proves local validation only; real IdP smoke remains
separate. Never disable verification or log assertions/credentials as a workaround.

**Database-backed translations.** Inspect backend precedence, explicit coders,
reload hooks, cache invalidation, fallback locales, soft deletion and the configured
translation model. Moving an aliased model into a subclass can change `model_name`,
form parameter roots, table assumptions and CRUD behavior. Verify those contracts,
search and imports. Distinguish single-row `upsert` from batch `upsert_all` and
review conflict targets, validations bypassed and duplicate-data requirements.

**Build without live services.** Asset compilation/schema preparation may run
before translation tables exist. Use the application's deliberate build-only
path when needed; prove a normal runtime still uses database translations and
registers its jobs. Do not broadly rescue every DB error or leave a skip flag in
the deployed environment. Do not replace translation or any external integration
with a silent pass-through value just to make boot/tests pass.

## Tests and delivery

**Tooling fixtures after a dependency patch.** A temporary Gemfile testing the
current application must select its framework version from the application's
lockfile. Keep intentional historical compatibility fixtures pinned separately.
Reproduce with only the locked gems available: a developer's old installed gem
can conceal a fixture that fails on fresh CI. A wrong-key or syntax-error fixture
must reach that failure, not stop earlier at dependency resolution.

If a fixture changes `HOME` or its working directory, version-manager shims may
select a different Ruby. Resolve the intended native executable first, put its
directory ahead of shims for child commands, and assert the child's Ruby version.
Keep the fixture's isolation intact; check other tooling runtimes against CI too.

**Exception handling and test adapters.** When crossing Rails 7.1, review
[`config.action_dispatch.show_exceptions`](https://guides.rubyonrails.org/configuring.html#config-action-dispatch-show-exceptions):
`:none` raises, `:rescuable` renders configured rescue responses, and `:all`
renders all errors. Preserve the intended test contract when replacing legacy
booleans. Test a known missing record and an unexpected application error through
middleware; do not convert a regression into an accepted 500 response to pass a spec.
Send malformed JSON and invalid form encoding as raw bodies with production-like
error rendering. Check the intended status and body, zero writes and error logs.
An exception page that reparses the broken body can mask the original failure.

Rails 7.2 [consistently honors the configured job adapter in tests](https://guides.rubyonrails.org/upgrading_ruby_on_rails.html#all-tests-now-respect-the-active-job-queue-adapter-config).
Inspect the effective adapter for each affected test class. Use `:test` where the
test relies on enqueue assertions, and keep real-backend checks isolated and
explicit. [`perform_enqueued_jobs`](https://api.rubyonrails.org/classes/ActiveJob/TestHelper.html#method-i-perform_enqueued_jobs)
can merely yield its block with a non-test adapter; a passing block does not prove
job execution. Verify the job's observable effect and restore per-test changes.

For Rails 7.1+ Minitest, inspect [`test:prepare` hooks](https://guides.rubyonrails.org/upgrading_ruby_on_rails.html#bin-rails-test-now-runs-test-prepare-task).
Full `bin/rails test` and single-file runs can execute different prerequisites.
Reproduce CI's invocation when diagnosing missing builds or preparation failures.

**Worker and scheduler launchers.** Reproduce the deployed command and Bundler
environment in a disposable environment. A scheduler that loads Active Support
before bundle setup can activate a different installed gem version than web/tests.
Require the application's supported bootstrap before framework libraries; do not
fix this by globally uninstalling gems. For Whenever or similar tools, test
schedule generation without updating crontabs, and inspect generated executable,
environment and working-directory settings. Verify normal worker startup and
recurring registration separately from the build-only boot path.

**Coverage-specific boot crashes.** Read `config/boot.rb` and the real CI harness,
including when coverage starts and when Knapsack or equivalent binds. Reproduce
under those exact options. A Bootsnap/Ruby compilation conflict may need a
compatible Bootsnap release; a documented, narrowly scoped
`BOOTSNAP_COMPILE_CACHE=false` can isolate it where supported. Preserve coverage
and add a removal condition for a temporary workaround. Do not assume every
Bootsnap failure has this cause or apply an old version threshold blindly. After
updating the dependency, rerun the original failing harness without the workaround
in isolation before deciding whether it still belongs in CI.

**Order-dependent failures.** Inspect examples mutating global config, `ENV`,
`Current`, I18n backends, time, caches and job adapters. Restore values in the
existing test lifecycle. Reproduce the failing seed, bisect when useful, then
rerun another seed. Avoid retries, disabling random order, mass fixture changes or
weaker assertions as substitutes for isolation. Keep native-tool stubs distinct
from checks that execute the native tool.

**DatabaseCleaner and worker visibility.** A worker's `RecordNotFound` followed
by the parent's timeout can be an uncommitted test fixture. Surface the worker
exception before changing application locks or timeouts. DatabaseCleaner 2 may
register a default transaction cleaner alongside named cleaners; a global
`DatabaseCleaner.start` starts that cleaner too. Configure, start and clean the
same explicit pool-specific cleaners using the installed adapter's API (for
example `DatabaseCleaner[:active_record, db: ModelBase]`). Threaded examples need
committed fixtures and the harness's appropriate cleanup strategy. Check each
pool even when both share a database. Reproduce the failing shard/file subset and
load order: another spec's global truncation setting can mask this in a full run.

**Fresh install and CI gaps.** Review seeds before executing them: old seeds can
query translated fields on the wrong table or delete populated data. Test a fresh
disposable schema and safe bootstrap separately from migration of a restored
database. Check database configuration inheritance; a `host: null` override may
discard CI's intended host. Verify actual effective configuration with secrets
redacted. Follow the workflow from deployment through build to required tests on
the actual release branch, including triggers, `if`, `needs` and tolerated errors.
A test job may run on feature branches yet be skipped on main/develop while the
build/deploy chain runs independently. A stale cached artifact is no test gate.

Check image builds for migrations, remote DB access, credential keys copied into
layers, startup side effects and removed features hidden behind mocks. Migrations
belong in an observable, once-per-release operation, not image construction.
Report tracked secret paths without printing values; removal, rotation and
history remediation require a concrete plan within the user's authorization.
