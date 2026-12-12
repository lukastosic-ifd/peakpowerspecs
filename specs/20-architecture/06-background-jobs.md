# Background Jobs

Hangfire on PostgreSQL storage **[DEC-10]**, hosted in the worker. Three kinds of work: **queued**
(triggered by an event, run once), **recurring** (cron), and **scheduled** (run at a specific future
time).

> ⚠ **As built, 2026-11-26.** Sections 1 to 10 below are the original design. The platform did not
> build it that way: only inbound-message processing runs on Hangfire, and every other job is a
> timer loop (`BackgroundService` on a `PeriodicTimer`) in the **Worker**. Section 0 is the list of
> every job the platform runs today and how each one retries. Where it and the sections below
> disagree, section 0 is what runs.

---

## 0. Every job running today (as built, 2026-11-26)

Read from `peakpower-platform` main at `62de43d`. The values are the **code defaults**; most can be
overridden by configuration (`Section__Key`, or the compose file's variable), and none is stored in the
database or shown in the back office. A change to a job's schedule or retry belongs in this table in
the same change.

### 0.1 Scheduled jobs (timer loops in the Worker)

| Job | Runs every | Retry behaviour | Switched on by |
| --- | --- | --- | --- |
| Day finalisation and silence detection (metering) | 1 h, deliberately not configurable | Next tick | Always on |
| Day-ahead prices (ENTSO-E) **[DEC-36]**, **[DEC-224]** | 30 min, and once at start | Per call: 4 attempts, 2 s doubling back-off, 60 s timeout, at most one request a second. An incomplete day is fetched again after 24 h; an incomplete day in the recent window after 1 h (`DayAheadIngestion__RetryRecentIncompleteAfter`). The last 7 days are rechecked after 16:00; a missing day alerts after 15:00. Runs kept 90 days | Always on |
| EEX forward prices | Ticks every minute; polls every 5 min in market hours, every 1 h outside | Per call: 30 s timeout, 2 s back-off on a rate limit; the next poll is the retry. A price older than 30 min is stale. ⚠ **[DEC-231]:** each poll that called the provider now also saves a run row (`market.forward_price_feed_run`) and upserts one status row per product (`market.forward_price_feed_product`), for the Data & feeds screen; runs older than `ForwardPrices:RunRetentionDays` (7) are pruned in the same tick, and a failure to record never fails the tick. A provider that fails is retried every minute, so a long outage writes a run a minute until the prune | `FORWARD_PRICES_PROVIDER=EEX` |
| EEX forward history | 10 min | Next tick; backfills 92 days | With EEX |
| EEX settlement prices | 10 min | Next tick (settlements arrive about 17:20 UTC) | With EEX |
| Market news **[DEC-184]** | 5 min, and once at start | A mail whose AI rewrite fails stays pending and is tried again every tick, without limit (logged as an error after 3 failures). Per Gemini call: 3 attempts, 2 s doubling back-off, 5 min timeout. A mail that throws outside the rewriter 3 times is rejected | `MARKET_INTELLIGENCE_ENABLED` |
| Expected kWh prices **[DEC-184]** | 6 h, and once at start | Per call: 3 attempts, 2 s doubling back-off, 30 s timeout | `MARKET_INTELLIGENCE_ENABLED` |
| Saved-cost recalculation | 15 s | Next tick; a nightly verify at 03:00 recalculates the last 35 days | `SavedCosts__Enabled` |
| Wallet ledger reconciliation and stuck-payment sweep | 15 min | Next tick | Always on |
| Trade expiry | 15 s | Next tick | Always on |
| Trade desk notifications | 15 s | Next tick | Always on |
| Trade collateral release | 1 h | Next tick | Always on |
| Grid-operator list refresh | 1 day, and once at start | Per call: 2 attempts, 5 s timeout; otherwise the next day | Always on |
| EDSN supplier switch, SWITCHLV **[DEC-213]** | 1 day, and once at start | One attempt per connection per run, at most 10 runs; per call 2 attempts, 300 ms back-off, 60 s timeout. A rejection is final | `EDSN_SUPPLIER_SWITCH_ENABLED` |
| EDSN move out, and its mails **[DEC-220]** | Same daily run as the switch | 428 stays sent and is asked again; 5xx or no reply is retried next run until the row is given up; a rejection is final | `EDSN_MOVE_OUT_ENABLED` |
| EDSN master-data confirmation **[DEC-213]** | Same daily run, after the switch and move out | Next run; looks back 30 days, first 3 pages per connection | With the switch |
| Settlement statements **[DEC-222]** | 1 h, and once at start; generates on working day 5 | Next tick | `SETTLEMENT_STATEMENTS_ENABLED` |
| Scheduled company deletion **[DEC-216]** | 5 min | Next tick | Always on |
| Interval reading month partitions (metering), `IntervalPartitionScheduleHost` (Jira PX-156, the ticket to create the month partitions automatically; platform PR #74) | 24 h (`IntervalPartitions__RunInterval`), and once at start | Next tick. Each run creates the current Amsterdam month and the 3 months after it (`IntervalPartitions__MonthsAhead`) through `metering.ensure_interval_reading_partition`, which does nothing for a month that exists. The processing job also creates the month of each delivery date before its apply, so a missed run does not lose data. A setting that cannot be read logs one warning and the Worker still starts | `IntervalPartitions__Enabled` (default on; off stops only this job, not the per-document step) |
| Price data alerts and their mail **[DEC-229]** | 5 min | Next tick. The check raises or resolves `DAY_AHEAD_PRICES_MISSING`, `FORWARD_PRICES_MISSING`, `FORWARD_PRICES_LOW_LIQUIDITY` and `FORWARD_SETTLEMENT_MISSING` (forward kinds only on an EEX trading day while EEX is open, 45 min after the open; the settlement from 20:00; not raised again within 2 h of a resolve); the mail then sends one Dutch-and-English digest per operator with *Price data alerts* on, and one *resolved* digest. A row is claimed on `mailed_at` / `recovery_mailed_at` first, so a failed send is not retried and two Workers never double-send; with no recipient rows are claimed unmailed. A failure of either step is logged and the other still runs. A bad setting is one warning and the host never ticks. ⚠ **[DEC-230]:** between the check and the mail the same tick runs `PvnedFeedAlertJob` (only when the PVNed Pub/Sub route is configured): `BRP_FEED_SILENT` when no authenticated push for 36 h, `BRP_MESSAGES_FAILED` when PVNED messages of the last 7 days are FAILED or stuck over 2 h; both ride the same digest | `PRICE_ALERTS_ENABLED` (default on) |

### 0.2 Event-triggered jobs

| Job | Triggered by | Where | Retry behaviour |
| --- | --- | --- | --- |
| Inbound message processing (BRP and volume files), Hangfire | A webhook or upload stores a message (since [DEC-230] also the PVNed Pub/Sub push on `/webhooks/brp/PVNED/pubsub` and the `import-pvned` command; Pub/Sub itself retries a non-2xx push for up to 7 days) | Worker | 5 retries after the first run: 1 min, 5 min, 15 min, 1 h, 4 h; then dead-lettered (quarantine on the Data feeds page) |
| Outbound mail delivery | Any mail the platform sends | Each host, in memory (queue of 256) | None: a failed send is logged and dropped; a full queue drops the mail; a restart loses what is queued |
| Maintenance announcement mails **[DEC-199]** | An admin creates, ends or cancels a window | Employee API | Queues only while the mail queue is more than half free, and retries the same recipient until it fits; lost on restart |
| Saved-cost request | A change that affects saved costs writes a request row | Worker | Picked up by the 15 s saved-cost job above |

---

## 1. Queues

| Queue | Purpose | Workers | Why separate |
| --- | --- | --- | --- |
| `critical` | Offer expiry, wallet operations | 4 | Must never wait behind a bulk job |
| `ingestion` | ~~PVNed~~ **BRP** document processing ⚠ **Amended 2026-08-19 by [DEC-69]** | 8 | Bursty; the bulk of the throughput. The queue is BRP-agnostic — PVNed is the first adapter behind the port **[F02-R39..R44]**, not the queue's definition |
| `default` | Rollups, cache invalidation | 4 | |
| `integration` | ~~Odoo push~~ **bookkeeping-program push [DEC-88]**, Montel polls **[DEC-96]**, ~~payment reconciliation~~ **incoming-payment matching for wallet deposits [DEC-106]** | 4 | Slow, external, retry-heavy |
| `notification` | Email dispatch via **SendGrid [DEC-48]** — offer, ~~approval,~~ wallet and deposit notifications, ~~**and invoices [DEC-47]**~~ ⚠ **Amended 2026-08-19 by [DEC-89]** | 4 | Isolated so a mail-provider outage stalls nothing else |
| `reporting` | Invoice runs, exports, **day-ahead backfill [DEC-75]**, the **annual energiebelasting close [DEC-74]** | 2 | Long-running; must not starve the rest |

A single shared queue would mean a 40-minute invoice run delaying an offer expiry by 40 minutes.
Separating them is the whole point.

⚠ ~~**[DEC-47] puts two very different urgencies on one queue.** The monthly run enqueues one invoice
email per customer at 02:00 on the 5th; an offer notification has a 30-minute window to be useful and
**[DEC-63]** sends one to every active account. The outbox is therefore drained in priority order —
offer, approval and expiry notifications ahead of invoices — rather than in insertion order. If
invoice volume ever makes that insufficient, the answer is a second `notification-bulk` queue, not a
larger worker count on this one.~~

⚠ **Amended 2026-08-19 by [DEC-89] and [DEC-111].** Both halves of that paragraph lost their premise.
The invoice email leaves the platform entirely — the bookkeeping program renders and sends it
**[DEC-89]** — so the monthly run no longer enqueues one mail per customer at 02:00 on the 5th, and
the `notification-bulk` escape hatch is dropped from the plan rather than kept in reserve. And
**[DEC-111]** reverses **[DEC-63]**: an offer notification goes to the account that raised the
request ~~, plus the second admin when the company has four-eyes on **[DEC-71]**~~ — one
recipient *(⚠ since 2026-10-12, [DEC-179])*, not the whole company.

The priority drain **stays**, and its justification inverts: the fan-out per offer shrinks, but the
cost of losing a single message rises. Under **[DEC-63]** any of five accounts could still have
accepted a delayed offer; under **[DEC-111]** there may be exactly one person who can, so a
notification delayed past `expires_at` kills the offer outright. The queue still mixes a 30-minute
offer clock with wallet alerts and "funds received" mail **[DEC-106]**, which is reason enough to
order it — and the retry ladder in §6 matters more than it did, not less.

## 2. Recurring jobs

| Job | Schedule (Europe/Amsterdam) | Queue | Purpose |
| --- | --- | --- | --- |
| `TradeBalanceCollectionScheduleHost` (`TradeBalanceCollectionJob`) | ⚠ **Amended 2026-11-24 by [DEC-224]: the job, its actor `SYSTEM:balance-collection-job` and the *Balance paid* mail are removed.** ⚠ **New 2026-09-30 [DEC-167] (17)** — hourly, Worker; not bound to configuration | `critical` | Collects the balance of every `CONFIRMED` unpaid BUY trade whose `balance_due_date` is today (Amsterdam) or earlier and whose payment window is open, **when the wallet's available balance covers it**: source `AUTO`, actor `SYSTEM:balance-collection-job`, through the same code path as the customer's *Pay balance* (`TradeBalancePayment`), lock order company → trade → wallet, on the owner connection. Otherwise it leaves the trade unpaid and logs it. **Idempotent** (each step is re-decided under the locks; one `TRADE_BALANCE_PAID` per wallet and trade by unique index), **isolated per trade** (own transaction, cleared change tracker, failure logged at Error and counted), batch of 100 oldest-due first. Runs hourly so a same-day top-up is picked up. ⚠ **2026-09-30 [DEC-167] (18): the Worker now sends email.** After each collection commits it queues a *Balance paid* mail (*"Balance collected automatically from your balance"*) to the requester and the acceptor (an automatic collection has no paying member), best effort: a mail that fails is logged and never undoes a collected balance. The Worker registers the same email plumbing as the API hosts (Resend when `RESEND_API_KEY` and `RESEND_FROM` are set; the console sender when there is no key; a key without a sender is a boot refusal **[DEC-132]**) and reads `CustomerPortal:BaseUrl` for the deep link; the AppHost and the Compose file give it the same `RESEND_*` and portal-URL settings |
| `TradeDeskNotificationScheduleHost` (`TradeDeskNotificationJob`) | ⚠ **New 2026-10-01 [DEC-168]** — every **15 s**, Worker (`Interval` 15 s, `BatchSize` 50, `MaxMessagesPerTick` 100; no run on startup; not bound to configuration) | `critical` | Mails the trade desk. Takes up to `BatchSize` unsent (fewer when sized to the recipients and the mailbox, below) `trading.trade_desk_notice` rows oldest first (`FOR UPDATE SKIP LOCKED`), reads **every active `employee.employee` account whose `receives_trade_desk_mail` is on** (admin or not, by username; a username that is not a plain address is skipped with a warning naming the employee id), marks each notice `sent_at` and `recipient_count`, commits, **then** enqueues **one message per recipient** per notice onto the bounded in-memory `OutboundMailbox` — **at-most-once**: a crash between the commit and the enqueue loses that tick's mail. Sizing per tick (`BatchSizeFor`): zero recipients take `BatchSize` notices (stamped 0); otherwise min(`BatchSize`, min(`MaxMessagesPerTick`, the mailbox's free room) ÷ recipients) notices; when that is 0, one notice if the mailbox is empty, else the tick takes nothing and waits. A backlog drains over several ticks and a slow mailbox makes notices wait in the outbox; the mailbox can still overflow when one notice has more recipients than its capacity, or when other Worker mail (the *Balance paid* mail) takes the room between the tick's snapshot and its enqueue: unlikely, not impossible. No opted-in active account: the notice is still marked sent with `recipient_count = 0` and a warning is logged. Logs counts, never addresses |
| `ExpireOffersJob` | every minute | `critical` | Moves **`OFFERED`** ~~*and* `AWAITING_APPROVAL`~~ past `expires_at` to `EXPIRED` ~~, **releasing the reservation in the same transaction** where one is held~~ *(⚠ nothing is held for an `OFFERED` trade; `AWAITING_APPROVAL` removed 2026-10-12, [DEC-179])*, and notifies ~~**[DEC-33]**~~ **[DEC-71]**, **[F05-R31]**, **[F05-R62]**. ~~⚠ **Amended 2026-08-19 by [DEC-71]**: `AWAITING_APPROVAL` now arises from the company's four-eyes **mode**, not from a value threshold, so it applies to **every** trade of a four-eyes company. The job's load tracks that flag rather than trade size, and the reservations it releases are no longer only the large ones~~ ⚠ **Struck 2026-10-12 by [DEC-179]:** there is no `AWAITING_APPROVAL` and no reservation to release in this sweep. ⚠ **Replaced for slice 1 2026-09-29 by [DEC-167]** — one Worker sweep, `TradeExpiryScheduleHost`, runs every **15 s** (no run on startup; per-trade transaction and error isolation; batch of 100; a failed release is logged at Error and counted, no alert kind in slice 1) and does what this row describes: `OFFERED` → `EXPIRED`, ~~`AWAITING_APPROVAL` → `EXPIRED` with the release, lock order trade → wallet~~ ⚠ **(struck 2026-10-12, [DEC-179]: the second transition and the wallet lock are gone)**. Expiry notices are slice 3. |
| ~~`EvaluateWalletThresholdsJob`~~ | ~~daily 08:00~~ | ~~`critical`~~ | ~~Rule evaluation and alerts **[F11](../10-features/F11-notifications.md)**~~ ⚠ **Removed 2026-08-19 by [DEC-90]**, reversing **[DEC-49]**. There is nothing to evaluate: no warning amount, no critical amount. The balance is **visible, not monitored**, and the pre-trade check **[DEC-41]** is the only thing that reads it for a decision. Cost of the removal, recorded: a customer whose balance is too low finds out when a trade is refused, not the evening before |
| `ReconcileWalletBalancesJob` | daily 03:00 | `critical` | Recomputes balances from entries; alerts on mismatch **[F06-R09]**. **Unchanged** — the wallet survives **[DEC-77]** as the trading purse, so its ledger still has to agree with itself. It has one entry type fewer to reconcile: `INVOICE_DEBIT` is gone **[DEC-77]** |
| `PollMontelIndicationsJob` | every 5 min (market hours), hourly otherwise | `integration` | Price indications, through the **existing Montel service [DEC-96]**, **[F08-R18]**. The **[DEC-80]** markup — a configurable percentage, default 2% — is applied at the presentation edge, never stored by this job **[F08-R17]**. ⚠ **As-built 2026-09-24**: this name and queue are the pre-build sketch. The built poller is `ForwardPricePollJob`, run by the `ForwardPriceScheduleHost` `BackgroundService` on a one-minute `PeriodicTimer` **inside the Worker process** — it is never enqueued to Hangfire's `integration` queue at all (see [Montel integration](../30-integrations/02-montel-api.md) §4) |
| `DayAheadIngestionJob`, run by `DayAheadIngestionScheduleHost` (a Worker schedule host mirroring `TradeExpiryJob`) | ⚠ **Amended 2026-11-24 by [DEC-224]: a failed request ends the tick only when it is a refusal; a missing past day inside `RecheckDays` is asked again after `RetryRecentIncompleteAfter` (1 h), an older one after 24 h, instead of `RetryIncompleteAfter`; see [F08-R23].** ⚠ **New 2026-10-01 [DEC-169]** — every `DayAheadIngestion:Interval` (default **30 min**), Worker | `integration` | Reads the NL day-ahead curve from **ENTSO-E** (`A44`) into `market.day_ahead_price`, **live and backfilled from `DayAheadIngestion:BackfillFrom` (⚠ 2026-01-01 since [DEC-172]; it was 2020-01-01)**. Each tick fills the **missing delivery days** — fewer stored positions than the day has, counting `ENTSOE` rows only — oldest first up to tomorrow, bounded to **twelve month-chunks per tick** (`MaxChunksPerTick`; ⚠ it was three before [DEC-172], which makes the first tick load all of 2026; the backfill stays resumable). ⚠ **[DEC-172]:** each tick with a token first deletes rows before `BackfillFrom` and reports the count as `RowsPruned`, logging a tick that pruned anything even when it made no requests; with no token nothing is pruned. **Today and tomorrow are asked first, one day per request, and do not count against that cap**, so a backfill never keeps tomorrow's prices waiting; **tomorrow only after 12:00 Amsterdam**. A **historic month whose request fails is skipped for 24 h** (`RetryIncompleteAfter`) so one bad month cannot starve the later ones; a failure for today or tomorrow is not marked, because it is global (a bad token), and is asked again next tick. A request is a month in the backfill or a day daily, at most one per second, with backoff on 429 and 5xx. **No token: one warning at start, then idle, and no day-ahead price is stored or served.** The upsert is `DO UPDATE`, which completes a half-written day. Never logs the token. See [06 ENTSO-E](../30-integrations/06-entsoe-day-ahead.md) ⚠ **Amended 2026-10-13 by [DEC-180] (7):** the host ticks whether or not a source is configured and runs two jobs per tick, this one and `DayAheadPriceAlertJob`. This job: prune; fill the missing days and write only those; from 16:00 Amsterdam once a day ask the 7 delivery days before today again, with today and tomorrow when stored, and write only a price that differs at 5 decimals, stamped `updated_at`; save the tick as one row of `market.day_ahead_feed_run` and delete runs older than 90 days. With no source it saves a `NOT_CONFIGURED` run and fetches nothing. ⚠ **As built 2026-10-13 by [DEC-180].** |
| `GridOperatorRefreshScheduleHost` (a Worker schedule host, a `BackgroundService` on a `PeriodicTimer`) | Worker, at start and every `GridOperatorMapping:RefreshInterval` (1 day) | `integration` | ⚠ **New 2026-10-15 [DEC-182] (8):** refreshes `metering.grid_operator` from the grid-operator mapping list; it upserts and deletes nothing. With no service configured it logs one warning and has no ticks; a failure logs a warning and waits for the next tick. Not enqueued to Hangfire, like the Montel poll |
| `FetchDayAheadPricesJob` | ⚠ **Superseded 2026-10-01 by [DEC-169] — the day-ahead curve is read from ENTSO-E by `DayAheadIngestionJob`, above; this Montel job was never built (the platform has no such class).** daily **18:05** | `integration` | Day-ahead curve for D+1. **One scheduled fetch plus retry [DEC-36]** — the NL curve arrives at 18:00 Europe/Amsterdam. Retried on failure *or* on an incomplete curve **[F08-R06]**. **Confirmed 2026-08-19**: this round does not touch it. **[DEC-75]** adds *history behind* it, not a second live fetch — §2.1 |
| `CheckDayAheadCompletenessJob` | daily **22:00** | `integration` | Verifies coverage for the next day; alerts on gaps **[F08-R07]**. It covers **tomorrow's** curve only. Historical gaps belong to the backfill **[F08-R15]** and must not raise this alert, or every un-backfilled day in the licence window pages the desk every night ⚠ **Never built under that name. As built 2026-10-13 by [DEC-180] (7) as `DayAheadPriceAlertJob`, inside the 30-minute tick: it raises `DAY_AHEAD_PRICES_MISSING` for today, and for tomorrow from 15:00 Amsterdam, and resolves it when the day is stored, when the day leaves the stored window, or once the day is past (the gap then shows as a missing day on the status read).** |
| `SavedCostRecalculationJob`, run by `SavedCostScheduleHost` | ⚠ **New 2026-10-13 [DEC-180] (6)** — every `SavedCosts:Interval` (default **15 s**), Worker | none (a schedule host, not a Hangfire queue) | Drains `metering.cost_recalc_request`: one customer, up to 31 days, one transaction, per-customer advisory lock, nearest day first; a failing unit is parked with its error and retried later. From 03:30 Amsterdam once a day it queues the check of the last 35 delivery days and one older month. As built 2026-10-13 by [DEC-180]: a tick runs up to 100 batches, and a batch is up to 31 days of one customer, fewer as the customer has more connections, aiming at 200 connection-days and taking at least one day |
| `DetectMissingMeteringDataJob` | daily 10:00 | `default` | Metering points silent beyond the threshold **[F02-R26]**. **BRP-agnostic [DEC-69]**: silence is measured per metering point against the expected cadence of the BRP it is assigned to, so a future BRP that batches changes the expectation, not the job |
| `FinaliseDeliveryDatesJob` | daily 04:00 | `default` | Marks dates `FINAL` after 10 working days **[F02-R23]**. ⚠ **Amended 2026-08-19 by [DEC-98]**: `FINAL` now means *no newer version **yet***, not *no newer version **ever***. Reconciliation data does arrive after the window, sometimes as a manual process **[DEC-60]**. The job no longer closes anything — it marks a date good enough to invoice — and a later version reopens it through the correction path **[DEC-99]** |
| `RebuildDailyPositionsJob` | daily 04:30 | `default` | Safety net for rollups missed by event-driven rebuilds |
| `EscalateUnconfirmedTradesJob` | every 15 min | `critical` | Alerts on `ACCEPTED` trades older than the threshold **[F05-R39]** |
| ~~`RetryOdooPushJob`~~ **`RetryBookkeepingPushJob`** | every 10 min | `integration` | ⚠ **Renamed and re-scoped 2026-08-19 by [DEC-88]**. ~~Retries invoices in `PUSH_FAILED`~~ — retries **draft invoices** and **energiebelasting ledger entries [DEC-74]** left in `PUSH_FAILED` after the inline ladder is exhausted. The stake changed with the name: a push that never lands means the customer has **no numbered invoice at all**, where before it meant the platform's own number had not yet reached the accounting system — §6 |
| `ReconcilePaymentsJob` | every 15 min | `integration` | Resolves payments stuck `INITIATED`/`PENDING` **[F07-R10]**. ⚠ **Narrowed 2026-08-19 by [DEC-105]**: **wallet top-ups only**. Invoice payments are matched in the bookkeeping program, which sees them on its own bank feed **[DEC-109]**, and never reach this job |
| **`MatchIncomingPaymentsJob`** | **every 15 min** | `integration` | **New 2026-08-19 — [DEC-106].** Reads the incoming-credit feed, matches each credit to an open deposit intent on the **platform-issued payment reference**, falls back to the company IBAN **[DEC-61]** when the reference is missing or mangled, credits the wallet and enqueues the "funds received" mail. An unmatched credit goes to an employee review list, never to a best-guess wallet: crediting the wrong wallet is unwindable only by hand, and **[DEC-84]** removes the amount bounds that would otherwise make a wrong match implausible. ⚠ **Which** feed it reads is **[OQ-93]** — the job is specified against a *normalised* credit (amount, value date, counterparty IBAN, description) so the feed stays an adapter choice |
| `DispatchNotificationsJob` | every minute | `notification` | Drains the outbox in priority order via SendGrid **[DEC-48]** — offer, ~~approval~~ and expiry notifications ~~ahead of invoices **[DEC-47]**~~ ⚠ **Amended 2026-08-19 by [DEC-89]**: there are no invoice mails in the outbox at all. The queue now mixes the offer clock with wallet alerts and deposit-received mail **[DEC-106]** — §1 |
| `MonthlyInvoiceRunJob` | 5th of the month, 02:00 | `reporting` | Monthly invoicing **[F10-R02]**. ⚠ **Amended 2026-08-19 by [DEC-99]**: it is a **batch, not a gate** — it no longer closes a month against later correction. See §2.2 |
| ~~`AnnualTrueUpJob`~~ | ~~20 January, 02:00~~ | ~~`reporting`~~ | ~~Previous-year true-up. ⚠ **Deferred with energiebelasting — [DEC-24]**. Tier crossings were its principal reason to exist; only the residual late-metering-correction role remains, and that has no live settlement path meanwhile~~ ⚠ **Split 2026-08-19**, not simply revived. Its two roles separate cleanly: tier crossings come back annually as **`AnnualEnergyTaxCloseJob`** **[DEC-74]**, and the late-metering-correction role becomes **continuous** as `CalculateCorrectionInvoiceJob` **[DEC-99]**, §3. The name retires because nothing is left that is both annual and a true-up; **[F10-R27..R33]** keep their IDs |
| **`AnnualEnergyTaxCloseJob`** | **20 January, 02:00** | `reporting` | **New 2026-08-19 — [DEC-74]**, reversing **[DEC-24]**. Computes energiebelasting **per EAN per calendar year** on net usage **[DEC-22]** against the versioned bracket table for that year, applies the **per-customer reduction or exemption** where one is configured — the minority who do not pay the standard rate, of whom growers are the named example — and pushes the result as a **ledger entry** to the bookkeeping program **[DEC-88]**. Where an EAN changed customer mid-year each period gets **50% of each bracket** — a straight half-and-half split of the annual tier boundaries, not a pro-rata by days **[DEC-74]**, closing **[OQ-77]**. Gated per customer on the year's dates being `FINAL` **[F10-R28]**; a customer failing the gate is **skipped with a reason**, never estimated. ⚠ Under **[DEC-98]** `FINAL` is not permanent, so this job is **re-runnable per (EAN, year)** and a later correction produces a **delta** ledger entry rather than a rewritten one. Whether the *vermindering* itself applies is **[OQ-96]** |
| `CreatePartitionsJob` | 1st of the month, 01:00 | `default` | Creates interval partitions three months ahead |
| `ExtendCalendarIntervalsJob` | 1 December, 01:00 | `default` | Materialises the next year's interval spine and peak membership |
| `PurgeExpiredIdempotencyKeysJob` | daily 05:00 | `default` | Housekeeping |
| `ArchiveOldMessagesJob` | weekly, Sunday 02:00 | `default` | Moves raw payloads to cold storage |

