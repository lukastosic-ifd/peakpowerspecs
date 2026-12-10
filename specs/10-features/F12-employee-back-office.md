# F12 — Employee Back Office

**Portal:** employee · **Priority:** Must · **Phase:** 1–3 · **Size:** L

> ⚠ **The size is stale.** `L` was set before the 2026-08-19 round. That round removed four
> reference-data screens and added five surfaces (§1.1), one of which — the energiebelasting bracket
> table **[DEC-74]** — is the largest single back-office screen in the set. The net is larger, not
> smaller. Re-sizing and the requirement counts belong to
> [70-delivery/01-roadmap-and-phasing.md](../70-delivery/01-roadmap-and-phasing.md) and
> [README.md](README.md), which are not this document's to change; both are now out of date for F12.

---

## 1. Summary

The employee portal is where PeakPower runs the business. It is not a customer portal with extra
buttons: the work is different, the density is different, and the time pressure on the trade desk is
different from anything a customer experiences.

Much of its functionality is specified inside other features — trade pricing in
[F05](F05-energy-block-trading.md), wallet operations in [F06](F06-wallet-and-ledger.md), invoicing
in [F10](F10-invoicing-and-settlement.md). This document covers what is specific to the employee
experience: the operational home, reference data administration, cross-customer search, and
integration health.

### 1.1 What the 2026-08-19 round did to this surface

More of this document changed than of any other feature, because almost every decision in the round
either moved work **out** of the platform into the bookkeeping program or created a **manual step**
that an employee has to see and act on. Both land here.

| Surface | 2026-08-19 | Driven by |
| --- | --- | --- |
| **Energiebelasting brackets** — tier boundaries and €/kWh rates per calendar year, versioned, editable without a release — plus a **per-customer reduction or exemption** | **Gained.** The biggest new screen in the round | **[DEC-74]** reverses **[DEC-24]** |
| **BRP** reference data — endpoint, credentials, document format — and the assignment of metering points to a BRP | **Gained** | **[DEC-69]** extends **[DEC-21]** |
| **Withdrawal requests** awaiting manual payout | **Gained** | **[DEC-83]** reverses **[DEC-43]** |
| **Unmatched incoming payments** for wallet deposits | **Gained** | **[DEC-106]** amends **[DEC-58]** |
| ~~**Four-eyes mode per customer company**, with its admin accounts~~ | ~~**Gained** (and it replaces a screen, see below)~~ | ~~**[DEC-71]** replaces **[DEC-33]**~~ ⚠ **Removed 2026-10-12 by [DEC-179]** — there is no four-eyes mode; the admin accounts are still listed on the customer detail **[F12-R39]**. |
| **Markup percentage** on price indications, default 2% | **Gained** | **[DEC-80]** |
| **Manual entry of reconciliation data** after the correction window | **Gained** | **[DEC-98]** reverses **[DEC-57]**; **[DEC-60]** |
| Four-eyes **threshold** reference-data screen | **Lost.** There is no threshold, so there is no table | **[DEC-71]** |
| Surcharge / topup tariff screens | **Lost.** The platform pushes volume; the bookkeeping program multiplies it by the topup fee | **[DEC-73]** reverses **[DEC-35]** |
| Feed-in tariff maintenance | **Lost.** Export settles raw at the day-ahead price | **[DEC-87]** reverses the second half of **[DEC-44]** |
| Wallet threshold rules | **Lost.** The balance is visible, not monitored | **[DEC-90]** reverses **[DEC-49]** |
| Invoice **numbering** and **PDF generation** controls | **Lost.** Employees review a draft and push it; the bookkeeping program numbers, renders and sends | **[DEC-88]** reverses **[DEC-45]**; **[DEC-89]** reverses **[DEC-46]** |
| Cross-customer same-period warning on the desk | **Lost** | **[DEC-91]** amends **[DEC-50]** |
| Wallet manual adjustment / chargeback path | **Lost.** Chargebacks and reversals are the bookkeeping program's | **[DEC-85]** |

The shape of the change: **reference data shrank, worklists grew.** Three of the four screens removed
were places where an employee typed a number that a calculation later read. Two of the five added are
queues where an employee does something a machine cannot — pay a withdrawal by bank transfer, match a
payment that arrived without its reference. The remaining net cost is real and is not a wash: the
energiebelasting table alone is a versioned, per-year, per-tier editor with a per-customer override,
and it is on the invoice path, so it needs the same "cannot be changed retroactively" guard as the
peak calendar **[F12-R25]**.

## 2. Information architecture

⚠ **Redrawn 2026-08-19.** The previous map named surcharges as reference data, an annual true-up
under invoicing, and wallet adjustments; all three left the platform this round. The diagram below is
the post-round truth. The original is kept in prose immediately underneath rather than as a second
diagram, because two diagrams disagreeing is exactly the failure this note exists to prevent.

```mermaid
flowchart TB
    HOME["Operations home"]
    HOME --> DESK["Trade desk<br/><i>requests · offers · to confirm · balances</i>"]
    HOME --> CUST["Customers<br/><i>companies · accounts · admin flag<br/>EANs · BRP assignment · bank details</i>"]
    HOME --> WAL["Wallets<br/><i>balances · deposits · withdrawal requests<br/>unmatched incoming payments</i>"]
    HOME --> INV["Invoicing<br/><i>drafts · push status · returned numbers · correction invoices</i>"]
    HOME --> DATA["Data & integrations<br/><i>ingestion health · quarantine · manual entry · reconciliation</i>"]
    HOME --> REF["Reference data<br/><i>peak calendars · energiebelasting brackets<br/>BRPs · markup % · tickers</i>"]
    HOME --> ADMIN["Administration<br/><i>employees · roles · settings</i>"]
    HOME --> AUDIT["Audit log"]

    classDef hot fill:#7f1d1d,stroke:#dc2626,color:#fff
    classDef new fill:#14532d,stroke:#22c55e,color:#fff
    class DESK hot
    class WAL,REF new
```

What the previous version of this diagram said, and why each part of it is gone: reference data read
*"calendars · surcharges · tickers"* — surcharges left with **[DEC-73]**; invoicing read
*"runs · drafts · credit notes · true-up"* — the annual true-up became a continuous correction
invoice **[DEC-99]** and numbering left with **[DEC-88]**; wallets read
*"balances · deposits · adjustments"* — the manual adjustment path left with **[DEC-85]** and two
worklists arrived in its place **[DEC-83]**, **[DEC-106]**.

The trade desk is highlighted because it is the only screen with a clock running against it. It gets
its own top-level position and its own alerting, and it must be reachable in one click from anywhere.
**Wallets** and **Reference data** are marked as the two branches this round rebuilt: wallets gained
two worklists that did not exist, and reference data lost four tables — four-eyes thresholds (and, on 2026-10-12, the four-eyes mode itself **[DEC-179]**),
surcharges, feed-in tariffs, wallet thresholds — and gained three: energiebelasting brackets, BRPs
and the markup percentage.

## 3. Functional requirements

### Operations home

| ID | Requirement | MoSCoW |
| --- | --- | :--: |
| F12-R01 | The home screen shows live counters: open requests, offers awaiting response (with the soonest expiry), ~~**trades awaiting customer approval (with the soonest expiry)** [DEC-33] ⚠ Amended 2026-08-19 by [DEC-71] — the queue stands, but it is fed by the customer company's four-eyes mode, not by a threshold —~~ trades awaiting confirmation (with the oldest age), ~~wallets below threshold~~ ⚠ **Reversed 2026-08-19 by [DEC-90]** — there are no wallet thresholds to be below, failed integrations, invoice drafts pending review **[F12-R58]**, **withdrawal requests awaiting payout [DEC-83]**, **unmatched incoming payments [DEC-106]**. ⚠ **Deferred 2026-09-29 by [DEC-167]** — the home counters (and the dashboard banner and KPI) are not in slice 1; the trade desk's ~~four~~ three queues carry their own counts (⚠ four until 2026-10-12, [DEC-179]). The same goes for the soft lock and the desk filters. ⚠ **Amended 2026-10-12 by [DEC-179]:** the counter *trades awaiting customer approval* is struck with the queue; the home counters are otherwise unchanged. | Must |
| F12-R02 | Each counter links to a filtered working list. | Must |
| F12-R03 | Counters refresh without a page reload. | Must |
| F12-R04 | Items requiring action within a time window are visually ranked by urgency, not by creation order. | Must |
| F12-R05 | The home screen is role-aware: a trader sees the desk first, finance sees invoicing first. Under **[DEC-104]** the **operator** role sees integration and job health first — see **[F12-R62]**. | Should |

### Trade desk

