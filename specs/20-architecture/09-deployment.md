# Deployment

Azure as the default target because .NET Aspire deploys to Azure Container Apps with the least
friction **[OQ-50]**. The design keeps that reversible: everything is a container, the datastore is
standard PostgreSQL, and no Azure-specific service is on the critical path except managed identity
and Key Vault, both of which have direct equivalents elsewhere.

**The Azure estate is greenfield [DEC-56]; the directory above it is not [DEC-66].** Read those two
together, because they are one sentence apart and mean different things.

- **No Azure subscription, no landing zone, no naming standard** to inherit or align with, which
  closes [OQ-64] — in the direction that creates work rather than removes it. The conventions are this
  project's to set, and they are cheapest to set **before the first `deploy/infra` commit**: a naming
  standard adopted after fifty resources exist is a rename exercise, and a subscription layout adopted
  late is a migration. §1.1.
- **But the subscriptions are created *under PeakPower's existing corporate Entra tenant* [DEC-66].**
  "No existing Azure tenancy" was never a statement about the directory, and [OQ-88] closed on exactly
  that distinction. Azure subscriptions have to live in **some** Entra tenant; this one lives in the
  corporate one, which is also where employees already sign in **[DEC-20]**.

⚠ **That is a constraint on this document, not a footnote to it.** It fixes what §1.1.1 can decide, it
decides which directory holds every managed identity in §1.1.4, and it means the Azure control plane
and the employee portal share a single point of failure — see §1.1.5 and §5. What is **not** settled
is *access* to that tenant, which is a dated Phase 0 dependency with a named owner
([Roadmap §2.1](../70-delivery/01-roadmap-and-phasing.md)) rather than an open question.

> **Revised 2026-08-19** on the decision round **[DEC-68]**…**[DEC-112]**. §1.1 is untouched:
> **[DEC-56]**, **[DEC-66]** and **[DEC-67]** stand, and the greenfield-inside-a-corporate-tenant
> story is unchanged. What changed is everything around it. Invoicing mechanics leave the platform
> for the bookkeeping program — numbering **[DEC-88]**, PDF and invoice email **[DEC-89]**, VAT
> **[DEC-76]**, surcharges **[DEC-73]**, invoice payment matching **[DEC-105]** — which takes a
> rendering dependency out of the container images (§3) and a class of traffic off SendGrid
> (§5.1, §9). What arrives is an **incoming-payment ingress** for wallet deposits **[DEC-106]**,
> **per-BRP** endpoint and credential configuration **[DEC-69]**, and an **energiebelasting bracket
> table edited in production** **[DEC-74]** — the first data in this system that a restore cannot
> recover (§6.2). Operationally: **no contractual SLA** **[DEC-103]**, **one named operator**
> **[DEC-104]**, and **no external penetration test** before go-live **[DEC-102]**.

---

## 1. Target topology

```mermaid
flowchart TB
    subgraph internet["Internet"]
        USERS(["Customer users"])
        EMPUSERS(["Employees"])
        BRP(["BRPs<br/><i>PVNed first, configurable [DEC-69]</i>"])
        PSP(["Payment provider<br/><i>iDEAL · none chosen [DEC-86]</i>"])
        BANK(["Bank payment feed<br/><i>deposits by transfer [DEC-106] · [OQ-93]</i>"])
    end

    subgraph azure["Azure — West Europe"]
        FD["Front Door + WAF<br/><i>TLS · caching · rate limiting</i>"]

        subgraph swa["Static hosting"]
            CSPA["Customer portal<br/>Static Web App"]
            ESPA["Employee portal<br/>Static Web App"]
            PSITE["Public site<br/>Static Web App (SSR)"]
        end

        subgraph aca["Container Apps Environment"]
            CAPI["customer-api<br/>2–10 replicas"]
            EAPI["employee-api<br/>2 replicas"]
            WORKER["worker<br/>2–8 replicas<br/><i>scales on queue depth</i>"]
        end

        subgraph data["Data"]
            PG[("PostgreSQL<br/>Flexible Server<br/>zone-redundant HA")]
            REDIS[("Azure Cache<br/>for Redis")]
            BLOB[("Blob Storage<br/>raw BRP payloads<br/><i>no PDFs [DEC-89]</i>")]
            KV["Key Vault"]
        end

        MON["Azure Monitor<br/>+ Application Insights"]
    end

    subgraph ext["External"]
        MONTEL(["Montel<br/><i>via the existing service [DEC-96]</i>"])
        BOOK(["Bookkeeping program<br/><i>numbering · PDF · email · VAT<br/>[DEC-88] [DEC-89] [DEC-76]</i>"])
        IDP(["Microsoft Entra ID<br/>corporate tenant"])
        MAIL(["SendGrid<br/><i>platform notifications only [DEC-89]</i>"])
    end

    USERS --> FD
    EMPUSERS --> FD
    BRP --> FD
    PSP --> FD
    BANK --> FD

    FD --> CSPA
    FD --> ESPA
    FD --> PSITE
    FD --> CAPI
    FD -->|"IP restricted"| EAPI
    FD -->|"/webhooks/brp/* [DEC-69]"| WORKER
    FD -->|"/webhooks/payments [DEC-106]"| WORKER

    CAPI --> PG
    EAPI --> PG
    WORKER --> PG
    CAPI --> REDIS
    EAPI --> REDIS
    WORKER --> REDIS
    WORKER --> BLOB
    CAPI --> BLOB

    CAPI -.->|"managed identity"| KV
    EAPI -.-> KV
    WORKER -.-> KV

    WORKER --> MONTEL
    WORKER --> BOOK
    WORKER --> MAIL
    CAPI --> IDP
    EAPI --> IDP

    CAPI -.-> MON
    EAPI -.-> MON
    WORKER -.-> MON
```

**Three inbound feeds now, not one.** The webhook surface used to be PVNed's alone. **[DEC-69]**
makes it *one adapter per BRP* behind a single route prefix — a BRP is reference data with its own
endpoint, format and credentials (§5), so a second one is a row and a secret rather than a release.
**[DEC-106]** adds an unrelated second ingress: incoming bank payments, matched on a payment
reference the platform issued, crediting the wallet without a human touching it. Both terminate on
the worker, both are authenticated at the edge, and neither is configured in code. ⚠ **[OQ-93]**
decides which payment feed — until it is answered the topology reserves the path and nothing more.