⚠ [DEC-182] (7), (12): master data has no job; the backfill is a staff action on the employee API.

⚠ **Settings of [DEC-180]⚠ **Amended 2026-11-24 by [DEC-224]: `DayAheadIngestion:RetryRecentIncompleteAfter` (default 1 h) is added.** , as built 2026-10-13.** `SavedCosts:Enabled`, `SavedCosts:Interval` (15 s), `:RunOnStartup` (off), `:MaxDaysPerBatch` (31), `:MaxConnectionDaysPerBatch` (200), `:MaxBatchesPerTick` (100), `:VerifyAtHour` and `:VerifyAtMinute` (3 and 30), `:VerifyRecentDays` (35) and `SavedCosts:MigratorBackfillSeconds` (120, read by the Migrator only); `DayAheadIngestion:RecheckDays` (7; at most 28; 0 switches the re-check off), `:RecheckAfter` (16:00), `:MissingAlertAfter` (15:00), `:RunRetentionDays` (90) and `:Provider` (empty).

### 2.1 Day-ahead timing — [DEC-36], and the backfill behind it — [DEC-75]

⚠ **Never built [DEC-169]. For the feed as built see §2 and [DEC-180] (7).**

The four-attempt 13:00 / 14:00 / 15:00 / 18:00 schedule existed because the publication time was
unknown; three of those four attempts were guesses that could only fail. **[DEC-36]** removes the
guessing: the NL curve arrives at **18:00 Europe/Amsterdam**, so there is one fetch and a retry
ladder behind it. **This round leaves that untouched.**