| ID | Requirement | MoSCoW |
| --- | --- | :--: |
| F12-R06 | **Three** (was four) queues — **To price** (`REQUESTED`), **Awaiting customer** (`OFFERED`, counting down), ~~**Awaiting approval** (`AWAITING_APPROVAL`, counting down on the *same* clock) **[DEC-33]** ⚠ **Amended 2026-08-19 by [DEC-71]** — the queue and its clock are unchanged; what puts a trade in it changes from *value above a threshold* to *the customer company has four-eyes on*, **[DEC-71]**,~~ **To confirm** (`ACCEPTED`) — visible simultaneously. ⚠ **Built 2026-09-29 as [DEC-167]** — the four queues **To price** (oldest first, with age), **Awaiting customer** (by time left, red **under 5 minutes**), ~~**Awaiting approval** (by time left, **watch-only**)~~ and **To confirm** (aged from *ready since* = ~~approval time, else~~ accepted time; red **after 4 hours**). Counts are the true totals, never the page size. ⚠ **Amended 2026-10-12 by [DEC-179]:** **three** queues — To price, Awaiting customer, To confirm. The *Awaiting approval* queue and its clock are removed; the desk's categories and pills lose *Awaiting approval* (six, not seven). | Must |
| F12-R07 | New requests appear without a refresh, with an audible or visual cue that can be disabled per user. | Must |
| F12-R08 | Offers under 5 minutes remaining are highlighted; expired ones move out of the queue automatically. | Must |
| F12-R09 | Queues can be filtered by customer, shape, delivery period and value. | Should |
| F12-R10 | The desk shows total value at risk: sum of open offers, ~~**trades awaiting customer approval**,~~ *(struck 2026-10-12, [DEC-179])* and unconfirmed accepted trades. | Should |
| ~~F12-R34~~ | ~~The **Awaiting approval** queue shows per trade: customer, value, the account that accepted with their job title, the threshold that was applied ⚠ **Amended 2026-08-19 by [DEC-71]** — there is no threshold; the cell shows that the company's **four-eyes mode is on** instead, the number of accounts still eligible to approve ⚠ **Amended 2026-08-19 by [DEC-71]** — the number of **admin** accounts of that company still eligible to approve, since only an admin can, and a countdown to the offer's `expires_at`. It is a **watch** queue — no trader action is possible on it, which is the point: an unapproved trade is not yet PeakPower's to execute **[F05-R66]**. ⚠ **Built 2026-09-29 as [DEC-167]** — the card and the detail panel show *Accepted by {name} · {job title} · {n} admin(s) can approve*, with the countdown, from the acceptance event's snapshot. The queue is **watch-only**: approvals belong to the customer portal **[DEC-166]**.~~ ⚠ **Removed 2026-10-12 by [DEC-179]** — there is no *Awaiting approval* queue. | Must |
| ~~F12-R35~~ | ~~At pricing time the trade detail warns that the request's estimated value is above the customer's effective four-eyes threshold ⚠ **Amended 2026-08-19 by [DEC-71]** — at pricing time the trade detail shows that the customer company **has four-eyes on**, which under [DEC-71] is true for *every* trade of that company regardless of value, so the trader can quote a reaction window two people can actually meet **[F05-R58]**. A 30-minute default on a trade needing two signatures is the single most likely cause of a wasted round trip. The warning fires **more often** than it did under [DEC-33], not less: with no threshold there is no small trade that skips it. ⚠ **Built 2026-09-29 as [DEC-167]** — the trade detail shows that the company has four-eyes on at pricing time.~~ ⚠ **Removed 2026-10-12 by [DEC-179]** — the trade detail shows no four-eyes line at pricing time. | Must |
| F12-R36 | ~~The desk flags a customer with **fewer than two active accounts** whose request is above the threshold~~ ⚠ **Amended 2026-08-19 by [DEC-71]** — the desk flags a **four-eyes** customer with **fewer than two active admin accounts**: they cannot clear the control at all, and the trade will expire unapproved. [DEC-71] makes this rarer but not impossible — **[F12-R41]** refuses to *enable* four-eyes below two admins, yet an admin can be deactivated afterwards. The flag links to account administration so the trader can raise it with the customer before offering. ⚠ **Built 2026-09-29 as [DEC-167]** — the flag *"Four-eyes on, but only {n} active administrator(s) — an acceptance can never be approved."* links to the company's account administration. ⚠ **Amended 2026-10-12 by [DEC-179]:** the flag *four-eyes on, but only {n} active administrator(s)* is struck; there is no four-eyes. | Must |
| ~~F12-R37~~ | ~~The desk **warns when two or more customers have open requests or live offers for the same delivery period and shape** **[DEC-50]**, showing the other customers and the combined volume. It is a signal that concentration is building in one period, not a block — the trader decides what to do with it.~~ ⚠ **Reversed 2026-08-19 by [DEC-91]** — retired, not replaced. [DEC-91] amends [DEC-50]: *"It is okay if the customer requests the same period."* The cross-customer same-period warning is withdrawn and nothing takes its place; concentration is not something the desk is asked to surface. **The soft lock on a single request stands** and is the only collaboration cue the desk has — see the edge case in §6 and **[DEC-50]**. | ~~Must~~ Retired |

### Trade desk redesign — new 2026-09-30 **[DEC-167] (18)**

| ID | Requirement | MoSCoW |
| --- | --- | :--: |
| F12-R67 | ⚠ **Designed 2026-09-30 by [DEC-167] (18)** — the **Trade desk is restyled** to the prototype's Trade desk (`trading-poc`, `back-office-portal.html`) and to UI/UX practice, keeping the ~~**four**~~ **three** columns and the data. **Board:** each column is a rounded card with a title, a subtitle (*3 requests*, *5 offers counting down*, *2 accepted, awaiting execution*) and a **count badge** (To price amber, Awaiting customer purple, ~~Awaiting approval blue,~~ To confirm red); columns scroll independently and an empty one shows a quiet empty state. **Item card:** the reference in blue monospace and a **time pill** (age in queue for To price and To confirm, amber past 1 h and red past the 4 h rule on To confirm; the live countdown for the two offer columns, red under 5 min, amber under 15 min, otherwise neutral); the company in bold, *Shape · Period · power MW*; MWh (To price) or the value incl. VAT at the right; an action link (*open to price →*, *view offer →*, ~~*watch approval →*,~~ *confirm or fail →*); an **urgent card** (under 5 min left, or past the 4 h rule) is tinted red; the whole card is one link with visible keyboard focus. **To confirm** cards carry inline **Confirm** and **Mark failed** buttons, and neither moves money on one click: Confirm opens the existing step (optional external reference, actual market price) and Mark failed the reason step (reason required). The note *Offers under 5 minutes are highlighted. Expiry is decided server-side…* stays under the board. **Detail:** two columns. Left, *The request* (direction, shape, period, submitter and a *Requested by* chip with name, job title and phone, and the **email on hover** or as a line [F05-R45]), the covered connections (name and EAN, no per-connection MW), a total row (*Total requested {power} MW · {MWh} MWh*, with a *Whole MW* pill) and the customer's note. Right, three cards: *Market reference* (indication at submission and now, raw, amber when moved), *Wallet check* (settled, reserved, available, and *Sufficient for* or *Short by* an amount measured against the **deposit**) and *Make an offer* (price, window, *Offer value (ex VAT)*, *Total incl. 21 % VAT*, *Reserved on acceptance — deposit {pct} %*, *expires HH:mm*, **Publish offer**, and **Decline** with a reason); the terminal states show their resolution, the timeline card uses the customer-side History style; the other states use the same card style (withdraw, ~~watch-only approval,~~ confirm or fail, the settlement). The **Balances** view takes the same card and table styling, its behaviour unchanged. The prototype's position chart is not carried over ⚠ **Amended 2026-10-12 by [DEC-179]:** the board has **three** columns (To price, Awaiting customer, To confirm); the *Awaiting approval* column, its blue badge, the *watch approval →* link and the watch-only approval block are removed. ⚠ **Amended 2026-10-13 by [DEC-180] (10): the card line is Shape · Period · power in kW, with kWh on To price; the total row is Total requested {power} kW · {kWh} kWh; the price field takes €/kWh (above 0, below 10, at most 5 decimals); the card's amount incl. VAT is the served totalInclVat, not a product of volume and price. The Whole MW pill is removed, a default taken ([DEC-180] (15)(h)).** ⚠ **Amended 2026-10-14 by [DEC-181]: the volume is labelled kW: To price shows `{volume} kW` and the total row `Total requested {power} kW · {volume} kW`.** | Should ⚠ **Amended 2026-10-27 by [DEC-190] (6):** the list and the detail show the **direction** (Buy or Sell) on every trade; for a SELL the *Market reference* shows the **Sell indication**, the offer form reads *Price PeakPower pays*, and *Wallet check* is measured against the collateral. The Balances desk lists no SELL |

> ⚠ **As built 2026-10-01 by [DEC-170] (12)–(15) — the back office in the customer portal's format.** **Trade desk list:** seven pills with counts (*All · To price · Offer out · ~~Awaiting approval ·~~ To confirm · Confirmed · Closed*, default All, `?category=`) *(⚠ six since 2026-10-12, [DEC-179])* replace the state select; the table has a **dark head** and two-line cells (Reference and created date; Company, showing the trade name, then the requester (`RequestedByName` on the desk card, which also carries `Direction`); Product code and *Base month*; Direction; Volume in ~~MWh and MW/h~~ kWh and kW; ⚠ **[DEC-176] (6): MW, not MW/h** ⚠ **[DEC-180] (10): Volume in kWh and kW; Price per kWh with 5 decimals.** ⚠ **[DEC-181]: the volume is labelled kW.** Price; Value) and a dotted status badge with desk wording (*To price*, *Offer out*, ~~*Awaiting approval*,~~ *To confirm*, *Confirmed*, *Closed: {reason}*). **Needs your action:** at the top of the board and of the list, up to three cards (`REQUESTED` *Price request* with *Make offer*, `ACCEPTED` *Accepted — confirm* with *Confirm trade*), the oldest request or soonest confirm deadline first, then *and n more*; the buttons open the desk detail with `?action=offer|confirm`, which opens or focuses the offer form or the confirm step **once and never posts by itself**. **Balances** (*All · Due soon · Overdue*) and the **Withdrawal desk** (*To pay · ~~Awaiting approval ·~~ Paid · Closed · All*) take the same pills with counts, the dark head and dotted badges. Operators, BRP, the message log and the customer list take dotted badges and right-aligned mono number columns, and customer-list rows are links; **the dark head stays on trade and money tables**. Every screen prints the **unspaced EAN** (`ean` or `displayLabel`; `eanDisplay` is not rendered). The sign-in pages are covered in [F13](F13-identity-and-access.md).