**What left the topology.** Nothing renders a PDF **[DEC-89]**, nothing mints an invoice number
**[DEC-88]**, nothing computes VAT **[DEC-76]**. The node that was `Odoo` is now *the bookkeeping
program* — Odoo, Moneybird or another, **[OQ-69]** — and the arrow into it carries **draft invoices
and ledger entries only**: deposits and withdrawals reach that system through its own bank feed
**[DEC-109]**, not through this one. Smaller platform, larger dependency. Under **[DEC-88]** a failed
push means the customer has no numbered invoice at all, which is why §7 raises that alert to P1.

**There is no contractual SLA [DEC-103].** Every availability number in §6 and §7 is an internal
engineering goal with no remedy attached to it. That changes nothing in the diagram — zone-redundant
HA and a floor of two replicas stay, because both are cheap and both cover ordinary events rather
than rare ones — but it removes the argument that used to settle **[OQ-62]** on its own. A warm
secondary region is now a cost judgement PeakPower makes for its own reasons. §6.1, §9.

### 1.1 Greenfield conventions — [DEC-56], inside the corporate tenant [DEC-66]

No Azure estate exists to align with, so these are decided here rather than discovered later. All of
it is cheap now and expensive after the estate has grown. **One thing above them is already fixed**:
the directory. Everything below is designed *inside* PeakPower's corporate Entra tenant, not beside
it.

#### 1.1.1 Directory, subscriptions and resource groups

| Level | Convention |
| --- | --- |
| **Entra tenant (directory)** | **PeakPower's existing corporate tenant — inherited, not created [DEC-66].** Every subscription below is created under it. ⚠ **No project-owned Entra tenant, at any point, for any reason** — a second directory holding employee accounts splits employee identity, and **[DEC-51]** (MFA as tenant policy) and **[DEC-53]** (break-glass covering the outage of *the* provider) are both written against a single one. The customer-facing **External ID tenant** **[F13-R03]** is a separate tenant *for customers* and is not an exception to this: it holds no employee account |
| Subscriptions | **Two: `peakpower-prod` and `peakpower-nonprod`**, both under the corporate tenant. Production isolated at the billing and policy boundary, which is the only boundary Azure enforces without effort. Dev and Test share the non-prod subscription. ⚠ The subscription boundary is **not** an identity boundary — it isolates billing, policy and blast radius, and both subscriptions still trust the one directory |
| **Management group** | One, `mg-peakpower`, holding both subscriptions, so the Azure Policy assignments in §1.1.4 attach **once** rather than twice and a third subscription inherits them by existing. ⚠ Creating it needs a permission at the **tenant root**, which is the corporate tenant's to grant — the first place the access dependency bites |
| Resource groups | One per environment per lifecycle: `rg-peakpower-app-{env}-weu`, `rg-peakpower-data-{env}-weu`, `rg-peakpower-shared-{env}-weu`. Data is separated from application because it outlives it — a redeploy must never be able to take the database with it |
| Region | **West Europe** primary, per §1. A second region is [OQ-62] |

#### 1.1.2 Naming standard

`{org}-{type}-{workload}-{env}-{region}-{instance}`, lowercase, hyphen-separated, with the
abbreviation-only forms where Azure forbids hyphens or caps the length:

| Resource | Pattern | Example |
| --- | --- | --- |
| Container App | `ca-{component}-{env}-{region}` | `ca-customerapi-prod-weu` |
| Container Apps environment | `cae-peakpower-{env}-{region}` | `cae-peakpower-prod-weu` |
| PostgreSQL Flexible Server | `psql-peakpower-{env}-{region}` | `psql-peakpower-prod-weu` |
| Redis | `redis-peakpower-{env}-{region}` | `redis-peakpower-prod-weu` |
| Key Vault | `kv-pp-{env}-{region}` — ≤ 24 chars, globally unique | `kv-pp-prod-weu` |
| Storage account | `stpp{env}{region}{nn}` — lowercase alphanumeric only, ≤ 24 | `stppprodweu01` |
| Static Web App | `swa-{app}-{env}-{region}` | `swa-customerportal-prod-weu` |
| Front Door | `afd-peakpower-{env}` | `afd-peakpower-prod` |
| Managed identity | `id-{component}-{env}-{region}` | `id-worker-prod-weu` |

Environments are `dev`, `tst`, `prod` — three letters, always, so no name is a prefix of another.

#### 1.1.3 Tags, mandatory on every resource

`workload=peakpower`, `env`, `owner`, `cost-centre`, `data-classification`
(`personal` / `financial` / `operational`, matching [Security](07-security.md) §7), `managed-by=iac`.
Enforced by Azure Policy at the subscription, so an untagged resource cannot be created rather than
being found later in a cost review.

#### 1.1.4 The landing zone is ours to build — inside a directory that is not

No inherited guardrails means no inherited protection. Minimum baseline before production carries
real data:

- **Azure Policy**: deny public blob access, deny resources outside the approved regions, require
  TLS 1.2 minimum, require the mandatory tags. Assigned at `mg-peakpower` (§1.1.1) so the two
  subscriptions cannot drift apart.
- **Diagnostic settings** to one Log Analytics workspace per environment, set by policy rather than
  by hand.
- **Network**: private endpoints for PostgreSQL, Key Vault and Storage; the Container Apps
  environment on a delegated subnet. Greenfield means this is designed once, correctly, instead of
  retrofitted around a running system.
- **RBAC**: no standing owner assignments, PIM-style just-in-time elevation for the two humans who
  need it, and every production data path through managed identity ([Security](07-security.md) §8).
  ⚠ **Every one of those principals is an object in the corporate Entra tenant [DEC-66]** — see
  below, because this is where an inherited directory stops being a detail.

#### 1.1.5 What an inherited directory constrains — [DEC-66]

**[DEC-66]** is not only an identity decision. Three consequences land squarely on this design:

| Constraint | What it means here |
| --- | --- |
| **Managed identities live in the corporate directory, not in the subscription** | A user-assigned managed identity (`id-{component}-{env}-{region}`, §1.1.2) is an Azure resource *and* a **service principal in the corporate Entra tenant**. So the naming standard in §1.1.2 is not only ours to keep tidy — those names appear in a directory shared with the rest of PeakPower, which is an argument for the `id-…-peakpower-…` prefixes rather than bare component names. Their **lifecycle** is shared too: a directory-wide cleanup, conditional-access policy or app-registration restriction applies to them |
| **Some steps need permissions only a tenant administrator holds** | Creating `mg-peakpower`, assigning policy at the management group, granting **admin consent** for the two portal app registrations **[F13-R03]**, and creating the customer-facing External ID tenant. None is the delivery team's to do. All of them are why tenant access is a **dated Phase 0 dependency** ([Roadmap §2.1](../70-delivery/01-roadmap-and-phasing.md)) rather than a setup task |
| **The Azure control plane and the employee portal share one directory, and therefore one outage** | An Entra outage does not merely stop employees signing in to the portal — it stops anyone signing in to the **Azure portal, CLI and pipelines** as well. That is the concrete reason break-glass enablement is a **database row** and not App Configuration or a portal action (§5, **[DEC-53]**), and the reason break-glass alerting must not route through anything federated to Entra **[F13-R37]**. Before **[DEC-66]** this was a plausible-sounding precaution; it is now a stated property of the deployment |

