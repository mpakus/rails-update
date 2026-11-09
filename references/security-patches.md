# Ruby and Rails security patches

Use for an advisory-driven update, including a patch within the current minor
series. Version examples below describe the November 2026 fixes; verify the
requested target and current support policy before using them in another upgrade.

## Map the release to the application

Read the official release announcement and its complete advisory list. Record
`advisory | affected/fixed versions | application path/configuration | check |
remaining action`. Separate a vulnerable installed component from demonstrated
exposure; an unexamined path is unknown, not inapplicable. Follow actual input
sources and effective configuration, including defaults retained from older Rails.

For example, [Rails 8.1.4.1 and 8.0.5.2](https://rubyonrails.org/2026/11/4/Rails-8.0.5.2-and-8.1.4.1-have-been-released)
addressed 21 issues spanning uploads, rendering, parameters, proxies, sessions,
content negotiation and mail ingress. Passing image regressions establishes
neither applicability nor coverage for that entire release.

Compare application-owned copies, subclasses and prepended patches of affected
framework classes with the exact upstream versions. A fixed gem can coexist with
an old shadow controller. Preserve application authorization, mounted paths and
response contracts while integrating applicable upstream fixes.

## Resolve the smallest complete dependency change

Set a patched lower bound as well as the intended series constraint where needed;
a broad pessimistic constraint can still permit the vulnerable patch. Resolve
under the declared Ruby and Bundler, review transitive changes, preserve required
lockfile platforms, and verify a frozen install. A framework patch can require a
major update of a supporting gem even when normal resolver metadata allows the
old version. Inspect boot-time requirements and real callers as well as gemspecs.

In the 8.1.4.1 bundle, Action View requires rails-html-sanitizer >= 1.7.2;
that release requires Loofah >= 2.25.3, whose Nokogiri floor is 1.19.5. Verify
the resolved native variants on every deployment platform. These are dependency
relationships, not instructions to pin every transitive gem directly. Confirm
them in the selected [Action View gemspec](https://github.com/rails/rails/blob/v8.1.4.1/actionview/actionview.gemspec)
and resolved sanitizer/Loofah gemspecs.

For a Ruby-only patch, compare locked gem versions, `PLATFORMS` and `BUNDLED WITH`
before and after. Investigate unrelated changes instead of accepting a broad
bundle update. Inventory active alternative Gemfiles and tooling bundles;
historical locks are evidence, not automatically active update targets.

## Ruby patch delivery

Search the previous version across tracked and hidden configuration: runtime
files, Gemfiles, locks, CI action pins, gate assertions, fixtures, lint bundles,
host-verification scripts, images and service launchers. Classify matches before
editing: unrelated package versions, historical evidence and deliberately separate
scanner runtimes can retain the same number. Verify all intended processes use
the new interpreter after restart, rather than merely finding it installed.

If installation says a published version is unknown, inspect the pinned setup
action's prebuilt index and the version manager's actual build definitions.
Compare plugin worktree contents with its reported revision; updating a ref alone
does not prove the installer files changed. Use a supported installer update
without silently changing the application's requested runtime.

Attribute fixes precisely. Ruby's [Onigmo notice](https://www.ruby-lang.org/en/news/2026/10/23/regexp-fixes-for-gitlab-cves/)
maps the bugs behind GitLab's CVEs to first fixed releases: on Ruby 4.0,
CVE-2026-89078 was fixed in 4.0.0, CVE-2026-93577 and CVE-2026-97229 in 4.0.8,
and CVE-2026-110264 in 4.0.9. All fixes are present in 4.0.9. Exposure depends
on compiling attacker-controlled patterns, including interpolated regexes;
`Regexp.timeout` does not protect compilation. Trace that input boundary rather
than calling every regex consumer exploitable or running exploit payloads on a
shared host.

## Active Storage and external media tools

For [GHSA-f3w6-w445-fwh9](https://github.com/rails/rails/security/advisories/GHSA-f3w6-w445-fwh9),
inspect the effective processor and upload permissions. Retained defaults through
Rails 6.1 select MiniMagick unless overridden. The patched MiniMagick path needs
mini_magick >= 5.1; older versions fail boot. Security fixes do not require
switching processors or adopting new framework defaults.

The shipped ImageMagick policy applies to all MiniMagick commands. Inspect
`MiniMagick.cli_env`, `cli_prefix`, custom shells and host policy files; these can
bypass or override it. GraphicsMagick needs separate policy treatment. PDF and
PostScript conversion through ImageMagick may stop working. Keep denied features
denied while identifying real callers; any required exception needs a scoped
security decision, not a blanket relaxation to pass tests.

Check policy in a process booted with the target application's environment, after
reviewing boot side effects and isolating its services. A shell's bare `identify`
does not receive Rails' MiniMagick environment. For a compatible MiniMagick API:

```ruby
puts MiniMagick.identify { |command| command.list "policy" }
```

Require both policy visibility and a harmless denied-operation regression using
a synthetic local file. Verify ordinary processing still works on the final host
image. A macOS pass does not establish Linux policy, codecs or delegate behavior.

For [GHSA-v924-7rp8-4mxh](https://github.com/rails/rails/security/advisories/GHSA-v924-7rp8-4mxh),
test that an uploaded filename whose extension disagrees with the recorded media
type loses that extension before reaching native tools. Exercise the actual blob
open/analysis/variant path and form-upload path when used. A harmless JPEG named
with a mismatched extension should still produce valid image bytes and expected
dimensions. Keep matching-extension and animated-image cases where supported.
The recorded content type alone does not prove that the bytes are safe.

## Verification and remediation

Run affected upload, authorization, rendering and native-tool checks through the
project's CI-shaped warning/coverage harness. Apply the
[tooling fixture checks](compatibility.md#tests-and-delivery) after gem/runtime
changes. Use synthetic credentials and isolated database, Redis and storage
targets; database isolation alone does not isolate jobs or queues. Record the
revision and actual binaries with results using [verification.md](verification.md).

Report focused results separately from full-suite, security-scan, hosted-CI and
deployment evidence. Deploy the compatible bundle as a unit and restart web and
workers when deployment is authorized; retest native policy in those environments.

Assess remediation separately from installing patches. The image-analysis
advisory prescribes secret replacement for exposed Disk-service deployments; the
video advisory also has remediation for hosts meeting its AviSynth conditions.
Check deployed storage and binary builds rather than inferring them from local
development. Explain affected sessions and signed URLs when rotation applies;
an exposed secret must not remain a fallback. Prepare the concrete remediation
within the user's authorization. A patch does not establish whether disclosure
occurred or undo an earlier compromise.
