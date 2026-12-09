# Actors & Roles

## 1. Actor map

```mermaid
flowchart LR
    subgraph external["External systems"]
        PVNED["BRP — PVNed first<br/>metering + imbalance data<br/><i>DEC-69</i>"]
        MONTEL["Montel<br/>market prices<br/><i>via the existing service · DEC-96</i>"]
        PSP["Payment provider<br/>(iDEAL; provider not chosen)<br/><i>DEC-86</i>"]
        ODOO["Bookkeeping program<br/>(Odoo / Moneybird / other)<br/><i>DEC-88 · DEC-89</i>"]
        IDP["Identity provider"]
        BANK["Bank<br/>(deposits in, payouts out)<br/><i>DEC-106 · DEC-83</i>"]
    end

    subgraph humans["People"]
        CU["Customer user"]
        CA["Customer admin<br/><i>administers the business · DEC-152</i>"]
        TR["Trader / back office"]
        FIN["Finance"]
        ADM["Platform admin"]
        SUP["Support"]
        OPS["Operator — Thinh<br/><i>DEC-104</i>"]
    end

    PP(("PeakPower<br/>platform"))

    CU -->|"views position,<br/>requests trades,<br/>funds wallet"| PP
    TR -->|"prices offers,<br/>confirms trades"| PP
    FIN -->|"pushes draft invoices,<br/>pays withdrawals"| PP
    ADM -->|"reference data,<br/>users, tariffs"| PP
    SUP -->|"impersonates,<br/>investigates"| PP
    OPS -->|"alerts,<br/>recovery"| PP

    PVNED -->|"push SOAP"| PP
    PP -->|"poll"| MONTEL
    PP <-->|"payment + webhook"| PSP
    PP -->|"push draft invoices<br/>+ ledger entries"| ODOO
    PP <-->|"OIDC"| IDP
    BANK -.->|"incoming payments,<br/>matched on reference"| PP
```

What moved on 2026-08-19, and why the map is not the one it was: the customer realm gained an
**admin** level **[DEC-71]**; the metering source became a configurable **BRP** with PVNed as the
first adapter rather than the pipeline itself **[DEC-69]**; the accounting counterparty became a
**bookkeeping program** that owns invoice numbering and the PDF **[DEC-88]**, **[DEC-89]**, and that
learns about wallet movements from its own bank feed rather than from the platform **[DEC-109]**; no
payment provider is chosen **[DEC-86]** and bank transfer became a first-class deposit route with a
platform-issued reference **[DEC-106]**; and a single named operator runs the platform after go-live
**[DEC-104]**.

## 2. Human actors

### 2.1 Customer user

A person at the customer **company** who holds a **customer account** and uses the customer portal.

| | |
| --- | --- |
| **Goals** | Understand consumption, judge whether to hedge, execute a purchase, keep the wallet funded, check invoices. ⚠ **Amended 2026-08-19 by [DEC-77]** — the wallet funds **trading only** (**[AS-12]** reversed): delivery invoices are paid to the bank and never touch it. Invoices are still read in the portal, but the number and the PDF come from the bookkeeping program **[DEC-88]**, **[DEC-89]** |
| **Frequency** | Weekly to daily during volatile markets; monthly otherwise |
| **Expertise** | Energy-aware but not a trader. Comfortable with kWh and €/kWh ⚠ **[DEC-180]**; will not know what an ISP is |
| **Context** | Desktop, office hours, often comparing the portal against their own consumption planning ⚠ **Amended 2026-10-02 by [DEC-173]: the customer portal is also used on phones and tablets, so it is responsive; this persona's desktop context is unchanged.** |
| **Key screens** | Consumption chart, price indications, trade request (Prices page), offer countdown, wallet, invoices — ~~and, for an **admin** of a company with four-eyes enabled, the approval queue **[DEC-71]**~~ *(⚠ no approval queue since 2026-10-12, [DEC-179])* |

#### One company, several accounts

A customer company has **one or more accounts**, each created by a PeakPower employee. Typical
shapes:

| Company | Accounts |
| --- | --- |
| Small manufacturer | 1 — the site or facility manager |
| Mid-size, multi-site | 2–4 — energy manager, finance, an operations backup |
| Larger organisation | 5+ — energy team, controller, plant managers per site |

A one-account company is still a normal shape ~~, but it cannot enable four-eyes — see *The admin flag
and four-eyes* below, rule **FE-1**~~ *(⚠ four-eyes removed 2026-10-12, [DEC-179])*.

**All accounts of one company are equal [DEC-16].** Every account sees the same data, can raise a
trade request, can accept or reject an offer, can top up the wallet, and can read the full ledger and
every invoice. ~~There is no viewer/trader/approver split inside a company.~~ ⚠ **Reversed 2026-09-10
by [DEC-152]** — see below.