> ✅ **The question this section used to carry is answered.** It asked whether a Microsoft 365 / Entra
> tenant already existed for the new Azure subscriptions to sit under, since **[DEC-20]** assumed one
> and **[DEC-56]** said there was no Azure tenancy. **[DEC-66]** answers it: the corporate tenant
> **exists**, the subscriptions sit under it, and **[DEC-56]** is clarified rather than reversed —
> everything in §1.1 stands unchanged. [OQ-88] is closed.
>
> ⚠ **What replaces it is a dependency, not a question.** *Access* to that tenant is granted by
> whoever administers it, outside the delivery team, and is tracked with a named owner and a date in
> [Roadmap §2.1](../70-delivery/01-roadmap-and-phasing.md). Do not look for it in §10 or in
> [80-open-questions.md](../80-open-questions.md) — it is in neither, on purpose. **[DEC-67]** puts it
> on the critical path by choice: the `customer_id` claim-mapping spike **[F13-R32]** runs against
> this tenant. See **[R-24]**.

## 2. Environments

⚠ **As built 2026-12-16 by [DEC-236]:** the proof of concept runs on two Hetzner Cloud servers, Staging and Production, with Docker Compose, not on Azure. What exists today, with the servers, host names, operating systems and how a release reaches each, is §11. The table below is the original Azure design.

| Environment | Purpose | Data | Scale | Access |
| --- | --- | --- | --- | --- |
| **Local** | Development | Seeded, synthetic | Aspire on one machine, plus the sibling web checkout **[DEC-55]** | Developer |
| **Dev** | Integration, shared | Synthetic + third-party stubs | Minimal | Team |
| **Test / Acceptance** | UAT, third-party integration testing | Anonymised production-shaped | Production-like | Team + stakeholders |
| **Production** | Live | Real | Full | Restricted, no standing DB access |

**Test must be production-shaped in data volume**, not only in configuration. An invoice run over 10
customers proves nothing about an invoice run over 500 metering points, and the interval-data query
plans only diverge at volume.

**Every environment is now deployed by two pipelines [DEC-55]**, so "what is in Dev" is two commit
SHAs rather than one. Each environment surfaces both, on the health endpoint and in the portal
footer — a bug report against a front-end version is unactionable without the API version behind it.

### 2.1 Production now holds data no other environment can derive — [DEC-74]

**[DEC-74]** brings energiebelasting back into scope as a **versioned, editable bracket table** —
tier boundaries and €/kWh rates per year, plus the per-customer reduction or exemption for the
minority who do not pay the standard rate (growers are the example the source names). An employee edits it **in production**,
in the employee portal, and there is no upstream feed to re-ingest it from. That breaks an assumption
this table quietly made, namely that every environment differs only in configuration and data volume.

| Consequence | What it forces |
| --- | --- |
| **Parity is a copy, not a deployment** | Dev and Test cannot be levelled by redeploying; the bracket table has to be exported from production and loaded, which no migration does for you. A calculation tested against last year's brackets is a wrong test and the error is **silent** — the run completes and produces a number, just not the right one |
| **A restore can undo an edit** | Point-in-time recovery rolls the table back with everything else and nothing re-applies what the employee typed. §6.2 |
| **Anonymisation must not touch it** | Test data is anonymised production-shaped data; the brackets are *not* personal data and must survive that pass intact, or the environment that is meant to prove the calculation is the one that cannot |

The same holds, with a smaller blast radius, for the price-indication markup **[DEC-80]** and the BRP
registry **[DEC-69]**: both are production-edited reference data whose only source of truth is the
database row.

## 3. Sizing

| Component | Dev | Test | Production (year 1) |
| --- | --- | --- | --- |
| customer-api | 0.5 vCPU / 1 GB × 1 | 1 / 2 × 1 | **1 / 2 × 2–10** |
| employee-api | 0.5 / 1 × 1 | 1 / 2 × 1 | **1 / 2 × 2** |
| worker | 1 / 2 × 1 | 1 / 2 × 1 | **2 / 4 × 2–8** |
| PostgreSQL | Burstable B1ms | GP D2ds v5 | **GP D4ds v5, zone-redundant HA, 512 GB** |
| Redis | Basic C0 | Standard C1 | **Standard C1** |
| Blob | LRS | LRS | **GRS** with lifecycle rules |

Scaling rules:

| Component | Rule |
| --- | --- |
| customer-api | HTTP concurrency > 50/replica → scale out; min 2 |
| worker | Hangfire queue depth > 100 → scale out; min 2 |
| Both | Scale in only after 10 minutes below the threshold, to avoid flapping |

Minimum 2 replicas everywhere so a rolling deployment never drops to zero capacity.

**No PDF-rendering capacity is sized, and none is installed [DEC-89].** The bookkeeping program
renders the invoice document and emails it, so the container images carry **no headless browser, no
rendering engine and no font packages**, and the worker's allocation covers ingestion, calculation
and queue processing only. The saving is not the vCPU — it is a class of dependency. A headless
Chromium is typically the largest single contributor to an image's size, the most frequent source of
base-image CVEs to patch, and the reason PDF workloads need memory headroom unrelated to the business
logic. The worker row above is unchanged because it was never sized for rendering; what changed is
that it can no longer be asked to render, and neither can a future revision without reopening
**[DEC-89]**.

What this round *adds* to sizing is bounded and moves nothing in the table: one ingestion adapter per
BRP **[DEC-69]** on the same worker; incoming-payment matching **[DEC-106]**, which is one indexed
lookup per payment on a reference the platform issued; the energiebelasting calculation **[DEC-74]**,
which runs inside the existing monthly and annual jobs over data already in PostgreSQL; and the
customer usage API **[DEC-97]**, which is read traffic on `customer-api` against the same interval
data the portal already queries — it scales on the existing HTTP-concurrency rule, and its shape
firms up when **[OQ-95]** chooses between an API and a file drop.

## 4. Pipelines — two of them [DEC-55]

**[DEC-55] splits one pipeline into two, plus a publishing step between them.** The two are
independent — either can ship without the other — which is the point of the decision and also the
thing that has to be managed, because a contract change now lands in two releases instead of one.