### Deposit and balances — new 2026-09-30 **[DEC-167] (17)**

| ID | Requirement | MoSCoW |
| --- | --- | :--: |
| F12-R64 | **Commercial terms.** The customer detail has a **Commercial terms** card with **Deposit on bought blocks**: the current percentage (default 20) and an **Edit** form taking 0–100 with at most two decimals. Confirm text: *"Applies to trades accepted from now on; trades already accepted keep their deposit."* Saving calls `PUT /customers/{id}/commercial-terms`, which writes an audit record with the before and after values. **Only the back office changes it** — the customer portal shows the percentage to the customer but has no control for it. | Must |
| F12-R65 | The trade detail shows the settlement: deposit (percentage, amount, on hold / applied / released), balance (amount, due date, scheduled / due soon / overdue / paid, and *paid automatically* or *paid by the customer*) and the payment window. | Must ⚠ **Amended 2026-10-27 by [DEC-190] (6):** for a SELL the settlement panel shows the **collateral** (percentage, amount, *held* or *released*), the **proceeds** credited at confirm and the **release date** (delivery end plus the job's next run); it has no balance, due date or payment window |
| F12-R66 | ⚠ **Amended 2026-11-24 by [DEC-224]: the Balances view and `GET /trade-desk/balances` are removed.** **Balances** — a view in the Trade desk section over `GET /trade-desk/balances`: every company's confirmed trades whose balance is unpaid, with **Due soon** and **Overdue** filters that show their counts, overdue rows in red, and each row linking to its trade. Columns: company, reference, period, balance amount, due date, state and the company's available balance (whether the automatic collection can take it). **View only — no money action**: an overdue balance is flagged, never cancelled, and PeakPower settles it with the customer outside the portal. | Must |

### Cross-customer search

| ID | Requirement | MoSCoW |
| --- | --- | :--: |
| F12-R11 | A single search box resolves company name, KvK, **account name or username**, EAN, trade reference, invoice number, payment reference and wallet reference. ⚠ **Amended 2026-08-19**: the *invoice number* it searches on is the one **returned by the bookkeeping program** **[DEC-88]** — the platform no longer mints one, so a draft that has not been pushed is findable only by customer and period, and the *payment reference* is the platform-issued deposit reference **[DEC-106]**, which is the key the unmatched-payments worklist **[F12-R56]** matches on. ⚠ **Deferred in part 2026-09-29 by [DEC-167]** — searching by **trade reference** is not in slice 1; the desk's all-trades list filters by state and pages instead. | Must |
| F12-R12 | Results are grouped by type and go straight to the object. | Must |
| F12-R13 | Recently viewed objects are offered as shortcuts. | Should |

### Customer accounts

| ID | Requirement | MoSCoW |
| --- | --- | :--: |
| F12-R14 | The customer detail page lists the company's accounts with name, job title, email, phone, status, created-by and last sign-in **[F01-R22]**. | Must |
| F12-R15 | A trader or admin can create an account, edit its details, resend its invitation and deactivate it **[F01-R10..R18]**. | Must |
| F12-R16 | Creating an account warns if the username is already taken, without revealing which company holds it. | Must |
| F12-R17 | Deactivating the last active account of a company requires explicit confirmation and a reason **[F01-R19]**. | Should |
| F12-R18 | A list of stale invitations — `INVITED` for more than 14 days — is available so onboarding does not quietly stall. | Should |

### ~~Four-eyes administration~~ — new 2026-08-19 **[DEC-71]**, removed 2026-10-12 **[DEC-179]**

~~**[DEC-71]** replaces **[DEC-33]**. Four-eyes stops being *"any trade above €X needs a second signature"* and becomes *"this customer company runs in four-eyes mode"*. The one thing the back office must get right here is the boundary: it **configures and observes** the control; it never **exercises** it.~~ ⚠ **Struck 2026-10-12 by [DEC-179]:** there is no four-eyes, so the back office has nothing to configure, observe or refrain from exercising. What stays of this section is the customer detail's list of accounts and the last-account deactivation warning **[F12-R17]**, below.

| ID | Requirement | MoSCoW |
| --- | --- | :--: |
| F12-R39 | The customer detail page shows ~~the company's **four-eyes mode** (on/off) and~~ lists its **admin accounts** ~~— the accounts that can approve or decline —~~ alongside the ordinary account list **[F12-R14]**. ~~An account's **admin** flag is set and cleared here, by a PeakPower employee **[DEC-16]**, **[DEC-71]**.~~ ⚠ **Corrected 2026-09-10: there is no admin flag.** An account's **`membershipRole`** (`admin`, `trader` or `viewer`) is set and changed here instead, still by a PeakPower employee, through the **same edit** that changes name, job title, phone and email — not a separate control (`AccountEndpoints.cs:40`, the `ChangeRole` call at `:198` @ debadda0). ⚠ Unlike the customer's own `PATCH /company/memberships` [api-contracts §2.7], **this edit enforces no admin-floor check** — nothing here refuses a change that would leave a company with no admin. ⚠ **Amended 2026-09-23 by [DEC-157]:** the edit **now refuses a demotion that would drop the company below its admin floor** (~~two active admins for a four-eyes company,~~ one for every company), race-safe — the back-office twin of the customer `PATCH /company/memberships` and of the [DEC-154] remove-from-company floor; the "enforces no admin-floor check" statement is closed. Deactivating an account that would remove the company's last active account is handled separately and is **warned, not refused** **[F12-R17]**. ⚠ **Amended 2026-10-12 by [DEC-179]:** the admin-floor warning on deactivation (**[F12-R43]**) is struck. ~~⚠ **Built 2026-09-29 by [DEC-166]: the mode is read-only here, and that is now the whole of the back office's part in it.** The customer detail page shows *Four-eyes: On* or *Off* and *Set by the company's admins in the customer portal.*, plus *Turning off requested — waiting for a second admin.* while a request is pending (`FourEyesEnabled` and `FourEyesDisablePending` on the employee's customer detail).~~ ⚠ **Amended 2026-10-12 by [DEC-179]:** the customer detail lists the company's accounts with their `membershipRole`; the *Four-eyes: On/Off* line, the *turning off requested* line and `FourEyesEnabled` / `FourEyesDisablePending` are removed, and the demotion floor is **one** active admin for every company. | Must |
| ~~F12-R40~~ | ~~An employee can **enable** or **disable** four-eyes for a company. The change is audited with actor, timestamp and before/after **[DEC-17]**, and takes effect for actions started after it — a trade already `AWAITING_APPROVAL` is not released by switching the mode off. ⚠ **Reversed 2026-09-29 by [DEC-166].** An employee can **no longer** enable or disable four-eyes: `POST /api/v1/customers/{id}/four-eyes` is deleted. The company's own admins turn it on (immediately) and, with a **different** admin's approval, off, in the customer portal; each change is audited with the acting account **[F01-R42]**. The forward-only effect survives — a withdrawal already `AWAITING_APPROVAL` still needs its second admin after the mode goes off. ⚠ **2026-09-29 [DEC-167]** — reversed by **[DEC-166]**: the toggle and its employee-side audit are gone from the back office; the customer-side audit rows are the record, and trading adds none.~~ ⚠ **Removed 2026-10-12 by [DEC-179]** — no enable or disable exists anywhere. | Must |
| ~~F12-R41~~ | ~~Enabling four-eyes for a company with **fewer than two active admin accounts is refused**, with an explanation and a link to account administration. One admin cannot be a second pair of eyes for themselves, so the control would be unsatisfiable and every sensitive action would hang until it expired. ⚠ **Reversed 2026-09-29 by [DEC-166]** — for the back office: there is no enable to refuse. The same rule is now the customer's own **Turn on four-eyes**, refused with a `409` and the count **[F01-R43]**.~~ ⚠ **Removed 2026-10-12 by [DEC-179]** — there is no four-eyes to enable. | Must |
| ~~F12-R42~~ | ~~The back office **observes** the four-eyes trail — pending, approved, declined, expired, with both accounts and both timestamps — and offers **no action on it**. There is no approve button, no decline button and no override anywhere in the employee portal **[DEC-71]**, **[F05-R66]**. ⚠ **Sharpened 2026-09-29 by [DEC-166]:** with the toggle gone, the back office can neither exercise nor configure the mode. The **awaiting-customer-approval** rows on the Withdrawals desk are shown and are read-only. The trail of a mode change is written as audit rows, but the back office's Audit viewer is not built yet, so it has no view of it.~~ ⚠ **Removed 2026-10-12 by [DEC-179]** — no four-eyes trail exists to observe; the trade timeline and the audit log keep the past approvals as history. | Must |
| ~~F12-R43~~ | ~~Deactivating an admin account that would leave a four-eyes company with fewer than two active admins, or a company with no active admin, warns explicitly and requires confirmation and a reason.~~ ⚠ **Struck 2026-10-12 by [DEC-179]:** the four-eyes trigger goes with the mode, and the *no active admin* trigger was never built: the platform keeps only the **last-active-account** trigger **[F12-R17]**. Deactivation warns, with confirmation and a reason, only when it removes a company's last active account; the floor of one admin is enforced on demotion and removal **[DEC-157]**, not on deactivation. If the owner wants a warning for deactivating a company's last admin, it is a new platform requirement to raise, not a rule today. | Must |