This is a deliberate product decision, not a simplification deferred for later. The customer decides
internally who does what; the platform's job is to record **who actually did it**.

⚠ **Amended 2026-08-19 by [DEC-71].** Everything above still describes what an account may *do* — a
non-admin account keeps every ordinary privilege in that list, and data visibility is identical for
all accounts. What is no longer true is that accounts are indistinguishable: each one carries an
**admin** flag. ~~There is still no viewer/trader/approver split; there are two levels, not four, and
the second exists for one purpose only.~~ ⚠ **Reversed 2026-09-10 by [DEC-152]** — see below.
Everything **[DEC-16]** said about *who creates and deactivates accounts* — PeakPower employees, never
the customer — is unchanged.

⚠ **Amended again 2026-09-10 by [DEC-152], and this time the split is real.** *"There is no
viewer/trader/approver split inside a company"* is **no longer true**: a membership carries a
`membershipRole` of `admin`, `trader` or `viewer`. Two things keep the spirit of what is written
above intact. **Data visibility is still identical for every member** — `trader` and `viewer` gate
nothing at all and exist to be recorded and displayed **[F01-R14]** — so nobody in a company sees a
smaller product than a colleague. And exactly **one** role gates anything: `admin`, which now covers
invitations, role changes, removals and entitlements **[DEC-150]** ~~as well as four-eyes eligibility~~ *(⚠ four-eyes removed 2026-10-12, [DEC-179])*.
⚠ **Narrowed 2026-09-23 by [DEC-163]** — depositing is a second exception: it gates on admin-or-trader,
not on `admin` alone; see *The admin flag* below.
What is reversed outright is the second half of **[DEC-16]** quoted above: account administration is
**no longer** PeakPower's alone — a customer admin brings colleagues in and takes them out of their
own business, while PeakPower keeps its F12 path.

#### The admin flag [DEC-71] — four-eyes removed [DEC-179]

A customer account is either an **admin account** or an ordinary account. ~~That is the whole role
model inside a customer company: exactly two levels, and it exists for one reason — four-eyes cannot
be expressed without a second population to draw the approver from.~~ ⚠ **Four-eyes was removed 2026-10-12 by [DEC-179]**, so that reason is gone as well. ⚠ **Reversed 2026-09-10 by
[DEC-152].** A customer account instead carries a **`membershipRole`** of `admin`, `trader` or
`viewer` — three levels, not two. `trader` and `viewer` gate nothing and exist only to be recorded and
displayed **[F01-R14]**, so ~~for **four-eyes purposes** the acting population is still admin-or-not~~ *(⚠ four-eyes removed 2026-10-12, [DEC-179])*,
which is what the struck sentence got right; what it no longer gets right is *"the whole role
model"* and *"one reason"* — `admin` also gates invitations, role changes, removals and entitlements
outside four-eyes entirely **[DEC-150]** *(⚠ and, since 2026-10-12, with no four-eyes at all, [DEC-179])*. It is not a permission ladder and it is not the
intra-company role model **[DEC-16]** rejected: `trader` and `viewer` still differ from each other in
nothing but the label. A non-admin account keeps every privilege it had: same data, same trade
requests, same offer acceptance, same wallet top-ups, same ledger and invoices. ⚠ **Amended
2026-09-23 by [DEC-163]** — two clauses in the two sentences above no longer hold without
qualification: "differ from each other in nothing but the label" and "same wallet top-ups". The same
narrowing reaches the "gate nothing" clause near the top of this section, too: depositing is the one
thing `trader` and `viewer` now gate. Depositing (iDEAL, bank transfer, and completing the company's
own simulated checkout) is admin and trader; a viewer may not. Every other privilege in this list, and
every other respect in which `trader` and `viewer` differ only by label, is unchanged.

~~A **customer company** has four-eyes either **enabled** or **disabled**, with **no threshold**, and an action in a closed set (add or deactivate a bank account, execute a trade, withdraw funds; never a deposit, and, from 2026-09-10, never a user) took effect only after a **different admin account of the same company** approved it. Rules **FE-1** to **FE-4** made the mode safe: it could not be enabled below two active admins, no deactivation or demotion could drop a four-eyes company below two, an action that could never be approved was refused at submission, and nothing escalated or approved on a timeout.~~

⚠ **Removed 2026-10-12 by [DEC-179].** There is no four-eyes in the platform. The table of gated actions, the *who may approve* constraints and the rules **FE-1** to **FE-4** are struck (the rule ids keep their numbers as tombstones, so earlier references still resolve), and the two readings that were recorded under them (*who may initiate*, *add-a-user against [DEC-16]*) and the source tension carried from [DEC-71] are moot. What replaces them:

- **Every action takes effect when the account that takes it takes it.** A trade accepted by any active member is `ACCEPTED` at once; a withdrawal requested by an admin is `REQUESTED` at once and the next step is the staff payout **[DEC-83]**; a bank account added or replaced by an admin is `ACTIVE` at once.
- **Who may do what is the role, not an approval.** `admin` gates invitations, role changes, removals, entitlements, the company bank account and withdrawals; deposits gate on admin or trader **[DEC-163]**; accepting a firm offer is open to every active member, a viewer included **[F05-R43]**.
- **The admin floor is one for every company.** The last active admin cannot be demoted or removed **[DEC-157]**; there is no second population to draw an approver from.
- **Past approvals stay as facts** in the trade timeline and the audit log, with read-only labels.

#### Actions are attributed to the account, not the company [DEC-17]

The consequence of equal privileges is that attribution has to be precise. Every trade event and
every wallet movement records the **acting account**, so the history reads:

> **Requested by** J. de Vries (Energy Manager) · 14:25
> **Accepted by** M. Vandersteen (Finance Director) · 14:44

A request raised by one account may be answered by another. That is expected behaviour — the person
who spots the exposure is often not the person who signs off the spend — and the audit trail is what
makes it accountable rather than anonymous. Under **[DEC-71]** the second signature is now sometimes
required rather than merely common, and it must come from an admin.

#### Who hears about an offer [DEC-111]

⚠ **Reversed 2026-08-19 by [DEC-111]** — **[DEC-63]** notified **every active account** of the company
when an offer arrived. It no longer does. Notification now goes to:

| Recipient | When |
| --- | --- |
| The account that **raised the request** | Always |

Nobody else is notified. ⚠ Cost, recorded because **[DEC-63]**'s reasoning was exactly this:
**[DEC-18]** still lets any account of the company accept an offer, so the platform now notifies
fewer people than may act, and a 30-minute offer can die because one person is in a meeting. That
risk is accepted deliberately in exchange for not mailing five people about a decision two of them
will make.

#### Account details

| Field | Notes |
| --- | --- |
| Username | Login identifier, unique across the platform |
| Password | Held by the identity provider, never by the platform — see [F13](../10-features/F13-identity-and-access.md) and [OQ-78] |
| First name, last name | Shown in the audit trail and in notifications |
| **Role in the company** | Free text job title. Displayed for context; grants nothing. ⚠ **Amended 2026-08-19 by [DEC-71]** — still grants nothing. The **admin** flag below is the only field on an account that grants anything |
| **Admin** | Boolean **[DEC-71]**, since 2026-09-10 the membership role `admin` **[DEC-152]**. ~~Set and cleared by a PeakPower employee **[DEC-16]**, subject to rule **FE-2**. It grants exactly one capability: approving or declining a four-eyes action of the same company.~~ ⚠ **Amended 2026-10-12 by [DEC-179]:** it no longer approves anything; it gates the administrative writes above. No extra data access, no seniority |
| Contact phone | |
| Contact email | Notification destination; may differ from the username. Offer notifications go to the account that raised the request **[DEC-111]** ~~and, under four-eyes, to the admin who must approve~~ |

Self-service account management by the customer is **out of scope** — accounts are created,
deactivated and edited by PeakPower employees, and that includes setting the **admin** flag ~~and the
company's **four-eyes mode** **[DEC-71]**~~ *(⚠ no four-eyes mode since 2026-10-12, [DEC-179])*. See
[F13](../10-features/F13-identity-and-access.md).

### 2.2 Trader / back office

The PeakPower employee who turns a request into a price and executes it with the counterparty.

| | |
| --- | --- |
| **Goals** | See incoming requests immediately, price them accurately, execute externally, keep the platform in sync with reality |
| **Frequency** | Continuous during market hours |
| **Expertise** | Expert. Works with the wholesale market daily |
| **Pressure** | Time-critical. An offer has a countdown; the market moves underneath it |
| **Key screens** | Trade desk queue, trade detail with pricing panel, confirm/fail actions, customer wallet check |
| **Devices** | ⚠ **New 2026-11-09 by [DEC-208]:** a laptop at the desk, and a phone or tablet away from it; the back office is responsive below 1024 px. |

### 2.3 Finance