**18:05, not 18:00.** A fetch scheduled at the publication instant races the publication. Five
minutes costs nothing and removes a first attempt that is expected to fail — and an expected failure
in a business-critical job is how a real failure stops being noticed.

**Retry, and what counts as failure.** An incomplete curve is a failure, not a success: the job
verifies 92 / 96 / 100 intervals for the delivery date before it reports done **[F08-R06]**. Six
retries — 30 s, 2 m, 10 m, 30 m, 1 h, 2 h — put the last attempt at about **21:48**. The generic
`integration` ladder's 6-hour tail (§6) is wrong here in both directions: too slow to be useful and
too long to finish before the day it prices begins.

**Why the completeness check moves from 20:00 to 22:00.** It is the safety net for the fetch never
having run at all — job design rule 7 — so it has to sit **after the retry ladder is exhausted** and
**before the delivery day starts**. At 20:00 it would now fire while the fetch is still legitimately
retrying, and a recurring false alarm is an alert people learn to ignore. 22:00 is twelve minutes
after the last attempt and two hours before midnight, which is the window in which an employee can
still use the manual-entry route **[F08-R10]** before the day it prices begins. Anything later eats
that window; anything earlier alerts on a job that is still working.

**`BackfillDayAheadPricesJob` is a separate job, not a widened fetch — [DEC-75].** **[DEC-36]**
settled *when* the curve arrives; **[DEC-75]** settles that Montel's **history** is available, so
there is no backfill cliff and positions can be settled retrospectively. The two must not be the same
job, for three reasons that are each sufficient:

