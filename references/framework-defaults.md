# Framework defaults and shared formats

Read this when reviewing `config.load_defaults`, generated defaults initializers,
or old/new processes sharing cookies, signed messages or caches. Choose settings
from the installed Rails version and the actual deployment pair; a recipe for an
intermediate release may no longer work on the final target.

## Record effective behavior before enabling defaults

`config.load_defaults` applies the selected version's defaults cumulatively.
Use the [versioned configuration list](https://guides.rubyonrails.org/configuring.html#versioned-default-values)
for every crossed series. Inspect application, environment and initializer
overrides, then verify effective component settings after an isolated boot.
A source declaration alone may be overridden or applied after its consumer starts.
Record only relevant non-secret values, never a full configuration dump.

Use the [defaults ledger](upgrade-record.md#framework-defaults-and-format-decisions)
to distinguish retained, required-for-compatibility, deferred and activated
settings. Retain supported existing behavior during the runtime change; when an
old setting is unsupported, record the minimum compatible replacement and its
behavioral proof. Do not silently retain a broken option or enable every new default.

Rails supports gradual activation through
[`new_framework_defaults_X_Y.rb`](https://guides.rubyonrails.org/upgrading_ruby_on_rails.html#configure-framework-defaults).
Review generated settings individually. For a multi-major jump, compare all
crossed defaults; the final version's generated file is not the complete inventory.
When defaults migration is in scope, enable a related group, test its affected
behavior and record rollout evidence before proceeding. Promote `load_defaults`
only after every resulting change is accounted for, retaining deliberate
overrides. Remove redundant transition files and recheck effective values.

## Cache readers, writers and rollback

Inspect the store, namespace, format, serializer, compressor and cached value
types. [Cache serializers](https://api.rubyonrails.org/classes/ActiveSupport/Cache/Store.html#method-c-new)
can have read fallbacks; a custom coder or cached application object needs its
own compatibility proof. Test actual reads, expiry and misses with the deployed
store in an isolated namespace, across separate old and target processes.

Keep a mutually supported writer format through process overlap when possible;
activate new writes only when remaining readers and rollback can handle them.
Record both old-write/target-read and target-write/old-read results. The latter
also matters after rollout if the old image is the rollback target.

Do not copy `cache_format_version = 6.1` from the historical Rails 7 recipe into
Rails 8.1: its [default serializer accepts 7.0 and 7.1](https://github.com/rails/rails/blob/v8.1.0/activesupport/lib/active_support/cache.rb),
and rejects 6.1. Verify the selected patch/store's implementation. If no shared
format works, evaluate a separate namespace for disposable cache data and measure
cold-cache load. A shared Redis service may also hold sessions, queues or locks;
cache invalidation is not a migration strategy for those. Do not flush the service.

## Cookies and signed messages

Inventory cookie serialization, signing digest, key-derivation digest, cipher,
salts and secret-key provenance separately, without exposing key material.
Unchanged `secret_key_base` alone does not establish compatibility. The
[Rails 7 key-generator transition](https://guides.rubyonrails.org/upgrading_ruby_on_rails.html#key-generator-digest-class-change-requires-a-cookie-rotator)
requires different handling from changing the cookie signing digest.

Use [cookie rotations](https://guides.rubyonrails.org/security.html#rotating-encrypted-and-signed-cookies-configurations)
for the actual old configuration when needed. Generate synthetic cookies with the
old runtime and test-only keys; test target reads and subsequent rewritten cookies
through the real middleware. Include tampering, expiry and sign-out. A fallback
reader does not prove an old process can read the new cookie; test mixed-server
requests and rollback explicitly. Record when fallback removal becomes acceptable
based on cookie lifetime and expected inactive users, rather than removing it as
soon as deployment finishes.

Application message verifiers, signed URLs and encrypted attributes may use
different settings and lifetimes. Inventory their consumers separately; a cookie
rotator does not cover every signed or encrypted artifact. Reuse the application's
existing fixtures and verification commands through the optional evidence helper.
