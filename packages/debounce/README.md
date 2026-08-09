# @samstarling/cloudflare-utils-debounce

Collapses a burst of events into a single downstream action that runs at most once at a time globally, even under concurrent triggers, retries and process crashes. Built on Cloudflare Durable Objects, with no other infrastructure.

```sh
npm install @samstarling/cloudflare-utils-debounce
```

Part of [cloudflare-utils](https://github.com/samstarling/cloudflare-utils). See
[`examples/debounce`](https://github.com/samstarling/cloudflare-utils/tree/main/examples/debounce) for a runnable Cloudflare Worker that exercises everything below.

Events are debounced by key, and each key moves through four states:

```mermaid
stateDiagram-v2
    idle --> pending: signal()
    pending --> pending: signal() pushes the deadline out, up to maxWaitMs
    pending --> claimed: quiet period elapses, or maxWaitMs, or flush()
    claimed --> claimed: lease expires, so reclaim and re-run
    claimed --> idle: run() settles
    claimed --> exhausted: reclaimed maxReclaims times
    exhausted --> idle: cancel(), or the abandoned run() finally settles
```

`claimed` means `run()` is executing. Anything arriving while the key is `claimed` is queued and executed when the run ends, so the key never runs twice at once. `exhausted` is terminal: a `run()` never settled and has stopped being reclaimed.

## Integration

Durable Objects can't be a zero-config import: you declare a binding and a migration in your own `wrangler.jsonc`, which point at a concrete subclass that implements `run()`.

```ts
import { DebounceAndLease } from "@samstarling/cloudflare-utils-debounce";

export class MyDebounceAndLease extends DebounceAndLease<Env> {
  constructor(ctx: DurableObjectState, env: Env) {
    super(ctx, env, {
      quietPeriodMs: 60_000,
      leaseDurationMs: 5 * 60_000,
    });
  }

  protected async run(key: string, epoch: number): Promise<void> {
    // do some work
  }
}
```

The migration must use `new_sqlite_classes`, since this library relies on the SQLite-backed storage API for its concurrency guarantees:

```jsonc
{
  "durable_objects": {
    "bindings": [
      { "name": "DEBOUNCE_BINDING", "class_name": "MyDebounceAndLease" }
    ]
  },
  "migrations": [
    { "tag": "v1", "new_sqlite_classes": ["MyDebounceAndLease"] }
  ]
}
```

There's no `key` argument on any of the methods. Instead, the string you pass to `getByName()` *is* the debounce key — you pick the key by choosing which Durable Object you talk to:

```ts
const stub = env.DEBOUNCE_BINDING.getByName("acme-corp");
await stub.signal();
```

Cloudflare routes that string to one object and hands it back to your code, which is how `run()` knows its own key without you passing it anywhere.

## The guarantee

At most one execution is in flight per key, except for a bounded window right after an unreleased execution's lease expires. In that window a second execution may legitimately start before the first is confirmed finished.

Retries are lease-driven, not error-driven:

- A `run()` that throws an error is not retried. The key returns to idle once `onRunError` fires, and nothing runs again until `signal()` or `flush()` is called.
- A `run()` that hangs (or is silently killed) is retried every `leaseDurationMs` until it settles, or until `maxReclaims` is hit and the key transitions to `exhausted`.

Actions that aren't safe to run twice need their own downstream idempotency; this library doesn't provide it.

A few things to keep in mind:

**Fence your own side effects.** `epoch` identifies the current claim. The library uses it to stop a stale invocation clobbering its own bookkeeping, but that doesn't protect your side effect. Check `this.isCurrentEpoch(epoch)` immediately before acting: `false` means a reclaim has superseded you.

**`run()` must eventually settle.** No internal timeout is enforced, so provide one of your own, under `leaseDurationMs`. A `run()` that never settles is reclaimed up to `maxReclaims` times. After this, `onExhausted` fires and the key transitions to `exhausted`. Treat `onExhausted` as your alert: that key needs to have `cancel()` called for it to be usable again. Calls to `signal()` or `flush()` on an exhausted key are queued rather than run, since the abandoned execution may still be running.

**In-flight calls coalesce.** A `signal()` or `flush()` arriving mid-execution is queued, not dropped, and runs once the execution ends. A queued `signal()` starts a fresh debounce window; a queued `flush()` fires immediately. `flush()` on an idle key is a no-op.

**Never call `run()` directly on a stub.** It's `protected` at compile time only. Cloudflare's RPC exposes it at runtime regardless, and calling it bypasses the state machine. The only methods included in the public contract are `signal()`, `flush()`, `status()` and `cancel()`.

## Configuration

| Option | Meaning |
|---|---|
| `quietPeriodMs` | How long a key must go without a new signal before its action runs. |
| `maxWaitMs` | Ceiling on how long a key may stay `pending` before running anyway, measured from the signal that first made it pending. The effective deadline is `min(now + quietPeriodMs, pendingSince + maxWaitMs)`, so it only ever pulls the run earlier, and the window restarts each cycle. **Unset means no ceiling, so a key signalled faster than `quietPeriodMs` never runs at all.** Below `quietPeriodMs` it becomes a throttle firing every `maxWaitMs`. |
| `leaseDurationMs` | How long a claimed execution may run before it's presumed dead and the key becomes eligible again. |
| `maxReclaims` | How many times a lease may expire on the same unconfirmed execution before the key goes `exhausted`. Defaults to 10 (exported as `DEFAULT_MAX_RECLAIMS`); pass `Infinity` to retry forever. |
| `onRunError` | Optional `(error, key) => void` called when `run()` throws. The error is otherwise swallowed; recovery timing is governed by the lease, not by rethrowing. |
| `onExhausted` | Optional `(key, reclaimCount) => void` called once `maxReclaims` is exceeded. No further reclaim is scheduled. |

## Choosing a key

Key on the unit of output, rather than the unit of input. If many inputs collapse into one action, the key names that action's target. For example summarising all of the open tickets for a customer:

```ts
await env.SUMMARY_DEBOUNCE.getByName(customerId).signal();
```

That gives one debounce window and one regeneration per customer, and keeps the key space at customer cardinality.

`run()` receives only `(key, epoch)`, so if your action needs to know *what* changed, keep that in the Durable Object. Add a method that records the detail and signals in one RPC, and your Worker never calls `signal()` directly:

```ts
const CHANGED_KEY = "tickets:changed";

export class TicketSummary extends DebounceAndLease<Env> {
  async ticketChanged(ticketId: string): Promise<void> {
    const changed = this.ctx.storage.kv.get<string[]>(CHANGED_KEY) ?? [];
    this.ctx.storage.kv.put(CHANGED_KEY, [...new Set([...changed, ticketId])]);
    await this.signal();
  }

  protected async run(customerId: string, epoch: number): Promise<void> {
    const batch = this.ctx.storage.kv.get<string[]>(CHANGED_KEY) ?? [];
    const summary = await summarise(customerId, batch, AbortSignal.timeout(60_000));

    // Check if another claim superceded ours
    if (!this.isCurrentEpoch(epoch)) return;
    await this.env.SUMMARIES.put(customerId, summary);

    const latest = this.ctx.storage.kv.get<string[]>(CHANGED_KEY) ?? [];
    this.ctx.storage.kv.put(
      CHANGED_KEY,
      latest.filter((id) => !batch.includes(id)),
    );
  }
}
```

### Why one Durable Object per key?

Because each key is its own object, this library is small, rather than being an all-in-one scheduler. Every key gets its own alarm as its timer, and Cloudflare's single-threaded input gate supplies the mutual exclusion that claim bookkeeping depends on, for free.

A central scheduler would have to implement both the debounce timer and the mutual exclusion, and would share memory and CPU across every key it tracks. You can't enumerate the keys of all your Durable Objects, so if you'll ever need to reclaim a key's storage, you'll need tokeep your own list of the live ones.

## Cost

Two points about Cloudflare's billing for Durable Objects:

- **Debouncing doesn't reduce your request count.** Each `signal()` is its own billed RPC request, and so is each alarm invocation. Collapsing 1,000 signals into one action saves the downstream work, not the 1,000 requests. If the signals come from something that can batch, like a queue consumer, batching there is what cuts the request count.
- **Storage is per key, and keys are never cleaned up.** An idle Durable Object that has run still holds roughly 12 KB, because the fencing token that stops a late `run()` clobbering newer state has to outlive the run, and nothing expires it. Low-cardinality keys such as tenant or queue names are fine (see [Choosing a key](#choosing-a-key)). A key per upload or per document ID accumulates indefinitely, and reclaiming it with `deleteAll()` is up to you — which needs a list of your own live keys, since a namespace can't be enumerated.