| Property | `FetchDayAheadPricesJob` | `BackfillDayAheadPricesJob` |
| --- | --- | --- |
| Trigger | Recurring, 18:05 daily **[DEC-36]** | **On demand for a requested date range** **[F08-R15]**, and automatically when a correction needs a day the platform never stored **[DEC-99]** |
| Queue | `integration` | `reporting` — it is bounded work measured in days, not one call |
| Retry ladder | 6 attempts ending ~21:48, because the day it prices starts at midnight (§6) | The generic `integration` ladder. Nothing downstream starts at midnight; a backfill that finishes tomorrow is still useful |
| Failure meaning | Tomorrow cannot be settled | A **past** month cannot be re-settled — visible, not urgent |

Everything else is shared on purpose: same storage, same versioning **[F08-R04]**, same completeness
check **[F08-R06]** **[F08-R15]**. A second code path for old days would be a second place for the
completeness rule to drift.

**The backfill is chunked one delivery day per unit of work, and takes the same mutex as the daily
fetch** (§7). Without the mutex a backfill range that happens to include *yesterday* races the 18:05
job for the same delivery day and both write a version; with it, one waits. Re-running a backfill is
safe because a re-fetched day creates a new version **only when the price differs** **[F08-R04]** —
version churn of identical rows would make the correction trail **[DEC-99]** unreadable.

