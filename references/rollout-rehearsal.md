# Rehearsing deployment and rollback

Use this when releases overlap, the previous build may return, or an upgrade
also moves data. Start with the first **irreversible write or external action**.
Identify which request, worker, webhook or schedule can trigger it, and what
evidence would let the old stack resume safely. A preview can already be a writer.

## Set up the rehearsal

Use separate processes with the actual baseline and candidate bundles, synthetic
records, disposable stores and isolated transports. Check each web, worker and
scheduler role's effective runtime, flags, queue prefix, storage service, public
URL and provider destination. A disabled flag may cover only one producer.
Verify the mounted health request reaches the intended build and checks its
dependencies. A maintenance page can also return 200.

For every shared format, exercise **old writes → candidate reads**, then
**candidate writes → rollback build reads** wherever that path is possible.
Include intermediate builds that wrote retained data. Record the exact producer,
consumer, observable result and stop condition in the [upgrade record](upgrade-record.md).
If rehearsal time is short, prioritize unrepeatable effects and data loss.
List any untested directions explicitly.

## Follow the data to its consumer

| Surface | Rehearsal | If the check fails |
| --- | --- | --- |
| Browser session | [Submit an old page](forms.md#forms-open-during-deployment), follow redirects, then use the session on the other build. Check links generated in mail and PDFs for the public host and mount | Keep compatible readers or require an explicit refresh before submission. Prevent silent saves of old values |
| Audit history | Create and update a record with zoned and repeated timestamps. Read both snapshot and change set through each history view, retry counter or exporter that uses them | Keep incompatible readers offline until a tested reader handles all retained formats |
| Signed attachments | Follow old and new original and variant URLs through the mounted app. Compare redirects, disposition, bytes for originals and decoded dimensions for cached and regenerated variants | Preserve original objects and a mutually readable link format or keep a compatible endpoint for outstanding URLs |
| Disposable cache | Warm both versions, edit on one, then read from the other after invalidation and expiry. Measure cold misses with [separate namespaces](framework-defaults.md#cache-readers-writers-and-rollback) | Bound stale reads from missed cross-namespace deletes and verify cold-start capacity before separating caches |

For YAML history such as PaperTrail, a successful serializer load can hide a
stricter application reader. Include `object` and `object_changes`, tagged time
classes and aliases from repeated objects. Check exact instants and changed
fields. Record a reliable boundary before the first candidate write or include
all possibly affected rows. A corrected writer leaves earlier rows untouched.
Test a narrowly scoped safe reader on copies and confirm the stored bytes stay
unchanged. A scan for suspect tags alone cannot prove readability.

## Queues and shared batches

1. Map each producer, worker, scheduler, recovery task and dashboard to its
   effective backend and namespace. Inspect raw Redis lists, pending batches,
   leases and deduplication locks separately. Distinguish intentionally shared
   keys from isolated queues. Test a write from each version and observe exactly
   which consumer sees it.
2. If only one scheduler may drain a shared list, keep its replacement off.
   In isolation, append during upload, reject an upload, crash after claim and
   let a lease expire during a slow upload. Verify the next worker can recover
   the batch, later appends survive and a stale owner cannot acknowledge another
   worker's claim. Check the [provider outcome](queued-jobs.md#retry-decisions-and-external-effects)
   before replaying an uncertain delivery.
3. If the returning build only sees ready items, recover pending and held work
   with the capable version **before** stopping its required scheduler. Confirm
   delivery after replay. Stop further scheduling, then recheck both prefixes,
   running workers, delayed jobs, retries and batch state. If incompatible work
   remains, keep the returning scheduler off and repeat recovery with the
   capable version. An expired lease cannot prove a worker stopped.
4. To retire a queue prefix, stop or redirect all producers first, including
   in-flight web requests. Keep compatible consumers until the last delayed
   delivery or retry is accounted for. Check whether a scheduler actually runs.
   Inventory failed jobs and queues with no subscriber. Recheck after workers
   go idle. Never clear keys or discard work to make a drain appear complete.

## Decide whether the old build can return

- **Same data stores.** Verify old writers still work after additive migrations.
  Keep populated columns needed by either version. Block incompatible readers
  until the affected data or queued work is handled. Test the real rollback
  build, including any required reader backport.
- **Database copy without reverse synchronization.** Rehearse stopping all
  writers and draining in-flight writes before the final consistent copy.
  Verify the [restored data](verification.md#database-and-persisted-data-rehearsal)
  with live writers and integrations still paused. Simple switchback ends at
  the first live write or external action on the new stack. After that point,
  keep conflicting writers stopped and require reconciliation or a forward
  repair before reopening. Routing traffic back alone can lose records or
  repeat external actions.