### 4.1 Platform pipeline — `peakpower-platform`

```mermaid
flowchart LR
    PR["Pull request"] --> B["Build<br/>restore · compile · analyse"]
    B --> UT["Unit + architecture tests"]
    UT --> IT["Integration tests<br/>Testcontainers"]
    IT --> SEC["Security scan<br/>deps · secrets · SAST"]
    SEC --> OAS["Emit OpenAPI<br/>customer + employee<br/><i>snapshot test gates it</i>"]
    OAS --> CLI["Generate + publish<br/>npm client packages<br/><i>on merge to main</i>"]
    CLI --> IMG["Container images<br/>tagged with commit SHA"]
    IMG --> DEV["Deploy → Dev<br/><i>automatic</i>"]
    DEV --> API["API smoke<br/>health · contract"]
    API --> TST["Deploy → Test<br/><i>automatic on main</i>"]
    TST --> UAT["UAT sign-off<br/><i>manual gate</i>"]
    UAT --> PROD["Deploy → Production<br/><i>manual approval</i>"]
    PROD --> SMOKE["Production smoke test"]
    SMOKE --> OK{"Healthy?"}
    OK -->|no| RB["Roll back<br/>to previous revision"]
    OK -->|yes| DONE(["Done"])

    classDef gate fill:#78350f,stroke:#f59e0b,color:#fff
    class UAT,PROD gate
```

**The `SEC` stage is the whole pre-go-live security assurance — [DEC-102].** No external penetration
test is budgeted, so dependency scanning, secret scanning and SAST on every pull request are not the
first layer of a defence in depth; they are the layer. **[NFR-36]**
([Non-functional requirements](08-non-functional-requirements.md)) assumed a test and is amended to
say so. The residual risk is recorded here rather than dropped, because the pre-go-live gate now
contains one fewer step than it did and that should be visible:

| Accepted residual risk **[DEC-102]** | Why the automated scans miss it | What partially compensates |
| --- | --- | --- |
| **Authorisation flaws** — one customer company reading another's data | SAST cannot see that a query is missing its tenant predicate; it is a logic defect, not a pattern | The tenancy tests in the integration suite, and the fact that customer scoping is enforced in one place ([Security](07-security.md)) rather than per endpoint |
| **Business-logic abuse** — trading, wallet and withdrawal **[DEC-83]** flows ~~and four-eyes **[DEC-71]**~~ exercised out of order or concurrently | No scanner models a domain. ~~Four-eyes in particular is new this round and is exactly the kind of state machine a tester attacks~~ *(four-eyes removed 2026-10-12, [DEC-179])* | Integration tests written against the trade and withdrawal states, and **[DEC-17]** recording the acting account on every action, which makes abuse visible after the fact even when it is not prevented |
| **Infrastructure exposure** — a misconfigured private endpoint, an over-broad role assignment | Azure Policy (§1.1.4) denies the configurations it knows about; it does not attack the estate | Policy assigned once at `mg-peakpower`, no standing owner assignments, and every production data path through managed identity |

This is a decision with a date, not an oversight. An external test is the ordinary way to find the
first two rows, it is priced in days of a specialist's time, and declining it means the first
adversarial read of this system is a real one. If the budget reappears, the highest-value target is
the **customer-scoping boundary**, not the perimeter — the perimeter is Front Door and a WAF that
somebody else maintains.

### 4.2 Web pipeline — `peakpower-web`

```mermaid
flowchart LR
    WPR["Pull request"] --> WB["Build<br/>npm ci · lint · tsc"]
    WB --> WUT["Unit tests<br/>Vitest"]
    WUT --> WSEC["Security scan<br/>npm audit · secrets"]
    WSEC --> WBUILD["Bundles<br/>three Angular 22 apps"]
    WBUILD --> WDEV["Deploy → Dev<br/><i>automatic</i>"]
    WDEV --> E2E["E2E smoke<br/>Playwright<br/><i>against Dev, both sides</i>"]
    E2E --> WTST["Deploy → Test<br/><i>automatic on main</i>"]
    WTST --> WUAT["UAT sign-off<br/><i>manual gate</i>"]
    WUAT --> WPROD["Deploy → Production<br/><i>manual approval</i>"]
    WPROD --> WSMOKE["Production smoke test"]

    classDef gate fill:#78350f,stroke:#f59e0b,color:#fff
    class WUAT,WPROD gate
```

**The E2E suite lives with the web pipeline** ([Solution structure](02-solution-structure.md) §1.2)
and is the only stage that exercises both sides together. It is therefore the backstop for the
property **[DEC-55]** removes — a breaking contract change no longer fails a single build — and a
nightly run against both `main` branches is what stops the gap between them growing unobserved.

### 4.3 The client-publishing step, and its versioning story

| Question | Answer |
| --- | --- |
| What is published | `@peakpower-nl/api-client-customer` and `@peakpower-nl/api-client-employee`, generated from the two OpenAPI documents. ⚠ **Scope corrected 2026-09-03 [DEC-116]**: GitHub Packages requires the scope to match the owner, and the organisation is `peakpower-nl` (`[OQ-100]`) |
| Where | **GitHub Packages** **[DEC-116]**, closing the choice this row left open ([Solution structure](02-solution-structure.md) §8). ⚠ **Nothing is published in slice 1** — no CI, no registry, no deployment — so what exists is the fallback: the generated clients are committed as npm **workspace packages** in `peakpower-web`, guarded by a regenerate-and-diff staleness check that runs inside that repository's own `npm test` |
| When | On merge to `main` in the platform repository. **Not on every pull request** — a pull-request build generates and compiles the client to prove it can, and publishes nothing |
| Version | `MAJOR.MINOR.PATCH` derived from the OpenAPI diff, not from the platform's build number: a **removed or narrowed** field or endpoint is a **major**; an added optional field is a minor; anything else is a patch. The build number goes in the pre-release suffix |
| Who consumes it | `peakpower-web`, from its lockfile. A bump is an ordinary reviewable pull request |
| What gates it | The existing OpenAPI snapshot test ([Solution structure](02-solution-structure.md) §6). An unreviewed contract change fails the platform build before anything is published |

⚠ **The version number is the whole control.** If the diff-to-semver rule is advisory, a consuming
build picks up a breaking change silently and the failure surfaces at runtime in a browser — which is
precisely the outcome the generated client existed to prevent. Automate the classification; do not
leave it to whoever writes the release note.

### 4.4 Deployment order, and why expand/contract now applies twice