**`EscalateUnconfirmedTradesJob` covers `ACCEPTED` only — deliberately.** A trade in
~~`AWAITING_APPROVAL` is not waiting on PeakPower and never reaches the "to confirm" queue [F05-R66]; it is waiting on the customer's second admin account, under its own clock, and `ExpireOffersJob` ends it. Adding `AWAITING_APPROVAL` here would page the desk about a trade it is not permitted to act on.~~ ⚠ **Struck 2026-10-12 by [DEC-179]:** the state is gone, so the sentence has no subject.

### 2.2 What this round takes off the schedule

The 2026-08-19 round moves invoicing mechanics — numbering, PDF rendering, the email, VAT, surcharges,
invoice payment matching and chargebacks — out of the platform and into the **bookkeeping program**.
Several jobs go with them. Some were in this catalogue; some were only ever implied by a feature
specification and are named here anyway, so that the removal is checkable rather than assumed.

| Job | Status | Driving decision and reason |
| --- | --- | --- |
| `EvaluateWalletThresholdsJob` | **Removed from §2** | **[DEC-90]**, reversing **[DEC-49]**. No thresholds exist to evaluate |
| `EvaluateWalletThresholdJob` (event-triggered twin) | **Removed from §3** | **[DEC-90]**. Same reason; a balance change now triggers nothing |
| `SettleInvoiceOnWalletJob` | **Removed from §3** | **[DEC-77]**, reversing **[AS-12]**. Delivery invoices are paid to the bank, never deducted from the wallet. The `INVOICE_DEBIT` entry type goes with the job |
| `EmailInvoiceJob` | **Removed from §3** | **[DEC-89]**. The bookkeeping program sends the invoice mail |
| Invoice PDF render | **Never built** | **[DEC-89]**, reversing **[DEC-46]**. It had no job row yet; it now never gets one. Branding of the document leaves platform control with it |
| Any surcharge/topup resolution or rating job | **Never built** | **[DEC-73]**, reversing **[DEC-35]**. The platform pushes **volume**; the bookkeeping program multiplies it by the topup fee. There is no surcharge tariff to resolve, so there is nothing to schedule |
| Any feed-in tariff resolution job | **Never built** | **[DEC-87]**, reversing the second half of **[DEC-44]**. Export is credited raw at the day-ahead price, so `MISSING_FEED_IN_TARIFF` and the month-skip it caused are gone |
| Any invoice payment-matching or chargeback job | **Never built** | **[DEC-105]**, **[DEC-85]**, **[DEC-109]**. Invoice payments and chargebacks are matched in the bookkeeping program from its bank feed. `MatchIncomingPaymentsJob` is **not** this job: it matches **wallet deposits only** **[DEC-106]** |
| `AnnualTrueUpJob` | **Split** | **[DEC-74]** takes the annual half, **[DEC-99]** makes the correction half continuous |