| | |
| --- | --- |
| **Goals** | ~~Correct monthly invoices, correct annual true-up, clean handover to Odoo, wallets that reconcile against the bank~~ ⚠ **Amended 2026-08-19 by [DEC-88]**, **[DEC-99]**, **[DEC-83]** — correct monthly **draft** invoices pushed to the bookkeeping program, which checks, numbers and issues them; a **correction invoice for the delta whenever a late metering correction lands**, at any time, rather than one annual true-up; withdrawal requests paid out by bank transfer; wallets that still reconcile against the bank |
| **Frequency** | Monthly peak around month-close; ~~January peak for the true-up~~ ⚠ **Amended 2026-08-19 by [DEC-99]** — corrections arrive months late and are invoiced when they arrive **[DEC-98]**, so the work is continuous instead of concentrated in January |
| **Key screens** | Invoice run dashboard, invoice detail per EAN, wallet ledger, unmatched bank transfers **[DEC-106]**, ~~Odoo push status~~ draft-invoice push status **[DEC-88]**, withdrawal request queue **[DEC-83]** |

### 2.4 Platform admin

| | |
| --- | --- |
| **Goals** | Reference data is right: peak calendars, energiebelasting **brackets and per-customer reductions** **[DEC-74]**, ~~surcharges~~ ⚠ **Reversed 2026-08-19 by [DEC-73]** (the surcharge left the platform; the bookkeeping program multiplies volume by the topup fee), Montel ticker mapping, the **price-indication markup percentage** (default 2%) **[DEC-80]**, ~~wallet threshold rules~~ ⚠ **Reversed 2026-08-19 by [DEC-90]** (no thresholds, no low-balance alerts), **BRP configuration** — endpoint, credentials, document format **[DEC-69]** — customer ~~**four-eyes mode and~~ admin flags** **[DEC-71]**, employee accounts |
| **Frequency** | Low but high-impact. A wrong calendar or tariff corrupts every downstream calculation, and a wrong energiebelasting bracket now corrupts a **legally owed** amount **[DEC-74]** |
| **Key screens** | Reference data admin, customer configuration, user management, integration health |

### 2.5 Support

| | |
| --- | --- |
| **Goals** | Answer "why does my chart look like this" and "where did my money go" |
| **Needs** | Read-only view of any customer's data, including a **view-as-customer** mode. Every impersonation is logged and visible to the customer's own audit trail |

### 2.6 Operator (after go-live) [DEC-104]

New on 2026-08-19. The role was implicit before; **[DEC-104]** names the person, which makes it an
actor with a name rather than a line in a runbook. **Closes [OQ-63]**.

| | |
| --- | --- |
| **Who** | **Thinh** — a single named operator, no rota, no second line **[DEC-104]** |
| **Goals** | The platform is up, background jobs finish, the BRP and bookkeeping integrations stay connected, P1 alerts get answered |
| **Frequency** | Event-driven. Quiet until an integration fails, a job stalls or a payment stops matching |
| **Platform role** | `employee.admin` — ~~the operator holds no separate role in the permission model~~ ⚠ **Amended 2026-09-18 by [DEC-155]** — the back office now has a built **admin / ordinary** distinction (`employee.employee.is_admin`), and an **admin** operator manages the staff roster — invite, rename, promote/demote, deactivate, reactivate, resend-invite — through the admin-gated `/api/v1/operators` endpoints; an ordinary operator keeps every other back-office privilege and only staff management is gated. ⚠ **Added 2026-10-01 by [DEC-168]:** an admin also sets, per operator, whether that operator receives the **trade-desk mails** (*new trade request*, *ready to confirm*; `receives_trade_desk_mail`, default on) — it is not a role and gates nothing. ⚠ **Added 2026-12-09 by [DEC-229]:** a second switch, `receives_price_alert_mail` (*Price data alerts*, default off, on for active admins), decides who is mailed when ENTSO-E or EEX price data fails. The rest of the job (infrastructure, deployments, alerting) still sits outside the platform's role model entirely |
| **Key screens** | Integration health & message log, background job dashboard, message replay, audit log |

⚠ **Recorded as a risk, not solved here: one operator is a single point of failure for P1 alerts.**
⚠ **[DEC-155]** softens the *provisioning* half — a second operator can now be added and made admin at
runtime, without a Migrator run — but not the on-call half: one person is still one pager.
There is no contractual customer SLA **[DEC-103]**, so availability targets are internal engineering
goals rather than commitments with a remedy — that lowers the *contractual* cost of an unanswered
alert, not the operational one. The escalation shape stays open in [OQ-89] (break-glass time box and
function set) and [OQ-62] (single region versus warm secondary). See
[Risks](../70-delivery/02-risks.md).

## 3. System actors