The two pipelines deploy independently, so the HTTP contract has become a compatibility boundary in
the same way the database schema already was:

| Rule | Reason |
| --- | --- |
| **API deploys before web**, always | The new bundle may use new fields; the old bundle must keep working against the new API. Same ordering argument as migrations, one layer up |
| **API changes are additive within a release** | A field removed in the same release that stops using it leaves no window in which either version of the front-end works with either version of the API |
| **Rolling back the API can strand a deployed bundle** | Roll back both, or forward-fix. This is stated so it is decided in advance rather than at 2am |
| **Contract-breaking changes are expand/contract**: add the new shape, ship both pipelines, remove the old shape a release later | Exactly the [Database design](04-database-design.md) §7 rule, applied to JSON instead of DDL |

### 4.5 Deployment mechanics

- **Rolling with health gates.** Container Apps revisions; traffic shifts only after readiness
  probes pass.
- **Migrations run first, as a job**, before any new revision receives traffic
  ([Solution structure](02-solution-structure.md) §4).
- **Expand/contract** for breaking schema changes, so the previous revision keeps working during the
  shift.
- **Rollback is a traffic shift** back to the previous revision — seconds, not a redeploy. This only
  works because migrations are forward-compatible, which is why the expand/contract rule is not
  optional.
- **Feature flags** for anything that must be dark-launched. ~~particularly invoicing.~~
  ⚠ **Amended 2026-08-19 by [DEC-88], [DEC-89] and [DEC-74]** — "invoicing" is no longer one thing
  this platform owns end to end, so the flag has to be named more precisely. What needs one now: the
  **draft-invoice push** **[DEC-88]**, because it writes into a system of record outside this one and
  must be dark-launchable per environment; the **energiebelasting calculation** **[DEC-74]**, so the
  bracket table can be loaded and reconciled before any amount is pushed; and the **bank-transfer
  deposit route** **[DEC-106]**, which cannot go live before **[OQ-93]** names the feed it consumes.

### 4.6 The proxy's request-size limit — [DEC-174], added 2026-10-05

⚠ **Amended 2026-10-09 by [DEC-177] (6):** the admin legal-documents limit is **22m**, not 12m: an upload is now two PDFs of up to 10 MiB each (an English and a Dutch one) plus multipart overhead. The values below were raised from 12 to 22 by DEC-177.

The proxy's global `client_max_body_size` is **2 MB**, which suits every JSON API. The legal-document upload ([F16-R32](../10-features/F16-legal-documents.md), two 10 MiB PDFs plus multipart overhead) needs more, for one route:

| Host | Location | Limit |
| --- | --- | --- |
| **Admin (employee) host only** | `location ^~ /api/v1/legal-documents` | `client_max_body_size 22m;` |
| Customer host | — | stays **2 MB**; it has no upload route |

A nested `location` does **not** inherit the parent's `proxy_pass`, so the new location **repeats the proxy directives of that server's `location /` exactly**; a limit added without them would answer `404` or `502`. Every test that pins the nginx template is updated in the same change (the AppHost VM-override tests among them). The API's own request-size metadata (22 MiB) and the domain's 10 MiB check per file sit behind it: the proxy answers its own HTML `413` to anything over 22 MB, and between 10 MiB for a file and 22 MB for the body the API answers a `413` problem document. `VmOverrideTests` pin the single `22m`, its one host and path, and the exact copy of the proxy directives. ⚠ No `nginx -t` was run when it was built; run one on the VM or in CI.

## 5. Configuration & secrets

| Kind | Where |
| --- | --- |
| Non-secret configuration | Container App environment variables from IaC |
| Secrets | Key Vault, read via managed identity at startup and on rotation — including the **SendGrid API key [DEC-48]**, scoped to send only |
| Reference data (calendars, tariffs, surcharges, **feed-in tariffs [DEC-44]**, ~~**four-eyes thresholds [DEC-33]**~~, tickers) | **Database, editable in the employee portal** — never configuration **[NFR-54]** |
| Feature flags | Azure App Configuration or a database table |
| Break-glass enablement **[DEC-53]** | **A database row, deliberately not App Configuration and not a portal action** — the switch must be reachable when Entra, and therefore the Azure control plane, is not. ⚠ **[DEC-66] turns that from a precaution into a fact**: the Azure control plane authenticates against the **same corporate tenant** as the employee portal (§1.1.5), so one outage takes both. A switch that needs the Azure portal to flip is a switch that is unavailable exactly when break-glass is needed. [Security](07-security.md) §3.2.5 |

⚠ **As built 2026-10-01 by [DEC-169] — the ENTSO-E settings.** The day-ahead job reads `EntsoE:SecurityToken` (env `EntsoE__SecurityToken`; compose `${ENTSOE_SECURITY_TOKEN:-}`, **optional** — with none the job idles after one warning), `EntsoE:BaseUrl` (default `https://web-api.tp.entsoe.eu/api`), `EntsoE:BiddingZone` (default `10YNL----------L`), `DayAheadIngestion:Interval` (30 min) and `DayAheadIngestion:BackfillFrom` (⚠ **2026-01-01** since [DEC-172]; it was 2020-01-01); the price-indication spread is `ForwardPrices:SellSpreadPercent` (default 2, 0–20). All are documented in `deploy/env.example`, the token is a secret and is set in the VM's `.env` as `ENTSOE_SECURITY_TOKEN`, and it is never logged. ⚠ **As built 2026-10-02 by [DEC-172]:** with a token the first tick loads everything from `BackfillFrom` in about a dozen requests (`MaxChunksPerTick` 12); after that only new days are fetched, tomorrow's from about 13:00; rows before `BackfillFrom` are deleted; with no token no day-ahead price is stored or served. The token comes from registering at transparency.entsoe.eu and emailing transparency@entsoe.eu (*Restful API access*), then *My Account Settings → Web API Security Token → Generate* ([06 ENTSO-E](../30-integrations/06-entsoe-day-ahead.md) §2). ⚠ **[DEC-180]: the new `DayAheadIngestion:` and `SavedCosts:` keys, all with working defaults, none in the compose file.**