Net effect on the schedule: **two jobs removed, three added** (`MatchIncomingPaymentsJob`,
`AnnualEnergyTaxCloseJob`, and `BackfillDayAheadPricesJob` on demand), one renamed, and one split. The
work does not disappear — it moves across an integration boundary, which is why §6 gains a retry class
and **[OQ-69]** gets heavier.

### 2.3 The monthly run stops being a gate — [DEC-99], [DEC-98]

Before this round the 5th-of-the-month run was the moment a month became billable **and** the moment
it closed. A correction arriving afterwards flagged the invoice **[F02-R20]**, **[F10-R22]** and
waited for a January true-up that was itself deferred **[DEC-24]** — so in practice it waited for
nothing. Two decisions dismantle that:

- **[DEC-98]** removes the premise. PVNed *does* supply reconciliation data after the 10-working-day
  window, sometimes as a manual process. Any job that treated the window as final was building on a
  fact that turned out to be wrong — `FinaliseDeliveryDatesJob` is amended in §2 accordingly.
- **[DEC-99]** removes the gate. A correction is invoiced as a **delta, whenever it lands**, months
  after the month if that is when it arrives.

Four consequences for job design, none of them optional:

1. **The monthly run must be re-enterable, not merely retryable.** Idempotency per (customer, month)
   was already rule 1 in §5; it is now load-bearing rather than hygienic, because the same month can
   legitimately be calculated again a year later.