| Actor | Direction | Trigger | Notes |
| --- | --- | --- | --- |
| **BRP** — PVNed first | Inbound | The BRP pushes | SOAP over HTTPS to a dedicated webhook endpoint. Allocation data from D+1; ~~corrections up to 10 working days~~ ⚠ **Amended 2026-08-19 by [DEC-98]**, **[DEC-99]** — reconciliation data does arrive after the 10-working-day window, sometimes as a manual process, and a correction landing months later produces a correction invoice for the delta. Also supplies imbalance data. ⚠ **Amended 2026-08-19 by [DEC-69]** — the metering source is a **configurable BRP** with its own credentials, endpoint, format and ingestion adapter; **PVNed is the first adapter behind a port**, not the pipeline itself. Raw-payload persistence, versioning **[DEC-07]** and quarantine stay BRP-agnostic. See [integration spec](../30-integrations/01-pvned-timeseries.md). |
| **Montel** | Outbound poll | Scheduled | Price indications (near real-time during market hours) and day-ahead prices (after auction publication), with history available for backfill **[DEC-75]**. ⚠ **Amended 2026-08-19 by [DEC-96]** — the platform integrates the **existing PeakPower Montel service** rather than the Montel API directly. Indications are never shown raw: quote plus a configurable percentage **[DEC-80]**. |
| **Payment provider** | Both | Customer-initiated + webhook | iDEAL payment request out, status webhook in. ⚠ **Amended 2026-08-19 by [DEC-86]** — **no provider is chosen**; CM.com is a candidate, not a commitment, and the provider-agnostic port is the mitigation. iDEAL is limited at the bank side, which is why bank transfer is a first-class deposit route **[DEC-106]** rather than a fallback. |
| **Bookkeeping program** — Odoo, Moneybird or another | Outbound | Draft ready; ledger push | ~~Invoice header + lines pushed on invoice finalisation; document reference stored back.~~ ⚠ **Amended 2026-08-19 by [DEC-88]**, **[DEC-89]**, **[DEC-109]** — the platform pushes a **draft**; a human checks it there; that program assigns the **number**, renders the **PDF** and **emails** it, and the platform stores the returned number for display and reconciliation but never mints one. Energiebelasting goes across as a **ledger entry** **[DEC-74]**; VAT is applied per ledger account in that program, not here **[DEC-76]**. Wallet **deposits and withdrawals are not pushed** — the bookkeeping program sees them on its own bank feed **[DEC-109]**. ⚠ [OQ-69] (version and API) is now a blocker rather than a detail: without this integration no invoice can be issued at all. |
| **Identity provider** | Both | Login | OIDC authorisation code + PKCE. ⚠ **Amended 2026-08-19 by [DEC-92]** — **MFA is mandatory for customer users**. It is still enforced by Conditional Access in the tenant **[DEC-66]** rather than implemented in the platform, but the platform verifies the authentication-method claim on the token instead of trusting the tenant silently. |
| **Bank** | Both | Deposits in, payouts out | ~~No direct integration in the first track. Finance registers received transfers manually or from a statement import. See [OQ-07].~~ ⚠ **Amended 2026-08-19 by [DEC-106]**, **[DEC-83]** — a bank transfer is a **first-class deposit method**: the platform issues a **unique payment reference** per deposit intent, matches the incoming payment on it, credits the wallet and emails the customer that funds were received. IBAN matching **[DEC-61]** is the fallback when the reference is omitted; manual registration is the fallback to that. **Withdrawals are paid out manually** by an employee to the company bank account. [OQ-07] is **closed** — an incoming-payment feed is in scope for wallet deposits only; **which** feed (CAMT.053 import, PSP webhook, SEPA-instant push) is [OQ-93]. |
| **Customer systems** | Inbound | Customer-initiated | New **[DEC-97]** — interval and aggregated **net usage** per metering point, scoped to the calling company. Nothing priced: no forward prices, no price history, no export of prices **[DEC-81]**. Whether the transport is an API, file/FTP or both is [OQ-95]. |
| **Notification channels** | Outbound | Rules + events | Email first; in-app notification centre. SMS/push out of scope. ⚠ **Amended 2026-08-19 by [DEC-89]**, **[DEC-111]** — invoice emails are sent by the **bookkeeping program**, so this channel carries the platform's own notifications only (offers, wallet events, alerts) over SendGrid **[DEC-48]**; and an offer notifies the **requester** *(⚠ "plus, under four-eyes, the approving admin" struck 2026-10-12, [DEC-179])*, not every active account. |
| **EDSN connection register** | Outbound | A search, an attach, a stale popup open, the staff backfill | ⚠ **New 2026-10-15 by [DEC-182]:** the proof-of-concept service in front of EDSN, searched by EAN or by postcode and house number and asked for master-data updates. Called by the platform only, never by a browser; Simulated in `./dev-up`. When it is down a customer cannot search or add and stored details stay viewable; staff attach through the typed fallback. See [07](../30-integrations/07-edsn-connection-register.md). |
| **Pro6pp** | Outbound | Typing an address (through the platform) | ⚠ **New 2026-10-15 by [DEC-182]:** Dutch address suggestions for the search box. Called by the platform only, with a secret key the product owner sets later; Simulated in `./dev-up`. When it is down or has no key the portals say suggestions are not available and a full postcode with a number, or an EAN, still searches. See [08](../30-integrations/08-pro6pp-address-suggestions.md). |
| **Grid-operator mapping** | Outbound | Daily from the Worker, on demand, and once per unknown code | ⚠ **New 2026-10-15 by [DEC-182]:** PeakPower's service naming grid operators by their party code. Called by the platform only; Simulated in `./dev-up`. When it is down, names read "name not known" until the next lookup. See [09](../30-integrations/09-grid-operator-mapping.md). |