⚠ **As built 2026-10-16 by [DEC-182] (4) — the connection-register settings, on `feature/ean-search`; not on the VM until the landing.** **Checked 2026-10-16 against `deploy/docker-compose.yaml` and `deploy/env.example` at platform `0c17204`; neither file changed up to the final review's tip `45b5ead`, which added `Edsn:SearchMasterDataBudget` and the host-wide lookup ceilings as code defaults, set by their configuration keys only (as the other `Edsn:*` settings):** the committed file equals a fresh `aspire publish`, and the diff of the build is exactly nine lines. The compose file gains four settings, each with a default, in those nine lines (four on each API, lines 91 to 94 and 131 to 134, and one on the Worker, line 174), so the VM works without extra settings: `Edsn__BaseUrl: "${EDSN_BASE_URL:-https://ke-edsn-rest-api-poc-preprod-813732417868.europe-west4.run.app}"` on both APIs; `GridOperatorMapping__BaseUrl: "${GRID_OPERATOR_MAPPING_BASE_URL:-https://ke-gridoperator-costs-g3yecgunzq-ez.a.run.app}"` on both APIs and the Worker; `Pro6pp__BaseUrl: "${PRO6PP_BASE_URL:-https://api.pro6pp.nl}"` and `Pro6pp__AuthKey: "${PRO6PP_AUTH_KEY:-}"` on both APIs, never on the Worker. The three addresses are the product owner's own and stay overridable; `PRO6PP_AUTH_KEY` is a secret parameter, empty until the product owner fills it in the VM's `.env`, and until then address suggestions say they are not available while a full postcode with a number, and an EAN, still search. The parameters use `DefaultsTo`, not "refuses to start", so an empty value degrades a feature and never stops the stack. `deploy/env.example` documents all four variables. `./dev-up` sets the three `*__Provider=Simulated` keys, so a developer's stack calls none of the services. The landing gate that waited for an EDSN address is closed by that default ([DEC-182] (16)): after the deploy the operator runs one signed-in search, which must not answer 503. ⚠ **Amended 2026-10-20 by [DEC-182] (21):** the landing applies **two** migrations (44 and 45; migration 46 never left the branch) and has no approval step (the runbook's step 7 is deleted): a company admin of an ACTIVE company adds a connection itself, whatever its address. While `DEMO_BANK_VERIFICATION_SIMULATOR` is on, anybody who holds an application id can make a company active and so let it add connections and read their stored EDSN master data; the runbook says so in its simulator section and advises setting it to false on the VM unless the demo needs it (platform `DEPLOYING.md` at `fc2daad`; [DEC-182] (21)(e)).

No secret ever exists in source control, a container image, or a pipeline log. Verified in CI
**[NFR-34]**.

### 5.1 SendGrid — a lead-time dependency, not a configuration line [DEC-48]

**[DEC-48]** names the provider; the work it implies is DNS, and DNS is usually owned by somebody who
is not on this project. **[DEC-47]** raises the stakes: invoices now travel on the same channel as
offer notifications, so a mail path that lands in spam is a billing problem as well as a trading one.

| Item | Detail | Lead time |
| --- | --- | --- |
| Dedicated sending domain | e.g. `mail.peakpower.nl`, separate from the corporate mail domain so a marketing sender cannot damage transactional reputation | Days — needs a decision and a DNS owner |
| SPF | Include SendGrid's mechanism in the sending domain's record | DNS change |
| DKIM | CNAMEs for SendGrid's signing keys, published on the sending domain | DNS change |
| DMARC | Published at `p=reject` for the sending domain, with a reporting address that someone reads | ⚠ Longest item — start at `p=none`, read the reports, then tighten. Rushing to `p=reject` before the reports are clean silently drops real mail |
| Reputation warm-up | Transactional volume is low, so this is minor — but the first invoice run is the first burst, and it should not be the first send | Schedule before the first invoice run |
| Processor agreement | SendGrid touches personal data — name, email, invoice PDFs. Required under [Security](07-security.md) §7.1 **[OQ-58]** | Legal, parallel |

**Start this in phase 0.** It costs nothing to begin and it blocks go-live if left; nothing else in
this document has a dependency on a third party's DNS.

## 6. Backup & recovery

| Asset | Backup | RPO | RTO |
| --- | --- | --- | --- |
| PostgreSQL | Automated + PITR, 35-day retention | **5 min** | **< 4 h** |
| Blob storage | GRS with soft delete and versioning | Near-zero | < 1 h |
| Configuration & IaC | Git | — | Redeploy |
| Secrets | Key Vault soft delete + purge protection | — | < 1 h |

Recovery procedures are documented and rehearsed quarterly **[NFR-30]**. A restore that has never
been performed is not a backup.

### 6.1 Disaster recovery

Single-region with zone redundancy for the first release. A regional outage means downtime bounded by
a cross-region restore from geo-redundant backup — hours, not minutes. Whether that is acceptable is
**[OQ-62]**; a warm secondary region roughly doubles the infrastructure cost.

## 7. Monitoring & alerting

| Alert | Threshold | Severity |
| --- | --- | --- |
| API 5xx rate | > 1% over 5 min | **P1** |
| API p95 latency | > 2× target over 10 min | P2 |
| PVNed webhook failures | any 5xx | **P1** |
| No PVNed message received | > 6 h during expected window | **P1** |
| Hangfire critical queue depth | > 20 for 5 min | **P1** |
| Wallet ledger mismatch | any | **P1** |
| Unconfirmed accepted trade | > 4 h | P2 |
| **Break-glass enabled or used [DEC-53]** | any — success or failure | **P1**, over this path and never over the notification outbox. [Security](07-security.md) §3.2.3 |
| **Day-ahead curve incomplete** at the completeness check | any, 22:00 **[DEC-36]** | **P1** — a missing price blocks invoicing for the day **[F08-R07]**, and the manual-entry window closes at midnight ⚠ **[DEC-180] (7): built as the alert kind `DAY_AHEAD_PRICES_MISSING`, from 15:00 Amsterdam, a row and a panel on Data & feeds; it pages nobody and there is no manual-entry window.** |
| Montel feed stale | > 30 min in market hours | P2 |
| **SendGrid delivery failures [DEC-48]** | > 5% of a run, or any bounce on an invoice | P2, **P1 if offer notifications are affected** — a 30-minute window is not survivable by a retry |
| Odoo push failing | > 3 consecutive | P2 |
| Database CPU | > 80% for 15 min | P2 |
| Database storage | > 85% | P2 |
| Certificate expiry | < 21 days | P2 |

P1 pages; P2 raises a ticket during business hours. **[OQ-63]** covers who is on the rota.

## 8. Portability

If Azure is not the answer **[OQ-50]**:

| Azure component | AWS | GCP | Self-hosted |
| --- | --- | --- | --- |
| Container Apps | ECS Fargate / App Runner | Cloud Run | Kubernetes / Nomad |
| PostgreSQL Flexible Server | RDS / Aurora PostgreSQL | Cloud SQL | PostgreSQL + Patroni |
| Blob Storage | S3 | Cloud Storage | MinIO |
| Cache for Redis | ElastiCache | Memorystore | Redis |
| Key Vault | Secrets Manager | Secret Manager | Vault |
| Front Door | CloudFront + WAF | Cloud Armor + LB | nginx + WAF |
| Monitor | CloudWatch + X-Ray | Cloud Operations | Grafana stack |

The migration cost sits in IaC and pipelines, not in the application. Aspire's deployment
integration is the main Azure-specific convenience being given up.

## 9. Cost drivers

Ranked, so the conversation starts in the right place:

1. **PostgreSQL** — the largest line, driven by HA and storage growth from interval data.
2. **Container Apps** — driven by minimum replica counts more than by load at this scale.
3. **Blob storage** — grows steadily with raw message retention; lifecycle rules to cool and archive
   tiers matter more than they look.
4. **Front Door / WAF** — fixed.
5. **Monitoring** — log volume, easily the biggest surprise if sampling is not configured.
6. Redis, Key Vault, Static Web Apps, SendGrid, the private package feed — minor. Transactional
   volume is one invoice per customer per month plus offer notifications; SendGrid's cost here is a
   rounding error next to the DNS work behind it **[DEC-48]**, §5.1.

## 11. As built: servers and environments — [DEC-235], [DEC-236]

Added 2026-12-16 (PX-166, the Jira ticket for this record). Sections 1 to 9 are the original Azure design. This section is what actually runs. Update it in the same change whenever a server, host name, operating system or deploy step changes.

### 11.1 The two servers

| | **Staging** | **Production** |
| --- | --- | --- |
| Provider and type | Hetzner Cloud **CPX42** (8 shared AMD vCPU, 16 GB RAM, NVMe disk) | Hetzner Cloud **CPX42**, the same type |
| Operating system | **Ubuntu Server 24.04 LTS** | **Debian** (current stable, 13 "trixie") |
| Public IPv4 address | `2.28.119.86` | `94.130.229.248` |
| Customer portal | `app.staging.peakpower.nl` | `app.peakpower.nl` |
| Back office | `admin.staging.peakpower.nl` | `admin.peakpower.nl` |
| Deploy | automatic, after every green push to `main` of either repository | by hand only, the *Deploy image* workflow behind the GitHub Environment `production` (required reviewer), with a tag that already ran on Staging |
| Deploy login (SSH) | user `peakpower` (moved from `root` on 2026-12-16) | user `peakpower` |
| Self-hosted GitHub Actions runners | yes, two (repository `github-self-hosted-runner`, Docker-in-Docker sidecar) | **none** |
| Data | test data, Kikker's EANs (electricity connection numbers) for the PVNed feed trials | real customers only; starts with an empty database, nothing copied from Staging |

Both servers were named "the VM" before 2026-12-16; that VM is now **Staging**. Never call Staging "Production".

**Why Production runs Debian and Staging Ubuntu (owner's decision, 2026-12-16).** In November 2026 the kernel use-after-free bug CVE-2026-98432 (a flaw in the Linux IPv4 TCP code that could let an attacker run code in the kernel) stayed unpatched in Ubuntu 24.04 for about two weeks (reported 2026-11-05, fixed kernel 6.8.0-149 released 2026-11-19), and the Staging VM needed a hand-made firewall rule in between. The owner chose Debian for Production so kernel security fixes arrive faster through Debian's security team. Staging stays on Ubuntu because it already works and hosts the runners; the two operating systems run the same container images, so nothing in the application depends on the choice.

**Patching.** Both servers take security updates automatically (`unattended-upgrades`, which Debian does not install by default) and reboot by hand when a new kernel needs it (`/var/run/reboot-required`). Docker CE comes from Docker's own apt repository for each distribution (`download.docker.com/linux/ubuntu` on Staging, `.../linux/debian` on Production).

**Firewall and SSH.** Docker publishes only ports 80 and 443 to the internet, on the proxy (80 only answers the certificate challenge and redirects to HTTPS); the APIs, the Worker and the telemetry dashboard listen on `127.0.0.1` only (`deploy/docker-compose.vm.yaml`), PostgreSQL publishes nothing, and the dashboard is reached through an SSH tunnel. ⚠ As of 2026-12-16 Production has **no host firewall and no IP allow-list** (owner's choice while setting it up), and SSH keeps Debian's defaults (password login allowed, root included). The runners that deploy connect from Staging (`2.28.119.86`), so any later SSH allow-list must keep that address.

**The deploy user (owner's decision 2026-12-16, both servers).** GitHub Actions logs in as `peakpower`, never as `root`: a user with no password (key only), in the `docker` group, whose `authorized_keys` entry for the deploy key forbids port, agent and X11 forwarding and terminals (`no-port-forwarding,no-agent-forwarding,no-X11-forwarding,no-pty`). Membership of `docker` is still equivalent to root on that machine, so the deploy key is guarded like a root key; what the user adds is a login that cannot open a terminal or tunnels. The operator keeps working as `root`: the real folders are in `peakpower`'s home, and root has symbolic links to them (`/root/peakpower -> /home/peakpower/peakpower`, `/root/peakpower-backups -> /home/peakpower/peakpower-backups`), so `cd ~/peakpower/deploy && docker compose ...` works the same for both users and drives the one Compose project `peakpower`. The link points from root to `peakpower` because `/root` is closed to other users (mode 700). Edit `.env` in place (it stays owned by `peakpower`, mode 600). The CI runners on Staging (`~/github-self-hosted-runner`) stay under `root`; they are not part of the deploy.

### 11.2 What is on each server

No source code. Only Docker, and one directory, `/home/peakpower/peakpower/deploy` (`~/peakpower/deploy` of the deploy user), holding:

- `.env`: every secret and setting of that environment (its own database password, mail key, staff passwords, Let's Encrypt e-mail). Each environment has its own; Production's is also kept in the owner's password manager, because a restore cannot start without it.
- The three compose files each deploy copies in: `docker-compose.yaml` (generated by Aspire), `docker-compose.vm.yaml` (nginx proxy with Let's Encrypt certificates, closed ports) and `docker-compose.images.yaml` (the GHCR image of each service).
- `/home/peakpower/peakpower-backups`: the database and `.env` backup taken before every deploy (14 kept), plus on Production a nightly dump copied off the machine.

The stack is the same on both: `postgres` (PostgreSQL 17.12), `migrator` (runs once and exits 0), `customer-api` (serves the customer portal), `employee-api` (serves the back office), `worker`, `proxy` (nginx), `compose-dashboard` (telemetry, loopback only).

### 11.3 How a release reaches each server — [DEC-235]

1. A push to `main` of `peakpower-platform` or `peakpower-web` runs the full test suite on the self-hosted runners.
2. The deploy workflow builds the five images (migrator, customer-api, employee-api, worker, proxy) from both repositories and pushes them to GHCR (GitHub Container Registry) as `ghcr.io/peakpower-nl/peakpower-<service>:<platform commit, 12 characters>-<web commit, 12 characters>`. A tag is never rebuilt or moved.
3. Staging is deployed with that tag over SSH: `deploy/vm-deploy.sh` takes a lock, pulls, backs up, starts and checks `/health` through the proxy for both host names.
4. After the owner checks Staging, he runs *Deploy image* in `peakpower-platform` with environment `production` and the same tag; GitHub asks for his approval; the same script runs on Production. A rollback is the same workflow with an older tag (each backup's `manifest.txt` names the tag that ran before).

GitHub secrets: neither server's SSH login is a repository secret (PX-171, 2026-12-17). The GitHub Environment `staging`, in both repositories (branch `main` only, no reviewer, so a merge still deploys by itself), holds `STAGING_DEPLOY_HOST`, `STAGING_DEPLOY_USER`, `STAGING_DEPLOY_SSH_KEY`, read by the automatic deploy, the *Deploy image* staging choice and *Seed demo data* (which therefore can only reach Staging). The one repository secret is `CROSS_REPO_READ_TOKEN` (read-only, to check out the other repository), because CI on every pull request needs it and runs in no environment. The Environment `production` holds `PRODUCTION_DEPLOY_HOST`, `PRODUCTION_DEPLOY_USER`, `PRODUCTION_DEPLOY_SSH_KEY`, named differently on purpose so a missing one stops the run instead of reaching Staging. Each GHCR package grants both repositories Write once, by hand, when it is first created.

### 11.4 Integrations that differ per environment

- **PVNed meter data (Pub/Sub push, [DEC-230]).** Kikker's topic `hourly_tariff_gvb_topic_prod` has one push subscription per PeakPower environment, both in Kikker's Terraform (repository `googlecloud-ke-terraform-prod`, module `gvb`), never created with `gcloud`: `SubscriptionPvnedPeakPowerSyncUsage_PROD` pushes to `https://app.peakpower.nl/webhooks/brp/PVNED/pubsub` (Production, created 2026-12-10 for the VM that is now Staging) and `SubscriptionPvnedPeakPowerStagingSyncUsage_PROD` pushes to `https://app.staging.peakpower.nl/webhooks/brp/PVNED/pubsub` (Staging, PX-165). Both are signed by the same Google service account; each environment's `BRP_PUBSUB_AUDIENCE` is its own URL. Undelivered pushes are retried for 7 days.
- **EDSN supplier switch and move-out ([DEC-213], [DEC-220]).** On Staging they use Kikker's supplier EAN (8719328011804, Kikker's identity as energy supplier) and PVNed as balance responsible party. On Production they stay switched off until Production's EDSN endpoint and its supplier EAN are chosen, because there they move a real customer's supply.
- **EEX forward prices (PX-168, the Jira ticket for this).** Only Production calls EEX (the European Energy Exchange market-data API), with the one API token; both servers polling with it made EEX answer HTTP 429 (too many requests). Staging runs `FORWARD_PRICES_PROVIDER=Relay`: its Worker copies Production's stored quotes, daily closes and settlements from three read-only routes on Production's employee API (`/api/v1/relay/forward-prices`, `/forward-daily-closes`, `/forward-settlements`) every poll, keeping their original observed times, so both servers show the same prices. The routes are protected by the shared secret `FORWARD_PRICES_RELAY_TOKEN` (set on both servers; no token = the routes answer 404), and Staging points at `FORWARD_PRICES_RELAY_BASE_URL=https://admin.peakpower.nl`. If Production cannot be reached, Staging's Data & feeds shows a provider failure and keeps the last copied prices. Live 2026-12-16.
- **Deposit bank account (PX-169).** The IBAN and holder that customers transfer deposits to come from `DEPOSIT_ACCOUNT_IBAN` and `DEPOSIT_ACCOUNT_HOLDER` (customer API; the IBAN's check digits are validated). Production has PeakPower's real account; Staging sets the example account `NL91ABNA0417164300` (a textbook IBAN that belongs to no one) on purpose. With neither set, starting a deposit answers 503 `DEPOSIT_ACCOUNT_NOT_CONFIGURED` and customers see "Deposits by bank transfer are not available yet", never a made-up account. The wallet no longer says "test money", and neither portal says "Demo only" (PX-167). Live 2026-12-16.
- **Seed data.** `SEED_DEMO_COMPANIES` is never set on Production (its logins share a password that is in the source); staff accounts there have their own passwords.

## 10. Open questions

| Ref | Question |
| --- | --- |
| [OQ-50] | Is Azure confirmed? **Sharper under [DEC-56]**: with nothing to align with, the cost of choosing Azure is now the cost of building a landing zone, which is also the cost of not choosing it later. **[DEC-66]** tilts it without settling it — subscriptions under the corporate Entra tenant make managed identity and RBAC nearly free (§1.1.5); a non-Azure target keeps Entra as the identity provider **[DEC-20]** and gives up that convenience, nothing more |
| [OQ-62] | Is single-region with zone redundancy acceptable, or is a warm secondary region required? |
| [OQ-63] | Who operates the platform after go-live, and what is the support rota? |
| ~~[OQ-64]~~ | ~~Is there an existing Azure tenancy, landing zone or naming standard to align with?~~ **Closed by [DEC-56]** — none of the three exists. ⚠ **Read narrowly, per [DEC-66]**: no Azure **subscription, landing zone or naming standard** — *not* no Entra directory. The conventions are set in §1.1 and should land before the first `deploy/infra` commit |
| ~~*(from **[DEC-56]** × **[DEC-20]**)*~~ | ~~Does a Microsoft 365 / **Entra tenant** already exist that the new Azure subscriptions should sit under?~~ **Closed by [DEC-66]** — **yes, the corporate one**, and the subscriptions sit under it. No second Entra tenant is created. §1.1.5. ⚠ **Its residue is not a question and is not listed here**: *access* to that tenant is a Phase 0 dependency with a named owner and a date ([Roadmap §2.1](../70-delivery/01-roadmap-and-phasing.md)) |
| *(new, from **[DEC-55]**)* | Which private package feed hosts the generated API clients, and who administers it — §4.3 |
| *(new, from **[DEC-48]**)* | Who owns DNS for the sending domain, and what is the lead time on an SPF/DKIM/DMARC change — §5.1 |