2. **The correction path is event-driven, not scheduled** (§3). A monthly sweep would add up to 30
   days of latency to a delta that is already late by construction. There is no `MonthlyCorrectionRun`.
3. **No materiality threshold [DEC-100].** Nothing is netted, batched or waived below a floor; the
   €25 default is removed rather than configured. ⚠ Cost, recorded because it is real: a €0,40
   correction produces its own draft, and every draft costs a human check in the bookkeeping program
   **[DEC-88]**. The number of correction drafts is bounded only by how often corrections arrive, and
   nothing in the platform limits that. If it becomes a problem the answer is a decision to batch,
   not a quiet threshold in a job.
4. **The run date stops being interesting.** The 5th **[F10-R02]** was chosen against the
   10-working-day window, which is what **[OQ-56]** was asking about. Under **[DEC-99]** the date only
   decides how much of a month is provisional on first issue — never whether the month can be
   corrected later. **[OQ-56]** closes on that basis, and the 5th stays.

## 3. Event-triggered jobs

| Trigger | Job | Queue |
| --- | --- | --- |
| PVNed webhook stored | `ProcessTimeSeriesDocumentJob` | `ingestion` |
| Interval version superseded | `RebuildDailyPositionJob` | `default` |
| Interval version affects an invoiced period | `FlagInvoiceForCorrectionJob` | `default` |
| ~~Trade entered `AWAITING_APPROVAL` **[DEC-33]**~~ | ~~`NotifyAwaitingApprovalJob` — **every active account except the acceptor [F05-R65]**~~ | ~~`notification`~~ ⚠ **Removed 2026-10-12 by [DEC-179]** — `NotifyAwaitingApprovalJob` was never built, and there is no such state. |
| ~~Trade approved or approval refused~~ | ~~`NotifyApprovalOutcomeJob`~~ | ~~`notification`~~ ⚠ **Removed 2026-10-12 by [DEC-179]** — no approval outcome. |
| Trade confirmed | `CreateBlockJob` + `InvalidatePositionCacheJob` | `critical` / `default` |
| Invoice finalised | `PushInvoiceToOdooJob` + `SettleInvoiceOnWalletJob` + `EmailInvoiceJob` **[DEC-47]** | `integration` / `critical` / `notification` |
| Wallet balance changed | `EvaluateWalletThresholdJob` | `critical` |
| Notification created | dispatch via the outbox | `notification` |
| Payment webhook received | `ProcessPaymentWebhookJob` | `critical` |

## 4. Scheduled-once jobs

| Trigger | Job | When |
| --- | --- | --- |
| Offer published | `ExpireSingleOfferJob` | At `expires_at` ⚠ **Replaced 2026-09-29 by [DEC-167]** — the 15 s sweep; there is no scheduled per-offer job in slice 1. |
| Offer published | `NotifyOfferExpiringSoonJob` | At `expires_at − 5 min` ⚠ **Deferred 2026-09-29 by [DEC-167]** — slice 3. |

Scheduling a job for the exact expiry moment gives second-level accuracy; the per-minute
`ExpireOffersJob` is the safety net if the scheduled job is lost. **Both** exist, and the accept
endpoint guards independently — three layers, because an offer that stays acceptable past its
deadline is a financial liability.

### 4.1 ~~Both scheduled jobs now cover `AWAITING_APPROVAL` — [DEC-33]~~

⚠ **Struck 2026-10-12 by [DEC-179].** This subsection said that acceptance does not move `expires_at`, that `ExpireSingleOfferJob` also expired an `AWAITING_APPROVAL` trade and released its reservation, that `NotifyOfferExpiringSoonJob` reminded the other admins, and that a job or a partial index that still filtered on `OFFERED` alone would leave a trade in `AWAITING_APPROVAL` for ever with the customer's balance locked behind it. With the state gone, both jobs cover `OFFERED` only (the sweep releases nothing, because nothing is held before acceptance), and the partial indexes are back to `OFFERED` too ([Database design §3.4.1](04-database-design.md)). The risk the section described is removed with the state. The heading keeps its number.