## 4. Role & permission model

Two disjoint identity populations, two portals, two APIs.

```mermaid
flowchart TB
    subgraph cust["Customer realm — two levels · DEC-71"]
        CUSER["customer.user<br/><i>held by every account<br/>of every company</i>"]
        CADMIN["customer.admin<br/><i>the admin role ·<br/>administers the business</i>"]
    end
    subgraph emp["Employee realm"]
        VIEWER["employee.viewer"]
        TRADER["employee.trader"]
        FINANCE["employee.finance"]
        ADMIN["employee.admin"]
    end
    CUSER --> CADMIN
    VIEWER --> TRADER
    VIEWER --> FINANCE
    TRADER --> ADMIN
    FINANCE --> ADMIN
```

Arrows read as *"is a superset of"*: `employee.admin` holds everything.

⚠ **Amended 2026-08-19 by [DEC-71]** — the customer realm was labelled *one role only* and is now two.
The arrow in that realm is deliberately the shallowest one on the diagram: `customer.admin` is
`customer.user` **plus a single capability**, ~~approving or declining a four-eyes action of its own
company~~ ⚠ **amended 2026-10-12 by [DEC-179]:** administering its own business (invitations, role changes, removals, entitlements, the bank account, withdrawals) and no longer approving anything. It carries no wider data access and no other privilege, which is what keeps the amendment to
**[DEC-16]** a qualification rather than the intra-company role model that decision rejected.

### 4.1 Permission matrix

`customer.user` is held by **every** customer account. The column below therefore describes what any
account of any company can do within its own company.

⚠ **Amended 2026-08-19 by [DEC-71]** — a `customer.admin` column is added. It repeats the
`customer.user` column everywhere except **one row**, and a ✅ in it means *inherited*, never
*wider*. Two reading rules for the whole table:

- ~~**⚖** marks an action that, when the company has four-eyes **enabled**, takes effect only after a
  **different admin of the same company** approves it. A ✅ next to ⚖ still means *may initiate*.~~
  ⚠ **Removed 2026-10-12 by [DEC-179]:** no row carries ⚖ any more; every ✅ below takes effect when the account takes the action.
- ~~Deposits carry no ⚖ deliberately **[DEC-71]**.~~