### Reference data

| ID | Requirement | MoSCoW |
| --- | --- | :--: |
| F12-R19 | Admins can manage peak calendars, including the weekday rule, the window and the excluded-date list per year **[DEC-14]**. The screen ships with the **[DEC-19]** answer as its default: weekday rule **Mon–Fri**, window **at or after 08:00 and strictly before 20:00** `Europe/Amsterdam`, and `excluded_dates[]` **empty** — public holidays are not excluded. The exclusion list stays editable so that answer can change without a release, which is the whole point of [DEC-14]. | Must |
| F12-R20 | Admins can load and view energiebelasting tariff tables per commodity per year. Editing an already-used tariff is blocked; a new version is created instead. ~~**Deferred by [DEC-24]** (was Must) — EB is out of scope for now, so no tariff is loaded and the screen is not built. `billing.energy_tax_tariff` stays in the model, unpopulated, so the screen and the calculation return together.~~ ⚠ **Reversed 2026-08-19 by [DEC-74]** — energiebelasting is back in scope and this screen is built. The deferral is withdrawn, the MoSCoW returns to **Must**, and `billing.energy_tax_tariff` is populated rather than left empty. The requirement is **superseded in detail** by **[F12-R44]**…**[F12-R47]**, which say what "tariff table" now means: **brackets**, not a single rate. Kept as the parent row because the audit and retroactivity rules **[F12-R24]**, **[F12-R25]** attach to it. | ~~Deferred~~ **Must** |
| ~~F12-R21~~ | ~~Finance can manage surcharges **[F09](F09-surcharges.md)**.~~ ⚠ **Reversed 2026-08-19 by [DEC-73]** — retired. [DEC-73] reverses [DEC-35]: the platform computes and pushes **volume**, and the bookkeeping program multiplies it by the topup fee. There is no surcharge tariff to maintain, no resolution order to configure and no invoice line 4 to preview. ⚠ The **feed-in tariff**, which [DEC-44] put on the same screens under the same rules, is retired with it by **[DEC-87]** — export settles raw at the day-ahead price and there is no feed-in rate at all. See [F09](F09-surcharges.md), whose owner carries the same reversal. | ~~Must~~ Retired |
| F12-R22 | Traders and admins can manage Montel product/ticker mapping **[F04](F04-price-indications.md)**. Extended 2026-08-19: the same screen carries the **markup percentage** **[F12-R48]**, **[DEC-80]**. | Must |
| ~~F12-R23~~ | ~~Finance and admins can manage wallet threshold rules **[F11](F11-notifications.md)**.~~ ⚠ **Reversed 2026-08-19 by [DEC-90]** — retired. [DEC-90] reverses [DEC-49]: there are no warning or critical balance amounts, because *"the customer can only trade within his balance"*. The balance is **visible**, not **monitored**; the pre-trade check **[DEC-41]** is the only thing that reads it for a decision. `wallet_threshold_rule` and its screen go with it. | ~~Must~~ Retired |
| F12-R24 | Every reference-data change is audited with before/after values, and shows which future calculations it will affect. This now includes the energiebelasting brackets **[F12-R44]**, the per-customer reduction **[F12-R46]**, the markup percentage **[F12-R48]** and BRP configuration **[F12-R49]**. | Must |
| F12-R25 | A reference-data change that would affect an already-invoiced period is blocked with an explanation. ⚠ **Amended 2026-08-19 by [DEC-88]**: "already-invoiced" is no longer a state the platform owns. A period counts as invoiced once its draft has been **pushed and a number returned** by the bookkeeping program **[F12-R59]**. A period whose draft is calculated but not yet pushed is still open, and is recalculated rather than blocked **[F10-R14]**. ⚠ **Cost, recorded**: the guard now depends on an integration having answered. If the push status is unknown, the block is applied — the safe direction — and the reason given says so. | Must |
| ~~F12-R38~~ | ~~Finance and admins can manage **four-eyes thresholds** **[DEC-33]**, **[F05-R50]**: scope (`GLOBAL_DEFAULT` or a specific customer), amount in EUR VAT-exclusive — with an explicit *never require approval* option distinct from leaving it blank — `valid_from`, `valid_to` and a note. Overlapping periods for the same scope are rejected, and a change never affects a trade already accepted **[F05-R54]**. ⚠ The screen ships with no rows, because [DEC-33] does not state a value. Until one is in force, acceptance is refused with a configuration error and the operations home raises a reference-data alert **[F05-R53]** — the platform does not guess a default in either direction.~~ ⚠ **Reversed 2026-08-19 by [DEC-71]** — retired. [DEC-71] replaces [DEC-33] with a **per-company mode and no threshold**, in euros or in megawatts, so there is no threshold table, no scope resolution, no validity periods and no empty-screen problem. Replaced by **[F12-R39]**…**[F12-R42]**. ⚠ This is the one unambiguously *good* piece of news in the round for this document: the screen that could not ship — because [DEC-33] never named a value, so acceptance would have been refused outright **[F05-R53]** — is the screen that no longer needs to exist. | ~~Must~~ Retired |

#### Energiebelasting brackets — new 2026-08-19 **[DEC-74]**

**[DEC-74]** reverses **[DEC-24]**. Energiebelasting is calculated by the platform, per EAN, per
calendar year, on net usage **[DEC-22]**, and the result is **pushed as a ledger entry** to the
bookkeeping program **[DEC-76]**, **[DEC-107]** — the platform does not put it on an invoice line it
numbers itself **[DEC-88]**. What lands in the back office is the data the calculation reads.

The source is explicit about why this is a screen and not a constant: *"we need to be able to change
those prices"*. Rates change by ministerial decision on a calendar-year boundary and the platform
must follow without a release. That is the whole justification for the versioning below.

| ID | Requirement | MoSCoW |
| --- | --- | :--: |
| F12-R44 | Finance and admins can maintain the **energiebelasting bracket table**: per **calendar year**, an ordered set of tiers, each with a **lower bound** and **upper bound** in kWh and a **rate in €/kWh** **[DEC-74]**. The top tier has no upper bound. Rates are held to the precision the published tariff uses, not rounded to cents. | Must |
| F12-R45 | The bracket table is **versioned, never edited in place**. A saved version is immutable; a change creates a new version with a `valid_from` and the acting employee **[DEC-17]**. A version that has been read by a completed calculation can never be altered, only superseded — the same rule **[F12-R20]** always carried. Editing is available **without a release** **[DEC-74]**; that is the point of the screen. | Must |
| F12-R46 | A **per-customer reduction or exemption** can be recorded: no reduction (the default and the ~90% case), a **percentage reduction applied per bracket**, or a full exemption, with `valid_from`, `valid_to`, a mandatory reason and a reference to the ruling or certificate that justifies it. The source names growers as the example. It is per customer, not per EAN, unless the customer detail says otherwise. | Must |
| F12-R47 | Before a bracket version is saved, the screen **validates the table and shows its blast radius**: tiers must be contiguous with no gap and no overlap, bounds ascending, the year fully covered; and the preview names how many customers and EANs the version will affect and from when. A wrong boundary here silently mis-taxes every EAN for a year, which is why this validation is a Must and not a nicety. | Must |
| F12-R48 | Traders and admins can maintain the **markup percentage** applied to a quoted price indication **[DEC-80]**, **[F04-R04]**: a percentage, **default 2%**, settable, versioned like any other reference data, and never a compiled constant. Indications are shown as *quote + markup*, never raw. ⚠ The markup is now the platform's **only** margin instrument — [DEC-73] took the surcharge out — so a wrong value here is a direct margin error with nothing downstream to catch it. ⚠ Which side of the market is marked up (bid per [DEC-80]'s comment, ask per [OQ-23]'s answer) is carried on **[OQ-23]** and must be settled with the ticker symbols before the screen ships. | Must |

#### BRP administration — new 2026-08-19 **[DEC-69]**

**[DEC-69]** turns the metering-data source into configurable reference data. PVNed is the first BRP,
not the only one, and the PVNed webhook and parser become **one adapter behind a port** rather than
the ingestion pipeline itself. Raw-payload persistence, versioning **[DEC-07]** and quarantine stay
BRP-agnostic in the pipeline **[F02](F02-metering-data-ingestion.md)**.