## 5. Job design rules

1. **Idempotent.** Every job may run twice. Keyed on a natural identifier, with a state check first.
2. **Resumable.** Long jobs (invoice runs, bulk ingestion) checkpoint progress and continue rather
   than restart.
3. **Bounded.** Batch sizes are configured, never "process everything found".
4. **Observable.** Every job emits start, end, duration, item counts and outcome, with the
   correlation id of whatever triggered it.
5. **Failure is explicit.** An exhausted job lands in the dead-letter view with its full context and
   a replay action **[F15-R22]**.
6. **No job holds a transaction open across an external call.** Ever.
7. **Business-critical jobs alert on non-execution**, not only on failure — a job that silently stops
   being scheduled is worse than one that throws.

## 6. Retry policy

| Job class | Attempts | Backoff | On exhaustion |
| --- | --- | --- | --- |
| Ingestion | 5 | 1 m, 5 m, 15 m, 1 h, 4 h | Dead letter + alert |
| Integration (outbound) | 8 | exponential, 30 s → 6 h | Dead letter + alert |
| **Day-ahead fetch [DEC-36]** | 6 | 30 s, 2 m, 10 m, 30 m, 1 h, 2 h | Alert; manual entry route **[F08-R10]**. Last attempt ~21:48 — §2.1 ⚠ **Never built; the built client makes at most 4 attempts per request and the tick asks again ([DEC-180] (7)).** |
| Notification | 5 | 1 m, 5 m, 30 m, 2 h, 8 h | Dead letter + alert |
| Critical (wallet, expiry) | 3 | 10 s, 30 s, 2 m | **Immediate page** |
| Reporting | 2 | 5 m | Alert; manual re-run |

**A SendGrid 4xx is not a retry [DEC-48].** An invalid address, a suppression-list hit or a rejected
sender is permanent: it dead-letters on the first response and surfaces the address, rather than
consuming five attempts over eight hours to produce the same answer. `429` and `5xx` are the retried
cases. Bounces and spam complaints arrive asynchronously on SendGrid's event webhook and mark the
address, so the next offer notification does not silently vanish into the same hole — which matters
more under **[DEC-63]**, where every active account is notified, and **[DEC-47]**, where the invoice
uses the same channel.

## 7. Concurrency control

```csharp
[DisableConcurrentExecution(timeoutSeconds: 3600)]
public sealed class MonthlyInvoiceRunJob { … }

// per-entity serialisation for supersession
[Mutex("interval-data:{0}:{1}")]
public sealed class ProcessTimeSeriesDocumentJob
{
    public Task Run(Guid meteringPointId, DateOnly deliveryDate) { … }
}
```

Two documents for the same metering point and date must not process concurrently, or supersession
races and both could end up `is_current`. The unique partial index in
[Database design](04-database-design.md) §3.2 would catch it, but catching it as a constraint
violation is worse than not racing.

**[DEC-38] makes this mutex the natural unit of concurrency.** PVNed sends one document per EAN per
day, so a document *is* a mutex key: 500 metering points are 500 independent keys, the `ingestion`
queue's 8 workers are the only limit on parallelism, and two workers contend only when one document
corrects another — the one case the mutex exists for. Under a daily batch the whole day's data would
have been a single unit of work and this lock would have serialised the entire ingestion path. See
[Database design §2.1](04-database-design.md) for the volume figures.

## 8. Scaling

The worker scales horizontally on queue depth. Hangfire's storage-level locking means adding
instances is safe with no coordination beyond the database.

| Signal | Action |
| --- | --- |
| `ingestion` depth > 500 for 5 min | Scale out |
| `critical` depth > 20 for 1 min | Scale out and alert |
| Any queue depth growing monotonically for 30 min | Alert — a poison message or a stuck dependency |

⚠ **The `ingestion` threshold is now a daily event, not an exception.** Under **[DEC-38]** a
500-metering-point portfolio pushes 500 documents in one window, so the queue crosses 500 every day
at PVNed's push time. Scaling out for the burst is the correct response — but the threshold must be
expressed against the metering-point count rather than left at a constant, or it stops distinguishing
"the daily push arrived" from "ingestion is stuck".

## 9. Timing map over a month

```mermaid
gantt
    title Recurring workload, one month
    dateFormat YYYY-MM-DD
    axisFormat %d

    section Daily
    Reconcile wallets 03:00        :done, d1, 2026-08-01, 31d
    Finalise delivery dates 04:00  :done, d2, 2026-08-01, 31d
    Rebuild rollups 04:30          :done, d3, 2026-08-01, 31d
    Threshold alerts 08:00         :done, d4, 2026-08-01, 31d
    Missing-data check 10:00       :done, d5, 2026-08-01, 31d
    Saved-cost check 03:30         :done, d6, 2026-08-01, 31d
    Day-ahead alert from 15:00     :done, d7, 2026-08-01, 31d
    Day-ahead re-check 16:00       :done, d8, 2026-08-01, 31d

    section Monthly
    Create partitions              :milestone, m1, 2026-08-01, 0d
    Monthly invoice run            :crit, m2, 2026-08-05, 1d
    Archive old messages           :m3, 2026-08-02, 1d
```

## 10. Open questions

| Ref | Question |
| --- | --- |
| [OQ-16] | Montel's delivery resolution, and whether history is available for backfill. **[DEC-36]** answers the arrival time only — a backfill would need a job of its own, and its depth limits how far back positions can settle |
| [OQ-56] | Is the 5th of the month the right invoice-run date, given PVNed's 10-working-day correction window? |
| [OQ-57] | Should the Hangfire dashboard be exposed at all in production, or should job control be surfaced through the employee portal only? |