| Capability | customer.user | customer.admin | employee.viewer | employee.trader | employee.finance | employee.admin |
| --- | :--: | :--: | :--: | :--: | :--: | :--: |
| View own company's metering points & data | ✅ | ✅ | — | — | — | — |
| Edit metering point name/description | ✅ | ✅ | — | ✅ | — | ✅ |
| Search EDSN for a connection **[DEC-182]** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Add a connection found in EDSN to own company: electricity grootverbruik ~~at the company's own address, company active and approved by staff~~ ⚠ **Amended 2026-10-20 by [DEC-182] (21):** any address, company active (no staff approval) **[DEC-182]** | — | ✅ | — | — | — | — |
| See the EAN-detail popup: own connections held today; staff any EAN **[DEC-182]** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Attach a connection from an EDSN search or a typed EAN, refresh grid-operator names, fetch EDSN details **[DEC-182]** | — | — | ✅ | ✅ | ✅ | ✅ |
| ~~Approve a company, the staff approval it needs besides being active before it can add a connection itself **[DEC-182] (17)(t)**~~ ⚠ **Removed 2026-10-20 by [DEC-182] (21)(b)** | — | — | ~~✅~~ | ~~✅~~ | ~~✅~~ | ~~✅~~ |
| View any customer's data | — | — | ✅ | ✅ | ✅ | ✅ |
| Create/cancel a trade request for own company | ✅ | ✅ | — | — | — | — |
| Accept/reject **any** offer of own company — acceptance reserves the deposit at once; rejecting releases nothing because nothing is held *(⚠ the ⚖ and the second pair of eyes struck 2026-10-12, [DEC-179]; any active member may accept [F05-R43])* | ✅ | ✅ | — | — | — | — |
| ~~**Approve / decline a four-eyes action of own company [DEC-71]**~~ ⚠ **Removed 2026-10-12 by [DEC-179]** | — | ~~✅~~ | — | — | — | — |
| Create trade request on behalf of a customer | — | — | — | ✅ | — | ✅ |
| Price an offer / set reaction window | — | — | — | ✅ | — | ✅ |
| Confirm or fail a pending trade | — | — | — | ✅ | — | ✅ |
| View own company's wallet & ledger | ✅ | ✅ | — | — | — | — |
| View any wallet & ledger | — | — | ✅ | ✅ | ✅ | ✅ |
| Register a manual bank deposit — fallback only **[DEC-106]** | — | — | — | — | ✅ | ✅ |
| ~~Manual wallet adjustment (with mandatory reason)~~ ⚠ **Reversed 2026-08-19 by [DEC-85]** — chargebacks and reversals are handled in the bookkeeping program; the adjustment-with-a-reason path leaves the platform | — | — | — | — | ~~✅~~ | ~~✅~~ |
| Initiate a deposit for own company, or complete its own simulated checkout — iDEAL **or bank transfer with a platform-issued reference [DEC-106]**, **[DEC-162]** — **admin or trader** ⚠ **Amended 2026-09-23 by [DEC-163]** | ✅ | ✅ | — | — | — | — |
| Initiate a deposit for own company, or complete its own simulated checkout — **viewer** ⚠ **Amended 2026-09-23 by [DEC-163]** — the first row in this table where `customer.user` does not mean every non-admin account | — | — | — | — | — | — |
| **Request a withdrawal to the company bank account [DEC-83]** — admin only **[DEC-163]** | — | ✅ | — | — | — | — |
| **Pay out a requested withdrawal, manually [DEC-83]** | — | — | — | — | ✅ | ✅ |
| **Add / replace a bank account, customer-side — admin only [DEC-165]** — a bank account **cannot be edited once added**, only deactivated | — | ✅ | — | — | — | — |
| **Request a new account for own company [DEC-71]** — the account itself is still created by a PeakPower employee **[DEC-16]**; a customer admin also invites colleagues directly **[DEC-152]** | ✅ | ✅ | — | — | — | — |
| View own company's invoices — number and PDF come from the bookkeeping program **[DEC-88]**, **[DEC-89]** | ✅ | ✅ | — | — | — | — |
| Run / re-run invoicing — produces a **draft** **[DEC-88]** | — | — | — | — | ✅ | ✅ |
| ~~Finalise & push invoice to Odoo~~ ⚠ **Amended 2026-08-19 by [DEC-88]** — push a **draft** to the bookkeeping program; it checks, numbers and issues. The platform never finalises or mints a number | — | — | — | — | ✅ | ✅ |
| ~~Credit an invoice~~ ⚠ **Amended 2026-08-19 by [DEC-99]**, **[DEC-88]** — calculate the delta from a late metering correction and push a **correction draft**; the bookkeeping program credits and numbers it | — | — | — | — | ✅ | ✅ |
| Manage customers & metering points ⚠ **[DEC-182] (6): attaching uses an EDSN search, or a typed EAN marked "not verified by EDSN".** | — | — | — | ✅ | — | ✅ |
| **Set an account's admin flag [DEC-71]** ~~and a company's four-eyes mode — subject to rules **FE-1**/**FE-2**~~ *(⚠ no four-eyes mode since 2026-10-12, [DEC-179])* | — | — | — | ✅ | — | ✅ |
| ~~Manage surcharges per customer~~ ⚠ **Reversed 2026-08-19 by [DEC-73]** — the surcharge left the platform; the bookkeeping program multiplies pushed volume by the topup fee | — | — | — | — | ~~✅~~ | ~~✅~~ |
| Manage peak calendar & ~~tax tariffs~~ **energiebelasting brackets and per-customer reductions [DEC-74]** | — | — | — | — | — | ✅ |
| Manage Montel ticker mapping | — | — | — | ✅ | — | ✅ |
| **Set the price-indication markup percentage — default 2% [DEC-80]** | — | — | — | ✅ | — | ✅ |
| **Configure a BRP — endpoint, credentials, document format [DEC-69]** | — | — | — | — | — | ✅ |
| ~~Manage wallet threshold rules (global)~~ ⚠ **Reversed 2026-08-19 by [DEC-90]** — no thresholds and no low-balance alerts; the pre-trade check **[DEC-41]** is the only reader of the balance | — | — | — | — | ~~✅~~ | ~~✅~~ |
| **Manage employee users & roles** — ⚠ **built 2026-09-18 by [DEC-155]** as the `is_admin` capability (admin-gated staff invite/rename/promote/demote/deactivate/reactivate/resend, proven per request from the DB); the four `employee.*` columns stay the aspirational provider-era vocabulary **[F13-R12]**, so the *built* split is admin-or-not, not viewer/trader/finance/admin | — | — | — | — | — | ✅ |
| **Create / deactivate customer accounts** | — | — | — | ✅ | — | ✅ |
| **Retrieve own company's usage over the customer API [DEC-97]** — net usage only, nothing priced **[DEC-81]** | ✅ | ✅ | — | — | — | — |
| View integration health & message log | — | — | ✅ | ✅ | ✅ | ✅ |
| Replay an inbound message | — | — | — | — | — | ✅ |
| View-as-customer (impersonate, read-only) | — | — | ✅ | ✅ | ✅ | ✅ |
| View audit log | — | — | ✅ | ✅ | ✅ | ✅ |

### 4.2 Rules that hold regardless of role

1. **No employee can move money without a reason string.** Manual adjustments, failed-trade releases
   and credit notes all require a mandatory note that is stored and shown to the customer.
   ⚠ **Amended 2026-08-19 by [DEC-85]** — the *manual adjustment* leaves the platform entirely
   (chargebacks and reversals are handled in the bookkeeping program), so what this rule now governs
   is the failed-trade release, the withdrawal payout **[DEC-83]** and the correction draft
   **[DEC-99]**. The rule itself is unchanged for what remains.
2. **No one can edit history.** Corrections are new entries, never mutations.
3. **Customer data access is always scoped by `customer_id`** at the query layer, not only in the
   controller — see [Security](../20-architecture/07-security.md).
4. ~~**Four-eyes is not required in the first release** but the audit model makes it addable
   ([OQ-09] asks whether high-value trades should require a second approver).~~
   ~~⚠ **Reversed 2026-08-19 by [DEC-71].** Four-eyes is in scope, as a **per-customer-company mode
   with no threshold** — which also **replaces [DEC-33]** and **closes [OQ-85]**, the question that
   existed to supply the threshold figure. When a company has it enabled, the **four** actions listed
   under *The admin flag* (§2.1) take effect only after a **different admin account of
   the same company** approves them; deposits are excluded. ⚠ **Amended 2026-09-10 by [DEC-152]:**
   this rule said **five** when four-eyes shipped on 2026-08-19; **add a user** is reversed out of that
   table entirely, not merely re-approved — a customer `admin` now invites, re-roles and removes
   colleagues of their own business unilaterally, with no second admin's approval **[DEC-150]** —
   leaving **four**. What this rule got right was the mechanism — **[DEC-17]** attribution is what
   carries the approval trail. What it got wrong was the release, and now also the count.~~
   ⚠ **Struck 2026-10-12 by [DEC-179]:** four-eyes is removed entirely; this rule, as amended, is kept above as the record. What stands is the mechanism's premise: **[DEC-17]** attribution records who acted.

5. ~~**A company with four-eyes enabled always has at least two active admin accounts** **[DEC-71]**.
   Rules **FE-1** to **FE-4** in §2.1 are binding on the feature specs, not advisory: no enabling
   below two admins, no deactivation that drops below two, refusal **at submission** if a company
   ends up with one anyway, and no escalation path that lets PeakPower approve on the customer's
   behalf. A control that cannot be satisfied must fail loudly at the moment it is invoked, not
   silently at expiry.~~
   ⚠ **Struck 2026-10-12 by [DEC-179]:** there is no four-eyes mode, so no company needs two admins. The floor is **one** for every company: the last active admin cannot be demoted or removed **[DEC-157]**.

6. ~~**The admin flag grants approval, nothing else** **[DEC-71]**. It is not seniority, not wider data
   access and not a prerequisite for any ordinary action — **[DEC-16]** still gives a non-admin
   account every ordinary privilege.~~
   ⚠ **Reversed 2026-09-10 by [DEC-152].** There is no admin *flag* to grant it any more —
   `is_admin` leaves both the account record and the token, replaced by a **`membershipRole`** of
   `admin`, `trader` or `viewer` per business (§2.1 above). ~~`admin` still grants approval, but that is
   no longer its only effect:~~ ⚠ **Amended 2026-10-12 by [DEC-179]:** `admin` no longer grants approval (there is none); it gates invitations, role changes, removals and entitlements
   **[DEC-150]**, the company bank account and withdrawals **[DEC-163]** — ordinary writes a non-admin account cannot perform,
   which is exactly the "prerequisite for an ordinary action" this rule said did not exist. What
   survives: `admin` still grants **no additional read** — every member of a business sees identical
   business data **[F01-R14]** — and `trader`/`viewer` still differ from each other in nothing but the
   label, so within that pair the role remains a record, not a ladder.