| ID | Requirement | MoSCoW |
| --- | --- | :--: |
| F12-R49 | Admins can add, edit and deactivate a **BRP**: name, **endpoint**, **credentials**, **document format / adapter**, and the direction and trigger of the exchange **[DEC-69]**. Credentials are write-only in the UI — they can be replaced, never read back — and their rotation is audited like any other reference-data change **[F12-R24]**. | Must |
| F12-R50 | A **metering point is assigned to a BRP** **[DEC-69]**, on the EAN detail screen and in bulk from a customer's EAN list. A metering point with no BRP cannot receive data and is listed as a configuration error on the ingestion health view **[F12-R26]**. Reassignment is forward-only and does not rewrite the BRP recorded on already-ingested versions. | Must |
| F12-R51 | The integration status panel **[F12-R29]** is **per BRP**, not a single "PVNed" tile. Adding a BRP adds a tile; it is not a code change to the panel. | Should |

### Data & integrations

| ID | Requirement | MoSCoW |
| --- | --- | :--: |
| F12-R26 | An ingestion health view shows per metering point: last data date, data state per recent day, and gaps. Extended 2026-08-19: it also lists metering points with **no BRP assigned** **[F12-R50]**, which are a configuration error rather than a gap. | Must |
| F12-R27 | A message log lists inbound ~~PVNed~~ **BRP [DEC-69]** messages with status, and allows viewing the raw payload and replaying **[F02-R27]**. ⚠ **Amended 2026-08-19 by [DEC-69]** — the log is filtered by BRP and shows which one a message came from. PVNed is one row in that filter, not the whole log. | Must |
| F12-R28 | A quarantine view lists series that could not be attached, with a one-click resolve once the EAN is registered. | Must |
| F12-R29 | An integration status panel covers ~~PVNed~~ **each configured BRP [DEC-69]**, Montel, ~~the payment provider~~, ~~Odoo~~ **the bookkeeping program [DEC-88]** and email: last success, error counts, current state. ⚠ **Amended 2026-08-19.** Three changes: PVNed becomes one tile per BRP **[F12-R51]**; **no payment provider is chosen [DEC-86]**, so that tile exists only once one is, and the incoming-payment feed it is replaced by is undecided **[OQ-93]**; and Odoo becomes "the bookkeeping program", which under [DEC-88] and **[DEC-89]** is now on the **critical path for issuing an invoice at all** — its tile is a P1 signal, not an informational one. ⚠ **[DEC-180] (7): the day-ahead feed has its own status panel [F12-R69]; Montel here is the forward-price feed.** | Must |
| F12-R30 | Employees can trigger a manual poll or retry per integration. ⚠ **[DEC-180] (7): not for the day-ahead feed. It has no "Fetch again" button.** | Should |
| F12-R52 | An employee can **enter reconciliation data manually** for a (metering point, period) after the 10-working-day correction window has closed **[DEC-98]**, **[DEC-60]**. ⚠ **[DEC-98] reverses [DEC-57]**: reconciliation data *does* arrive after the window, sometimes as a document on the feed and sometimes as a manual process — *"This can also be a manual process"* — so the window stops being the end of the correction story. Entry reuses the manual-entry path **[F02-R36]**…**[F02-R38]**: whole-day, flagged as manual, with the entering employee and a mandatory reason, and the flag propagates to every downstream figure **[F02-R37]**. A manually entered reconciliation supersedes the prior version and, under **[DEC-99]**, produces a **correction invoice draft for the delta [F12-R60]** — at any time, however late. | Must |
| F12-R69 | ⚠ **New 2026-10-13 by [DEC-180] (7).** The Data & feeds screen shows a **day-ahead feed** panel from `GET /api/v1/data-health/day-ahead`: latest delivery day stored, days missing, last success, last failure with its reason, last price change; and with them tomorrow, the overdue days (open alerts), the source and whether the Worker is late. Any signed-in employee. It has no action. A read that fails costs only its own panel. ⚠ **Amended 2026-12-10 by [DEC-231]: the page is no longer one scroll of panels; see F12-R81.** | Must |
| F12-R70 | ⚠ **New 2026-10-13 by [DEC-180] (15)(f).** The same screen shows the **cost recalculation** from `GET /api/v1/data-health/saved-costs`: what is waiting, what is failing, whether the triggers are in place, and the last nightly check. A default taken, to be confirmed by the product owner. | Should |

### EDSN connection register — new 2026-10-15 **[DEC-182]**

| ID | Requirement | MoSCoW |
| --- | --- | :--: |
| F12-R71 | ⚠ **New 2026-10-15 by [DEC-182] (6).** The add-customer wizard's connection step and the attach form search EDSN by EAN or address; a picked result fills the EAN, the grid operator, the capacity and the address; ~~which staff may change before saving~~ ⚠ **As built ([DEC-182] (6), (17)(v)): only the attach form shows them and lets staff change them before saving; the wizard takes them from EDSN without showing them, and they are changed afterwards on the Edit form.** A result held by a PeakPower company today names it and cannot be attached. Gas and small-scale results cannot be attached. | Must |
| F12-R72 | ⚠ **New 2026-10-15 by [DEC-182] (6).** Staff may type an EAN instead. When EDSN does not find it, cannot be reached or is not configured, the attach says so and attaches it only on a second, explicit request, marked "Not verified by EDSN" on the customer's connections. | Must |
| F12-R73 | ⚠ **New 2026-10-15 by [DEC-182] (9), (10).** The customer connections card shows each connection's status (Pending, Active, Ending, Ended), the "Not verified by EDSN" mark on **open** connections only (an ended connection shows none; connections that existed before [DEC-182] start with it and lose it only when the backfill verifies them, and the backfill verifies only open connections EDSN knows as large-scale electricity, so an open one EDSN does not know, or knows as gas or small-scale, keeps it), and "See details", which opens the EAN-detail popup with EDSN's support facts (holder, item, mutation type, dossier, items, pages read, fetched). ~~⚠ **Final review 2026-10-16 ([DEC-182] (5), (17)(t)):** for an `ACTIVE` company that staff have not approved, the card also says "Not approved for adding connections yet" and offers an **Approve** button (`POST /api/v1/customers/{id}/approval`; after it, "Approved by staff on {date}"); a company that signed up through the portal is active but not approved until staff press it, or make the company active in the back office, and meanwhile cannot add a connection itself (staff attach for it).~~ ⚠ **Amended 2026-10-20 by [DEC-182] (21)(b): removed.** The card has no approval notice, no Approve button and no "Approved by staff on" line, and the back office has no approval route; a company whose status is ACTIVE adds connections itself. | Must |
| F12-R74 | ⚠ **New 2026-10-15 by [DEC-182] (8), (12).** The Data & feeds screen refreshes the grid-operator names on demand and fetches the EDSN details of every open connection in batches until none remain. ⚠ **Final review 2026-10-16:** a batch waits for EDSN at most 40 seconds and keeps what was answered; its result counts verified, not found, not supported (EDSN knows the EAN as gas or small-scale: the connection stays unverified) and failed, and what remains. | Must |

### Withdrawal requests — new 2026-08-19 **[DEC-83]**

**[DEC-83]** reverses **[DEC-43]**. A customer can get money out of the wallet again, and the payout is
a **manual bank transfer** made by an employee — *"Customer asks for withdrawal, we get a message and
pay it out manually"*. There is no payment-provider payout, no automation and, deliberately, **no
invoice** for a withdrawal or a deposit (OQ-68). The platform's job is to make sure the request, the
~~approval~~ and the debit are all recorded, and that nothing is paid twice.

| ID | Requirement | MoSCoW |
| --- | --- | :--: |
| F12-R53 | A **withdrawal request worklist** shows every request awaiting payout: customer, amount, requested by, requested at, age, the destination **bank account on the customer record [DEC-61]**, current wallet balance, ~~and four-eyes state where the company has it on **[DEC-71]**~~. It is reachable from a home counter **[F12-R01]**. ⚠ **Built in part 2026-09-29 by [DEC-166], as the Withdrawals desk** (`GET /api/v1/wallet/withdrawals`): every company's requests, filtered *To pay* (the default, oldest first), ~~*Awaiting customer approval*,~~ *Paid*, *Closed* or *All*, with the To-pay ~~and Awaiting~~ count and 50 rows a page. A row shows the company, amount, **Pay to** (the company's **current** `ACTIVE` account, or *"No bank account on file"*), who requested it and when, ~~who approved it,~~ the status and, once paid, when, by whom and the bank reference. **Not built:** the request's age, the current wallet balance (the employee API has no wallet read) and a home counter. ⚠ **Amended 2026-10-12 by [DEC-179]:** the desk's status set is *To pay*, *Paid*, *Closed* and *All*; `awaiting-approval` and the `awaitingApproval` count are removed. ⚠ **Amended 2026-10-26 by [DEC-189]:** the filters are *To review* (`REQUESTED`, the default), *To pay* (`APPROVED`), *Paid*, *Closed* and *All*, with each count and the to-review and to-pay amounts. A *To review* row offers **Accept** and **Reject** (a reason, required, shown to the customer); a *To pay* row offers **Mark as paid** and **Reject**. Each row opens the withdrawal's own page (`/wallets/withdrawals/{id}`: facts, company with current bank account and balances, timeline, the same actions), which the staff mail links to. | Must |
| F12-R53a | ⚠ **New 2026-10-23 by [DEC-187].** A **Deposits desk** in Wallets (`/wallets/deposits`, linked both ways with the Withdrawals desk) lists every company's bank-transfer deposits: company, `PP-DEP` reference, announced amount, amount received, announced at, status and, once reviewed, when and by whom. Filters *To check* (default, oldest first), *Accepted*, *Rejected*, *All*, with the to-check count and total. On a *To check* row any staff member can **Accept** (amount received, prefilled with the announced amount, plus an optional bank reference; credits the wallet and mails the company) or **Reject** (a reason, required, shown to the customer). A second list on the page, **Bank account checks**, shows onboarding's € 0,01 checks (PP-ONB reference, company, IBAN, holder, signed or not, company status); staff accept (a signed `PROSPECT` company becomes `ACTIVE`) or reject with a reason. Both lists split *To check* (the customer pressed *I've transferred*) from *Awaiting transfer*; each row opens a detail page with the facts, a timeline and the actions, which the staff notice mail links to directly. | Must |
| F12-R53b | ⚠ **New 2026-10-26 by [DEC-189].** Wallets opens on an **Overview** (`/wallets`), with a link row *Overview · Deposits · Withdrawals*. It shows the work waiting as tiles, each a count and an amount that opens its desk with the filter set: deposits to check, deposits awaiting transfer, bank account checks to review, withdrawals to review, withdrawals to pay; and, for context, deposits accepted and withdrawals paid in the last 30 days (`GET /api/v1/wallet/summary`). The company search that opens one company's wallet sits on the Overview. Each desk repeats its own tiles above its table. | Must |
| F12-R54 | An employee **records the payout** after making the bank transfer: value date, the amount actually transferred, the bank reference, and the acting employee **[DEC-17]**. Recording the payout is what debits the wallet **[F06](F06-wallet-and-ledger.md)**; the platform never initiates the transfer itself. ⚠ **Cost, recorded**: the platform's balance is correct only if the employee records what the bank did. A transfer made and not recorded leaves a customer able to spend money that has left the account — the reconciliation guard is the bank feed on the bookkeeping side **[DEC-109]**, not the platform. ⚠ **Built in part 2026-09-29 by [DEC-166]: an optional bank reference and the acting staff member are recorded; a value date and an "amount actually transferred" are not.** **Mark as paid** opens an inline panel (*"Transfer € {amount} to {IBAN} ({holder}), then confirm."*, an optional **Bank reference** of at most 140 characters, **Confirm payment**, **Cancel**) and posts the payout, which debits the wallet as before. The payout records the company's `ACTIVE` account **as it is at confirm time**; if that differs from the account the operator was shown, the desk raises a critical banner after the fact and does not prevent it. An expected-IBAN precondition is not built. | Must |
| ~~F12-R55~~ | ~~A request whose company has four-eyes on and whose **second admin approval is still pending is not payable**: the payout action is disabled and the row states what it is waiting for **[DEC-71]**, **[F12-R42]**. The employee sees the approval state; the employee does not supply it. A **declined** or **expired** request leaves the worklist with that outcome recorded and is never paid. ⚠ **Built 2026-09-29 by [DEC-166]:** an *Awaiting customer approval* row is **shown and read-only** — it has no action, and its status label says what it waits for; only a *To pay* row can be marked paid. A declined or cancelled request moves to *Closed*. No request is `expired`.~~ ⚠ **Removed 2026-10-12 by [DEC-179]** — there is no pending approval; every `REQUESTED` withdrawal is payable. A request that was waiting for a second admin when migration 39 ran is `REQUESTED` and payable, with an audit row that says so. | Must |

### Unmatched incoming payments — new 2026-08-19 **[DEC-106]**

**[DEC-106]** amends **[DEC-58]** and makes bank transfer a first-class deposit route rather than an
out-of-band manual step, because **iDEAL is limited at the bank side** **[DEC-86]**. The platform
issues a **unique payment reference** per deposit intent, the customer quotes it in the payment
description, and the platform matches on it and credits the wallet automatically. This worklist is
for what the automatic match misses.

| ID | Requirement | MoSCoW |
| --- | --- | :--: |
| F12-R56 | An **unmatched incoming payments** worklist shows every received payment the platform could not attribute: value date, amount, payer name, payer IBAN, the raw description, and why the match failed. It is reachable from a home counter **[F12-R01]**. | Must |
| F12-R57 | Matching order, and it is an order, not a set **[DEC-106]**, **[DEC-61]**: **(1)** the **platform-issued payment reference** found in the description — automatic, no worklist row; **(2)** the **payer IBAN** resolving to exactly one customer — the fallback for a customer who omitted the reference; **(3)** anything else — an employee matches it by hand from this worklist, choosing the wallet, with a mandatory reason. An IBAN resolving to **no** customer or to **more than one** goes to the worklist rather than guessing **[F07-R22]**. On a successful match the wallet is credited and the customer is emailed that funds were received **[DEC-106]**. | Must |

### Invoicing — amended 2026-08-19 **[DEC-88]**, **[DEC-89]**

⚠ **The back office stops issuing invoices.** **[DEC-88]** reverses **[DEC-45]** and **[DEC-89]**
reverses **[DEC-46]**: the platform **calculates and pushes a draft**, and the bookkeeping program
checks it, **assigns the number**, **renders the PDF** and **emails it**. Everything in the employee
portal that minted a number, rendered a document or sent a customer email about an invoice is
removed. What remains is review, push, and the status of the push.

| ID | Requirement | MoSCoW |
| --- | --- | :--: |
| F12-R58 | Finance **reviews a calculated draft** — per customer, per period, per EAN, with its lines and the energiebelasting amount **[DEC-74]** — and **pushes** it to the bookkeeping program **[DEC-88]**. Review and recalculation **[F10-R14]** and discard-with-a-reason **[F10-R15]** happen **before** the push; after it, the document is the bookkeeping program's. | Must |
| F12-R59 | The draft shows its **push status** — not pushed, pushing, pushed, failed, with the failure reason — and, once returned, the **invoice number assigned by the bookkeeping program** **[DEC-88]**. The number is stored for display, search **[F12-R11]** and reconciliation, and is **never minted by the platform**. A failed push is retryable and is counted on the operations home **[F12-R01]**. ⚠ **Cost, recorded, because [DEC-45]'s rationale was exactly this**: the customer-facing invoice number now depends on an integration *and* on a human check in another system. A push failure means the customer has no numbered invoice at all, and nothing in this portal can produce one. | Must |
| F12-R60 | A **correction invoice draft** can be produced for the delta at any time, whenever a late metering correction lands **[DEC-99]**, **[DEC-98]** — months after the month it belongs to. It follows the same review-and-push path as any other draft. ⚠ **Amended 2026-08-19 by [DEC-100]** — there is **no materiality threshold**: every difference is handled individually, nothing is netted, batched or waived below an amount. The €25 default is removed rather than configured, so no screen carries it. | Must |
| F12-R61 | Invoice **numbering**, **PDF rendering** and **customer emailing** of an invoice are **absent from the employee portal** **[DEC-88]**, **[DEC-89]**. There is no "finalise", no "generate PDF", no "resend invoice". The portal links to the document in the bookkeeping program instead. Platform-sent email narrows to the platform's own notifications — offers, wallet events, alerts **[DEC-48]**, **[F11](F11-notifications.md)**. | Must |

### Operations & alerting — new 2026-08-19 **[DEC-104]**

| ID | Requirement | MoSCoW |
| --- | --- | :--: |
| F12-R62 | The platform is operated after go-live by a **single named operator — Thinh [DEC-104]**. Operational alerts and job/integration failures route to that one person; there is no rota and no secondary. The operator role sees integration and background-job health first on the home screen **[F12-R05]**. | Must |
| F12-R63 | ⚠ **The single-point-of-failure is recorded, not solved.** With one operator and no rota, a **P1 alert raised while that person is unavailable is not seen by anyone**. The back office mitigates only what a screen can mitigate: every alert is **persistent and visible in the portal**, not fire-and-forget email, so an unacknowledged P1 is still on the operations home when someone next looks; and every alert shows **when it was raised and whether it was acknowledged, by whom**. This is a smaller mitigation than a rota and is not a substitute for one — see [70-delivery/02-risks.md](../70-delivery/02-risks.md), which owns the risk. | Must |
| F12-R68 | ⚠ **Amended 2026-10-09 by [DEC-177] (6):** every document is in English and Dutch. ⚠ **New 2026-10-05 by [DEC-174].** A **Legal documents** screen lets staff see, and admins manage, the versioned Terms of Use, Privacy Statement and any custom document type: the rail item, list, detail, upload, scheduled-version withdrawal, download and the copyable public link are specified in **[F16](F16-legal-documents.md)**, **[F16-R25]** to **[F16-R30]** and **[F16-R37]**; the upload takes an English and a Dutch PDF, and the screen shows the language beside the version (a Languages column, two downloads, two slots) **[F16-R26]** to **[F16-R29]**, **[F16-R38]** to **[F16-R40]**. Every staff member sees it; only `employee.admin` (the `BackOfficeAdmin` policy) can write. | Must |
| F12-R75 | ⚠ **New 2026-11-04 by [DEC-200].** A **Customer notices** screen (*Klantmeldingen*), for `employee.admin` only (the rail item, the route and every API call): a list of every notice with its level, status, last change and an on/off switch, and an editor for the level (info, success, warning, critical), the title and the message in English and Dutch, with a Bold / Italic / Link / List toolbar, character counters (120 and 1000) and a live preview of the customer bar in both languages. An enabled notice shows on every customer's dashboard until it is disabled; nothing is deleted. ⚠ **Amended 2026-11-09 by [DEC-205]:** the editor has an *Audience* card (All customers / Specific customers / Specific people, with a search and removable chips, at most 100) and the list an *Audience* column and All · Active · Disabled filters; an enabled notice shows on the dashboards of its audience only. | Must |
| F12-R76 | ⚠ **New 2026-11-09 by [DEC-207].** An **Accounts** screen, for every staff member: every customer login by email, with name, status, last sign-in and the companies it is an active member of (with its role in each), each company a link to its customer page; searchable by email, name or company and paged. The rail's dimmed Settlements and Audit rows are removed. | Must |
| F12-R77 | ⚠ **New 2026-11-09 by [DEC-208].** The back office works on phones and tablets: below 1024 px the rail is a drawer behind a menu button, controls are touch-sized, tables scroll sideways in their own box and multi-column forms stack; at 1024 px and up every screen is unchanged. | Must |
| F12-R78 | ⚠ **New 2026-11-13 by [DEC-216].** Admin staff (`employee.admin`; hidden and refused for the rest) can **delete a company**: a *Delete company* card on the customer's edit page, with a required reason, the company's name typed to confirm, and the row's `If-Match` (a 412 asks for a reload). It is **scheduled 72 hours ahead**: the card then shows the date and a *Cancel deletion* button, the customer list and detail show a *Deletion scheduled* badge, and staff can cancel while the request is open. Attaching a connection and confirming or matching a deposit are refused with `company-deletion-scheduled` meanwhile. A refusal lists every closure blocker **[F01-R62]**, each as a sentence, or the server's text for a code the page does not know. The change-status-to-*Closed* and *Deactivate* controls stay as they are. | Must |
| F12-R79 | ⚠ **New 2026-11-13 by [DEC-216].** Admin staff can **delete a customer login**: *Delete login* on the account form beside *Deactivate*, with a required reason and a confirmation. It takes the person out of every company and ends every session **[F01-R63]**; a refusal names each company where the person is the last admin or the only member. *Remove from company* now also closes a login whose last company that was. | Must |
| F12-R80 | ⚠ **New 2026-11-24 by [DEC-224].** The back office has no Balances page and the trade desk shows no balance amount, due date or balance state. The *Data feeds* page shows a missing past day of day-ahead prices as an **Overdue** alert ([F08-R24]). | Must |
| F12-R81 | ⚠ **New 2026-12-10 by [DEC-231].** The *Data & feeds* screen is an **overview strip over four tabs**. The strip has one toned card per feed (day-ahead prices, **forward prices (EEX)**, metering, quarantine, silent connections, cost recalculation); a card opens its tab, and a read that failed shows *Not available* in neutral, never as healthy. The tabs are *Feeds* (the day-ahead panel, the **EEX forward-prices panel**, the cost recalculation), *Messages*, *Quarantine* and *Connections*, with the deep link `?tab=` (an unknown value opens *Feeds*); **a tab loads nothing until it is first opened**. The EEX panel, from `GET /api/v1/data-health/forward-prices`, shows the verdict, whether EEX is open, the last poll, the last fresh price, the last failure with its redacted reason, the settlements, the open forward alerts and a per-product table that lists products needing attention first (unpriced, re-used, stale, thin) and the rest behind *Show all N products*. **The message log and the quarantine list show 25 rows a page** (Previous / Next, *26-50 of 312*) and return to page 1 on a filter change; nothing polls. Every word in English and Dutch; server text is shown as it arrives. Any signed-in employee, no action. | Must |

### View-as-customer

| ID | Requirement | MoSCoW |
| --- | --- | :--: |
| F12-R31 | Employees can view the customer portal as a specific customer, **read-only**, with a persistent banner. | Must |
| F12-R32 | Every impersonation session is logged with employee, customer, start and end, and is visible in the customer's own audit view. | Must |
| F12-R33 | No write action is possible while impersonating. | Must |

## 4. Business rules

1. **Read is broad, write is narrow.** Any employee can look; only the right role can change.
2. **Every write names an actor and, where it affects a customer, a reason.**
3. **Reference data cannot be changed retroactively into an invoiced period.** ⚠ **Amended
   2026-08-19 by [DEC-88]** — "invoiced" now means *pushed and numbered by the bookkeeping program*,
   which is a fact the platform learns rather than one it owns **[F12-R25]**, **[F12-R59]**.
4. **Impersonation is read-only and always visible** — to the employee, in the audit log, and to the
   customer.
5. **The desk never loses an item.** A state change moves an item between queues; nothing disappears
   without a terminal state. This now covers the two new worklists: a withdrawal request and an
   unmatched payment each leave their queue only through a recorded terminal outcome — paid,
   declined, expired; matched, returned to sender **[F12-R53]**, **[F12-R56]**.
6. ~~**No employee can approve on a customer's behalf** [DEC-71]. There is no override, no "approve for customer" and no support workaround.~~ ⚠ **Struck 2026-10-12 by [DEC-179]:** nothing is approved, by anyone. The back office still has no power over a customer's own acts: it prices, confirms, fails and pays, and it never accepts or requests on the customer's behalf.
7. **Density over whitespace.** This is a professional tool used all day. Tables, keyboard
   navigation, and no modal that hides the queue behind it.
8. **The platform pushes; it does not issue** **[DEC-88]**, **[DEC-89]**, **[DEC-76]**. No invoice
   number, no PDF, no VAT calculation and no customer invoice email originates here. Anything the
   back office shows about a finished invoice is a value the bookkeeping program returned.
9. **Manual money moves are recorded, never initiated** **[DEC-83]**, **[DEC-106]**. The employee
   makes the bank transfer or reads the incoming payment in the bank; the platform records what
   happened and adjusts the wallet. It holds no payment credentials and initiates no payment.
10. **A manual entry never hides that it is manual** **[DEC-60]**. Reconciliation entered by hand
    after the correction window **[F12-R52]** carries the entering employee, the reason and a flag
    that propagates to every downstream figure **[F02-R37]** — including onto the correction invoice
    draft it triggers.

## 5. Screens

| Screen | Mockup | 2026-08-19 |
| --- | --- | --- |
| Operations home | [`employee-home.svg`](../60-mockups/employee-home.svg) | ⚠ Counters changed **[F12-R01]**: the wallets-below-threshold tile is gone **[DEC-90]**; withdrawal requests **[DEC-83]** and unmatched payments **[DEC-106]** are new |
| Customer administration — accounts and bank details | [`employee-customer-admin.svg`](../60-mockups/employee-customer-admin.svg) | ⚠ ~~Gains the **four-eyes mode** toggle and~~ ~~the **admin** flag per account~~ **`membershipRole` per account** **[F12-R39]** — ⚠ **corrected 2026-09-10, no admin flag** — **[F12-R40]**, and the **BRP assignment** on the EAN list **[F12-R50]** ~~⚠ **Amended 2026-09-29 by [DEC-166]: no four-eyes toggle.** The mode is shown read-only, set by the company's admins in the customer portal **[F12-R39]**, **[F12-R40]**. The mockup is not redrawn and still draws the toggle~~ ⚠ **Redrawn 2026-10-12 ([DEC-179]) without any four-eyes badge or note.** ⚠ **[DEC-182] (10): the connections card gains the status badge, the "Not verified by EDSN" mark (open connections only) and See details~~, and, from the final review, the approval notice with its Approve button~~ (⚠ **2026-10-20, (21)(b): the notice and the button are removed**); not redrawn.** |
| Trade desk | [`employee-trade-desk.svg`](../60-mockups/employee-trade-desk.svg) ⚠ **2026-09-30 [DEC-167] (17):** the **Balances** view ([F12-R66]) and the customer detail's **Commercial terms** card ([F12-R64]) are new and not drawn. ⚠ **2026-09-30 [DEC-167] (18):** the **restyled desk board and detail** ([F12-R67]) are not drawn either, the mockup shows the earlier layout | ⚠ The same-period warning is removed **[DEC-91]**; ~~the awaiting-approval queue keeps its column but loses the threshold **[F12-R34]**~~ *(the queue and its column are removed from the mockup, [DEC-179])* |
| Trade detail & pricing | [`employee-trade-detail.svg`](../60-mockups/employee-trade-detail.svg) ⚠ **2026-09-30 [DEC-167] (17):** the settlement block ([F12-R65]) is not drawn. ⚠ **2026-09-30 [DEC-167] (18):** the detail restyle ([F12-R67]) is not drawn | ~~⚠ The four-eyes banner is now mode-driven, not value-driven **[F12-R35]**~~ *(banner removed from the mockup, [DEC-179])* |
| Wallet administration | [`employee-wallet-admin.svg`](../60-mockups/employee-wallet-admin.svg) | ⚠ Loses the manual-adjustment action **[DEC-85]** and the threshold rules **[DEC-90]**; gains the two worklists **[F12-R53]**, **[F12-R56]**. ⚠ **Built 2026-09-29 by [DEC-166]:** Wallets is now two linked pages, **Deposits** and **Withdrawals** (`/wallets/withdrawals`), and a company's own wallet page carries the same withdrawals list filtered to it. The mockup is not redrawn |
| Invoice run dashboard | [`employee-invoice-run.svg`](../60-mockups/employee-invoice-run.svg) | ⚠ Loses *finalise*, *generate PDF* and *resend* **[F12-R61]**; gains push status and the returned number **[F12-R59]** |
| Ingestion health | [`employee-ingestion-health.svg`](../60-mockups/employee-ingestion-health.svg) | ⚠ Per-BRP rather than PVNed-only **[F12-R51]**; adds unassigned-BRP configuration errors **[F12-R26]** |
| **Energiebelasting brackets** | *No mockup yet* | **New [DEC-74]**. The largest new screen in the round **[F12-R44]**…**[F12-R47]** |
| **BRP administration** | *No mockup yet* | **New [DEC-69]** — **[F12-R49]** |
| **Legal documents** | *No mockup yet* | **New [DEC-174]**, ⚠ **amended 2026-10-09 by [DEC-177]** (English and Dutch files) — **[F12-R68]**, [F16](F16-legal-documents.md) **[F16-R25]**…**[F16-R30]** |
| **Withdrawal requests** | *No mockup yet* | **New [DEC-83]** — **[F12-R53]**…**[F12-R55]**. ⚠ **Built 2026-09-29 as the Withdrawals desk — [DEC-166]**; still no mockup |
| **Unmatched incoming payments** | *No mockup yet* | **New [DEC-106]** — **[F12-R56]**, **[F12-R57]** |

Four screens have no mockup. The mockup set in [60-mockups](../60-mockups/README.md) is generated
from `screens-employee.mjs` and is that directory's to extend; the seven existing files above also
need the amendments in the right-hand column. Recorded here so the gap is visible rather than
discovered during build. **[DEC-94]** now points the visual identity at the brand guidelines on
peakpower.nl, so the new screens are drawn branded rather than deliberately neutral.

## 6. Edge cases

| Case | Behaviour |
| --- | --- |
| Two traders open the same request | Both see it; a soft lock shows "being handled by …". Publishing is guarded by state, so the second attempt fails cleanly rather than double-offering. Nothing beyond this lock is required **[DEC-50]**, and **[DEC-91]** leaves this lock untouched — it is now the *only* collaboration cue on the desk |
| **Two customers request the same delivery period and shape** | ~~Both requests stand; the desk warns and shows the combined volume **[F12-R37]**, **[DEC-50]**. A concentration signal, not a conflict~~ ⚠ **Amended 2026-08-19 by [DEC-91]** — both requests stand and **nothing is shown**. *"It is okay if the customer requests the same period."* No warning, no combined volume, no concentration signal. The retired **[F12-R37]** was the only requirement that produced one |
| An offer expires while the trader is typing a confirmation | State guard refuses; the screen updates to explain |
| ~~**A trader tries to confirm a trade still awaiting customer approval**~~ | ~~Refused by the state guard **[F05-R66]**. It never appears in "To confirm" in the first place, so this is a stale-tab case rather than a workflow~~ ⚠ **Removed 2026-10-12 by [DEC-179]** — no trade awaits approval. |
| ~~**The awaiting-approval queue is not emptying**~~ | ~~Nothing on the desk can clear it. The trader's only lever is to call the customer, or to quote a longer window next time **[F12-R35]**~~ ⚠ **Removed 2026-10-12 by [DEC-179]** — there is no such queue. |
| 200 open requests | Queue paginates and prioritises; the counter shows the true total |
| Employee loses connection | Live updates reconnect and reconcile; nothing is assumed delivered |
| Reference data changed while an invoice run is in progress | The run uses the versions captured at its start |
| ~~**The four-eyes threshold is changed while trades are in flight**~~ | ~~Accepted trades already pinned their threshold version **[F05-R54]**. Trades not yet accepted pick up the new value at acceptance~~ ⚠ **Reversed 2026-08-19 by [DEC-71]** — there is no threshold to change. Replaced by the row below |
| ~~**Four-eyes is switched off while trades are awaiting approval**~~ | ~~The mode change is forward-only **[F12-R40]**. ⚠ **Amended 2026-09-29 by [DEC-166]:** the mode is switched off by the company's own admins, with a second admin's approval, not by an employee; the forward-only rule holds for withdrawals too — one stays `AWAITING_APPROVAL` after an approved disable. A trade already `AWAITING_APPROVAL` still needs its second admin; switching the mode off does not release it. The alternative — retroactive release — would let one admin clear their own trade by first turning the control off, which is the control defeating itself~~ ⚠ **Removed 2026-10-12 by [DEC-179]** — there is no four-eyes; migration 39 moved the waiting trades to `ACCEPTED` and the waiting withdrawals to `REQUESTED`. |
| ~~**A four-eyes company drops below two active admins**~~ | ~~The deactivation is allowed but warned and reasoned **[F12-R43]**; from that moment every sensitive action of that company hangs until it expires. The desk flags the company **[F12-R36]**. Re-enabling is blocked below two admins **[F12-R41]**, so the recovery is to appoint a second admin. ⚠ **Amended 2026-09-29 by [DEC-166]:** the block is the customer's own *Turn on four-eyes* **[F01-R43]**, and the back office can no longer switch the mode off either — a company left with one admin turns it off only after a second admin exists to approve the request~~ ⚠ **Removed 2026-10-12 by [DEC-179]** — the floor is one for every company. |
| **A bracket boundary is corrected after invoices for that year were pushed** | Blocked for the pushed periods **[F12-R25]**, allowed forward. The energiebelasting already pushed as a ledger entry is the bookkeeping program's record; correcting it there is **[DEC-107]**'s mapping work, not a platform edit |
| **An EAN transfers between customers mid-year** | Each period gets **50% of each bracket** — a straight half-and-half split of the annual tier boundaries, **not** pro-rata by days **[DEC-74]**, closing [OQ-77]. Worked: a first tier of 0–10 000 kWh at €0,1088/kWh becomes 0–5 000 kWh at €0,1088/kWh for *each* of the two periods. A customer holding the EAN for one month therefore gets the same 5 000 kWh of first-tier volume as one holding it for eleven. That is the answer given; it is not pro-rata and the screen must not present it as if it were |
| **A withdrawal is paid at the bank but not recorded** | The platform's balance is wrong and the customer can spend money that has gone **[F12-R54]**. There is no platform-side detection: the bank feed sits on the bookkeeping side **[DEC-109]**. The only control is that recording the payout and making the transfer are one operator's single task |
| **An incoming payment carries no reference and its IBAN matches two customers** | It goes to the unmatched worklist rather than being credited **[F12-R57]**, **[F07-R22]**. Guessing between two wallets is the one outcome worse than a delay |
| **A payment arrives for a deposit intent that the customer abandoned** | It is still matched on the reference and credited **[DEC-106]**. There is no minimum or maximum deposit **[DEC-84]** and no expiry rule was decided, so money received against a valid reference is money in the wallet |
| **A draft is pushed twice** | The push is idempotent on the platform's draft identifier. If the bookkeeping program returns a second number for the same draft, the platform stores both and raises it as a reconciliation exception — it cannot resolve a duplicate in a system it does not own **[DEC-88]** |
| **The bookkeeping program is unreachable at month-close** | Drafts stay in `failed` and are retried **[F12-R59]**. **No invoice can be issued at all** — this is the cost [DEC-88] and [DEC-89] accepted, and it is why the bookkeeping tile is a P1 signal **[F12-R29]** and why [OQ-69] is now a blocker rather than a detail |
| **A P1 alert fires while the single operator is unavailable** | Nobody is paged. The alert stays on the operations home, unacknowledged and visible, until someone looks **[F12-R63]**, **[DEC-104]**. This is a recorded gap, not a handled case |

## 7. Out of scope

- CRM, pipeline and opportunity management.
- Contract document management.
- Internal chat or task assignment.
- Business intelligence dashboards beyond the operational counters.

## 8. Dependencies

Every other feature. F12 is the operational surface over all of them.

## 9. Open questions

| Ref | Question | Status |
| --- | --- | --- |
| [OQ-09] | Four-eyes approval above a value threshold? | **Closed — [DEC-33]**: yes. ⚠ **Reversed 2026-08-19 by [DEC-71] and removed 2026-10-12 by [DEC-179].** ~~Adds a fourth desk queue **[F12-R06]**, **[F12-R34]** and a reference-data screen **[F12-R38]**~~ |
| [OQ-42] | How many concurrent employees, and does the desk need real-time collaboration cues beyond a soft lock? | **Closed — [DEC-50]**: no further cues, **but** a same-period warning is now required **[F12-R37]** |

> [OQ-02] — whether peak excludes public holidays — is **closed**. It does not **[DEC-19]**, and the
> peak-calendar screen **[F12-R19]** ships with an empty exclusion list rather than no exclusion list.

> ~~⚠ **[DEC-33]** closes [OQ-09] but leaves the threshold *amount* undecided, and **[F12-R38]**
> therefore ships an empty screen. This is not a nice-to-have: with no threshold in force, acceptance
> is refused outright **[F05-R53]**. The value must be set — per customer or globally — before the
> four-eyes state is built. Recorded in prose because it is a live question, not a numbered one.~~ *(Moot since 2026-08-19 and 2026-10-12, [DEC-71], [DEC-179].)*
