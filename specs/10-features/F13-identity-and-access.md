# F13 — Identity & Access

**Portal:** both · **Priority:** Must · **Phase:** 1 · **Size:** M

> **As built 2026-10-01 by [DEC-169] (9) — the customer auth pages are trimmed.** The customer **sign-in, forgot-password and reset-password** pages drop the portal label (*Customer portal*), the rail's bullet points, its status and support lines and the shell's demo note (*Demo environment — every figure, company and reference in this portal is synthetic*), the *PeakPower Trading* eyebrow, the KvK sentence, the session note and the form's demo note (*Demo — any password of six characters or more signs in…*). The rail keeps its headline and paragraph, and each page keeps *New to PeakPower? Request access →*. The forgot-password page says the reset link is **valid for one hour** — the platform's lifetime — and its *Link valid for 30 minutes* hint is gone. The shared auth shell makes its portal label, status line and support line optional (an empty one renders nothing, and the rail footer renders only when it has content); ~~the employee portal still passes its own and is unchanged~~ ⚠ **amended by [DEC-170] (11)**.
>
> **As built 2026-10-01 by [DEC-170] (1), (11) — the back-office auth pages take the customer format, and the rail is centred.** The back-office **sign-in, forgot-password and reset-password** pages drop the portal label (*Back office*), the rail points, the status and support lines, the shell's demo note, the *PeakPower Trading · internal* eyebrow, the *Internal access only* banner and the under-card sub-lines, session note and form demo note. The rail keeps *Sign in to the trade desk* and its body, centred vertically on the form's axis; one line stays under the card (*Operator accounts are provisioned by PeakPower.*, or the equivalent), and the forgot-password page keeps its *Link and code valid for one hour* hint. This replaces the *employee portal is unchanged* sentence above.

---

## 1. Summary

Two separate identity populations — **customer accounts** and PeakPower **employees** — with separate
portals, separate APIs and separate trust levels. In production both authenticate through an OpenID
Connect provider; the proof of concept authenticates neither **[DEC-20]** — see below, because that
sentence is easy to misread as licence to skip tenancy too.

A customer account is one person's login at one customer company. Every account of a company holds
the same single role, `customer.user`, and therefore the same rights **[DEC-16]**. What the identity
layer must get right is not *authorisation inside a company* — there is none to model — but two other
things: **scoping** every request to exactly one company, and **identifying** exactly which person
acted, so [F05](F05-energy-block-trading.md) and [F15](F15-audit-and-observability.md) can attribute
it **[DEC-17]**. ⚠ **Amended 2026-08-19 by [DEC-71]** — the two clauses about a *single* role and
about there being *nothing* to authorise inside a company are no longer literally true. Exactly one
intra-company distinction now exists, it is one bit wide, and it exists ~~only so four-eyes can name an
approver~~ *(⚠ four-eyes removed 2026-10-12, [DEC-179]; the distinction is the `admin` membership role)*. The scoping and attribution jobs above are unchanged and remain the larger part of the work.

The provider is decided: **Microsoft Entra ID** in production **[DEC-20]**, closing [OQ-03] and
effectively answering [OQ-73] — Entra only makes sense against an existing Microsoft tenancy, and
**[DEC-66]** confirms that PeakPower's **corporate** one is it. The evaluation that led there is in
[Identity provider](../30-integrations/05-identity-provider.md). The choice still must not leak into
the application: everything below is written against standard OIDC, so switching providers stays a
configuration change plus a migration, not a rewrite.

> **Two levels and not one more — [DEC-71], qualifying [DEC-16] and closing [OQ-85].** A customer
> account carries an **admin** flag **[F13-R41]**; ~~a customer company carries a **four-eyes enabled**
> flag **[F13-R42]**~~ *(removed 2026-10-12, [DEC-179])*. That is the entire role model. ⚠ **[DEC-33]**'s value threshold is **replaced,
> not configured to zero** — there is no amount to resolve and the threshold reference table
> **[F05-R50]** is not built.
>
> **What survives [DEC-16] unchanged, and it is most of it.** PeakPower employees still create and
> deactivate every customer account **[F13-R21]**, **[F13-R24]**; customers do not manage their own
> users. A **non-admin account keeps every ordinary privilege** — requesting a price, seeing the
> wallet, and **accepting an offer [DEC-18]**. The admin flag adds no screen, no report, no limit and
> no extra read. ~~It makes an account *eligible to approve or refuse*, and nothing else.~~ *(⚠ nothing is approved since 2026-10-12, [DEC-179].)*
>
> **Why a bigger model was not adopted.** A viewer / trader / approver hierarchy was rejected under
> **[DEC-16]** for a reason that has not changed: it means maintaining the customer's own org chart
> inside our platform, and every level is a level to provision, migrate, test, support and get wrong.
> ~~Four-eyes needs exactly one distinction — *may this person approve?* — so exactly one bit is
> modelled. The cost is small but not nil: a flag on the account, a flag on the company, one extra
> claim entry, one extra validation on every token **[F13-R43]**, and the structural obligation that a
> four-eyes company hold at least two admin accounts (§6).~~ ⚠ **Struck 2026-10-12 by [DEC-179]:** no four-eyes, no company flag and no two-admin obligation; the floor is one.
>
> ⚠ **One tension recorded rather than resolved.** [DEC-71]'s action list includes **add a user**,
> while [DEC-16] — unchanged on this point — keeps account creation and deactivation with PeakPower
> employees. Nothing in this file grants customers user management; if the action list intends to, it
> reopens [DEC-16] and needs saying explicitly. The action inventory itself lives in
> [F05](F05-energy-block-trading.md), not here — this feature supplies the flags and the
> different-admin check **[F13-R44]**.
>
> ⚠ **Resolved 2026-09-10 by [DEC-152], and resolved in the direction this note said would need
> saying explicitly.** The action list did intend to grant customers user management, and **[DEC-16]**
> is reopened and reversed on that clause: a customer **admin** invites, re-roles and removes members
> of their own business. The four-eyes half of the tension is ~~settled the other way — *add a user*
> **leaves** the action list altogether **[DEC-71]**, so membership changes are not gated by a second
> pair of eyes at all~~ moot: there is no four-eyes *(⚠ 2026-10-12, [DEC-179])*. The cost of that half was priced and re-confirmed; it is recorded on the
> **[DEC-152]** row rather than here.

> **The tenancy — [DEC-66], closing [OQ-88].** Entra ID runs on PeakPower's **existing corporate
> Microsoft tenancy**. It is not created for this project. **[DEC-56]** — "no existing Azure tenancy"
> — is **clarified, not reversed**: it means no Azure **subscription, landing zone or naming
> standard**, and Azure subscriptions are created **under** this same Entra tenant. Employee identity
> therefore stays **single**, which is exactly what **[DEC-51]** and **[DEC-53]** assume without
> saying. [OQ-88] is closed.
>
> ⚠ **What is outstanding is *access*, and it is a dependency rather than a question.** Access is
> administered outside the delivery team, so it lives on the Phase 0 dependency list with a named
> owner and a date ([Roadmap §2.1](../70-delivery/01-roadmap-and-phasing.md)) — not in
> [80-open-questions.md](../80-open-questions.md). Under **[DEC-67]** the `customer_id` claim-mapping
> spike **[F13-R32]** runs against that tenancy and therefore **inherits** the dependency. Nothing
> here is blocked *today*, because the PoC ships unauthenticated **[DEC-20]** — which is precisely
> what makes it easy to forget. See **[R-24]**.

> **Break-glass — [DEC-53] amends [DEC-29].** The platform now **hashes and stores passwords for a
> small set of named employee accounts**, used only when the identity provider is unavailable. This
> closes [OQ-44]. **It is a bounded exception, not a reversal**: customers remain **fully
> provider-authenticated** and no customer credential is ever stored **[F13-R02]**. The
> non-negotiable constraints — named accounts only, disabled by default, a second factor that does
> **not** depend on the identity provider, every use alerted and audited, and rehearsed — are
> requirements **[F13-R33..R40]**, not advice.
>
> ⚠ **It partially reopens what Phase 1 builds.** "No credential storage, no reset flow, no lockout
> policy" was true of the whole platform under **[DEC-29]**; it is now true only of the **customer**
> population. Credential storage, hashing, rotation, lockout and breach handling come back in a narrow
> employee scope, and they come back with the operational obligations — the alerting and the rehearsal
> — that make them worth having. An unrehearsed break-glass path is not a break-glass path.

> **Customer MFA — [DEC-51].** MFA for customer users is governed by **Entra tenant policy, not by the
> platform**. The platform neither enforces nor exempts it; it **reads `amr` as evidence** and records
> it **[F13-R06]**. Employee MFA stays mandatory **[F13-R05]**, **[NFR-33]**. Closes [OQ-43], and moves
> a security control off the platform's control surface — worth recording explicitly, because a
> control nobody in this repository owns is a control that can silently change.
>
> ⚠ **Amended 2026-08-19 by [DEC-92].** The paragraph above stays readable because half of it still
> governs; the half that does not is the word *optional*.
>
> | | Before **[DEC-51]** | After **[DEC-92]** |
> | --- | --- | --- |
> | Is MFA required for customer users | Whatever the tenant policy says | **Mandatory** |
> | Who enforces it | Conditional Access in the corporate tenancy **[DEC-66]** | Unchanged — Conditional Access in the corporate tenancy **[DEC-66]** |
> | Does the platform implement MFA | No — no setting, no enrolment, no step-up | Unchanged — no |
> | What the platform does with `amr` | Records it as evidence **[F13-R06]** | Records **and verifies** it; a token with no second-factor method is rejected **[F13-R45]**. ⚠ **Neither column is what was built** — see **[DEC-119]**: the platform issues `amr: ["pwd"]` and reads it nowhere at all |
>
> So the platform stops trusting the tenant silently. It still cannot *cause* MFA to happen, but it can
> refuse a session that does not evidence it, which is the only lever a relying party has.
> **Onboarding friction is accepted [DEC-92]**: every customer user enrols a second factor before they
> can use the portal, and an unenrolled user is a support call rather than a degraded login.
> [OQ-43] closes on these stronger terms.
>
> ⚠ **Cost, recorded.** The platform is now coupled to a claim the tenant must actually emit. If
> Conditional Access is loosened or the `amr` values change, the platform fails closed and customers
> cannot sign in. That is the right failure, but it arrives without warning from outside this
> repository, which is why the accepted method set is configuration rather than a constant
> **[F13-R45]**.

> **No external penetration test before go-live — [DEC-102], closing [OQ-60].** ⚠ **[NFR-36]** —
> *"penetration test completed before go-live, findings closed or risk-accepted in writing"* — is
> **amended 2026-08-19**: none is budgeted, so the requirement cannot be met as written and the second
> half of it (risk-accepted in writing) is what remains. This is recorded here rather than dropped
> quietly, because this feature owns most of the surface such a test would have covered:
>
> | Surface | Why it was the test's target |
> | --- | --- |
> | Tenancy isolation **[F13-R17]**, **[F13-R19]**, **[F13-R30]** | Built and exercised before any authentication existed **[DEC-20]** — correct, and exactly the shape of thing an outsider probes differently than its author |
> | The Entra claim mapping **[F13-R32]** | A `customer_id` that resolves to the wrong company is one customer reading another's positions |
> | The break-glass credential store **[F13-R33..R40]** | A platform-held password hash that did not exist when [NFR-36] was written **[DEC-53]** |
> | The customer usage API **[F13-R46]**, **[F13-R47]** | A second, unattended authorisation surface **[DEC-97]** |
>
> What is left instead: internal review, the deny-by-default rules of §3, automated dependency
> scanning and the threat-model entry **[F13-R40]**. All of those test what we thought of. A
> penetration test is the only item that tests what we did not. Accepting **[DEC-102]** means accepting
> that the first external party to probe the tenancy boundary may be an attacker rather than a
> contractor.

> **Nothing to migrate — [DEC-110], closing [OQ-74].** There is no existing customer-facing identity
> solution. Every customer account is created here, in the customer tenant **[F13-R03]**, through the
> invitation flow **[F13-R21..R22]**. This is consistent with **[DEC-56]** and sits beside
> **[DEC-66]**: the tenancy that already exists holds **employees**; the customer population is
> greenfield. No user import, no password migration (there could not be one — **[DEC-29]**), no legacy
> username collision rule, no dual-run period and no cutover. It removes a work package rather than
> adding one, which is why it is worth writing down: the M size tag assumes this answer.

> **The usage API is a second authorisation surface — [DEC-97].** A customer-facing **usage API** is in
> scope: interval and aggregated net usage per metering point, scoped to the calling company. It is not
> simply another endpoint on a portal session — it is a second population of callers, unattended, with
> its own credential, reaching the same data through the same `customer_id` scope and the same global
> query filter **[F13-R17]**, **[F13-R46]**.
>
> **It carries usage and nothing priced.** No forward price, no price indication, no export of either
> **[DEC-81]**, **[DEC-27]**, **[F13-R47]**. That is a licence restriction rather than a product
> choice, so it is enforced by the surface not having those endpoints at all.
>
> ⚠ **Blocked on transport, not on scope.** [DEC-97]'s source names an API *or* file/FTP delivery
> without choosing; that is **[OQ-95]**. The credential shape follows from the answer — a client
> registration issuing tokens and an FTP account are not the same control, and only one of them can
> reuse anything in this file. The *scope* rule holds either way, which is why the two requirements
> below are written now and the credential is not. §7's "API keys for machine-to-machine customer
> access" bullet is amended accordingly rather than deleted.

### The proof of concept has no authentication — and full tenancy anyway

**[DEC-20]** runs the PoC with **no authentication at all**. That is a decision about *logging in*,
not about *scoping*.

> ⚠ **Skipping authentication is not skipping tenancy.** The `customer_id` / `account_id` context
> pipeline is built **now**, fed by a **development context provider** instead of a token, so that
> the EF Core global query filter, row-level security and the `404`-not-`403` behaviour are exercised
> **from the first commit**. Retrofitting tenancy isolation into a system that never had it is how
> [R-06](../70-delivery/02-risks.md) happens.

| | Proof of concept | Production |
| --- | --- | --- |
| Who authenticates | Nobody — no sign-in **[DEC-20]** | Microsoft Entra ID, OIDC + PKCE **[F13-R01]** |
| Where the context comes from | Development context provider **[F13-R30]** | Validated token claims **[F13-R14, R15]** |
| Query scoping, RLS, `404`-not-`403` | **Built and tested** | Identical code path |
| Credential storage | None — the platform never stores a password **[DEC-29]** | **None for customers [DEC-29]**; password hashes for a small set of **named employee break-glass accounts** **[DEC-53]**, **[F13-R33..R40]** |
| Customer MFA | Not exercised — no sign-in | ⚠ **Amended 2026-08-19 by [DEC-92]**: **mandatory**, still enforced by Conditional Access on the corporate tenancy **[DEC-66]**, and the `amr` claim is now **verified** rather than only recorded **[F13-R45]**. Was: *"Entra tenant policy, not the platform. `amr` read as evidence [DEC-51], [F13-R06]"* |
| Role model | Two levels, fed by the development context provider — an **admin** flag on the account ~~, **four-eyes enabled** on the company~~ **[DEC-71]**, **[F13-R41]** | The same two levels, carried in the token and re-validated against the platform record **[F13-R43]** |
| Customer usage API | Not built | Company-scoped, usage only, never priced **[DEC-97]**, **[F13-R46]**, **[F13-R47]**; transport is **[OQ-95]** |

The fiddliest part of the production provider is mapping Entra's claims onto `customer_id` — spike it
before Phase 1 ends **[F13-R32]**, against the **corporate tenancy [DEC-67]**. ⚠ That makes the spike
dependent on tenant access being granted first ([Roadmap §2.1](../70-delivery/01-roadmap-and-phasing.md)),
with no substitute: a local Keycloak or Authentik container proves discovery, PKCE, token validation
and the claim **contract**, but it cannot prove Entra's claim **mapping**.

Phase 1 scope **shifts rather than shrinks**: no sign-in, no customer credential handling and no reset
flows to build **[DEC-29]**, but a context pipeline, a development provider and an Entra claim-mapping
spike to build instead. ⚠ **[DEC-53] adds back a small, non-optional piece** — the break-glass
credential store, its second factor, its alerting and its rehearsal **[F13-R33..R40]** — which is not
free and is easy to under-scope because it looks like "one login screen". The **M** size tag holds only
if break-glass is planned as its own slice rather than as a corner of the auth work.

⚠ **The 2026-08-19 round moves the size again, in both directions.** Recorded so the **M** is not
carried forward by habit:

| Change | Effect on this feature |
| --- | --- |
| **[DEC-71]** two-level role model | Small but real: two flags, a claim entry, a re-validation **[F13-R43]**, a different-admin predicate **[F13-R44]** and the provisioning screens that set them |
| **[DEC-92]** mandatory MFA | Small in code — one claim check **[F13-R45]** — and non-trivial in support: every customer user must enrol before first sign-in, and a tenant-side change fails closed |
| **[DEC-97]** customer usage API | The only genuinely new *surface* here, and it is not sized until **[OQ-95]** picks a transport **[F13-R46]**, **[F13-R47]** |
| **[DEC-110]** nothing to migrate | Removes a work package: no import, no dual run |
| **[DEC-102]** no penetration test | Removes a go-live gate and adds residual risk instead of work |

### The account record

| Field | Owned by | Notes |
| --- | --- | --- |
| **Username** | Platform + provider | Login identifier. Unique platform-wide, immutable after creation |
| **Password** | **Provider only** | Never set, stored, transmitted through or visible to the platform **[DEC-29]**. ⚠ **One exception, and it is not a customer one:** named **employee** break-glass accounts hold a platform-stored password hash **[DEC-53]**, **[F13-R33]**. No customer account has a platform-held credential of any kind |
| First name, last name | Platform | Shown in the audit trail, notifications and to the trade desk |
| **Role in the company** | Platform | Job title. Descriptive; grants nothing |
| Contact phone | Platform | |
| Contact email | Platform | Notification destination; may differ from the username |
| ~~Company~~ **Businesses** | Platform | ⚠ **Reversed 2026-09-10 by [DEC-152].** An account is not *in* a company — it **has memberships**, one row per business in `customer.customer_membership`, each carrying a `membershipRole`. The token still names exactly one business, the **active** one, and it is still never client-supplied in the sense that matters: a claimed business with no active membership row is refused **before** `app.customer_id` is honoured, so naming a business is not the same as reaching it. `customer_account.customer_id` **no longer exists**; `last_active_business_id` records where sign-in should land and is a **preference, never a tenancy key** — which is why it is not named `last_customer_id`, a spelling the row-level-security coverage guards would have mistaken for one. Original text: *"The `customer_id` claim; set at provisioning, never client-supplied."* |
| ~~**Admin**~~ **Membership role** | Platform | ⚠ **Reversed 2026-09-10 by [DEC-152].** `customer_account.is_admin` is **dropped** (migration 15) and the `is_admin` **claim leaves the token**: the role is a property of the *membership*, not of the account, so one person is an `admin` in one business and a `viewer` in another. It is read from the database on **every** request, which is what makes a demotion take effect on the next call rather than at token expiry. A **customer admin** sets it for their own business; a PeakPower employee can still do so through the F12 surface. It **does** grant extra write — invitations, role change, removal, entitlements **[DEC-150]** — and still grants **no extra read** **[F01-R14]**. Original text: *"Boolean, new with **[DEC-71]**, **[F13-R41]**. Set and cleared by a PeakPower employee **[DEC-16]**, never by the customer and never from a request. Grants no extra read or write: its only effect is eligibility to approve or refuse a four-eyes action **[F13-R44]**."* ⚠ **Amended 2026-10-12 by [DEC-179]:** there is no four-eyes action to approve or refuse; the role gates the administrative writes. |
| Status | Platform | `INVITED` · `ACTIVE` · `DEACTIVATED` |

~~**Four-eyes enabled is not a field on the account — it is a field on the *company* [DEC-71],
[F13-R42].** The two flags do different jobs and belong at different levels: the company flag decides
*whether* a second pair of eyes is required at all, the account flag decides *whose* eyes qualify.~~ ⚠ **Struck 2026-10-12 by [DEC-179]:** there is no company flag.
~~Keeping the mode on the company also means switching it on or off is one change for the whole
customer, not a sweep across every account.~~ The role is not derived from anything: there is no
threshold, no value, no first-account-is-admin rule and no default that quietly makes everyone an
admin — an unset role means non-admin. ~~A company with the mode on but fewer than two admins is
the edge case in §6.~~ ⚠ **Struck 2026-10-12 by [DEC-179]:** there is no mode and no such edge case.

**[DEC-29] closes [OQ-78] and confirms this split.** The stakeholder described an account as
"username, password, …", which reads naturally as the platform owning both. It does not: the identity
provider owns the credential and **the platform never stores a customer password**. That removes
credential storage, password reset, lockout, breach exposure and MFA from PeakPower's responsibility
for the customer population, and it is consistent with **[DEC-20]** — Entra owns the credential, the
platform owns the `customer_id` ↔ `account_id` mapping and validates the claim pair on every request.

So Phase 1 builds no credential storage, no reset flow and no lockout policy **for customers** — none
of it is the platform's to own. **[DEC-53]** carves out the one exception, for named employee
break-glass accounts, and bounds it in §2.

## 2. Functional requirements

### Authentication

**Not built in the PoC [DEC-20].** These are production requirements against Microsoft Entra ID. They
keep their MoSCoW tags because nothing here is dropped — only sequenced behind the PoC. The
*Authorisation* requirements below are built from the first commit regardless.

| ID | Requirement | MoSCoW |
| --- | --- | :--: |
| F13-R01 | Both portals authenticate via OIDC authorisation code flow with PKCE, against **Microsoft Entra ID [DEC-20]**. | Must |
| F13-R02 | ⚠ **Reversed for customers 2026-09-03 by [DEC-113], and for staff 2026-09-08 by [DEC-146].** There is no provider left to own a credential **[DEC-119]**, so the platform holds an **Argon2id** hash in **both** realms — on `customer.customer_account` **[DEC-113]** and on `employee.employee` **[DEC-137]**, **[DEC-142]** — and **owns the reset path on both sides**: `customer.password_reset_token` **[DEC-113]** and `employee.password_reset_token` **[DEC-146]**, single-use, one-hour, stored only as a hash. The requirement is kept rather than deleted because it is what has to be reinstated the day a provider exists, and because its **containment** is what survives and still binds: a hash is never logged and never returned by any endpoint, and every control the **[DEC-53]** exception demanded — hashing, rotation, revocation — now applies to both realms. ⚠ **What no longer follows from it:** the break-glass accounts of **[DEC-53]**, **[F13-R33..R40]**, are no longer the *only* platform-held credentials, and have not been since **[DEC-137]** gave the back office ordinary platform-held sign-in. Those requirements are unchanged and still unbuilt — a break-glass account is disabled by default, second-factored off-provider, alerted and rehearsed, none of which describes an everyday staff login. Original text: *"The platform never receives or stores a **customer** password. The identity provider owns the credential **[DEC-29]** — no credential storage, reset flow or lockout policy is built for customers. The **only** platform-held credentials anywhere in the system are the named employee break-glass accounts of **[DEC-53]**, **[F13-R33..R40]**."* | Must |
| F13-R03 | Customer and employee identities live in separate realms/tenants, with separate client registrations and separate token audiences. Under Entra that is **PeakPower's existing corporate tenant** for employees **[DEC-66]** and an External ID tenant for customers **[DEC-20]**. Two tenants, one **employee** directory — a third Entra tenant holding a second set of employee accounts is what **[DEC-66]** rules out, because **[DEC-51]** and **[DEC-53]** are both written against *the* tenant. | Must |
| F13-R04 | A customer signs in with a **username**, not necessarily an email address. The two may differ, and the email is used for notifications rather than for login. | Must |
| F13-R05 | Employee accounts require MFA **[NFR-33]**. Unchanged by **[DEC-51]**, which is about customers only. | Must |
| F13-R06 | ⚠ **Amended 2026-08-19 by [DEC-92]** — the evidence obligation below is unchanged and still required; what is withdrawn is its last clause, that evidence is *the only thing the platform can offer*. The platform now also gates on it **[F13-R45]**. Original text: *"**Customer MFA is governed by Entra tenant policy, not by the platform** **[DEC-51]**. The platform **neither enforces nor exempts** it: there is no MFA setting on a customer account and no endpoint that requires a step-up. It **reads the `amr` claim as evidence**, records it on the session and in the audit trail **[F15](F15-audit-and-observability.md)**, and exposes it to employees answering "was that sign-in second-factored?". ⚠ Because the control lives in the tenant, a change there is invisible to this repository — so the evidence is the only thing the platform can offer, and it must actually be captured rather than assumed."* The recording is what makes an after-the-fact question answerable; **[F13-R45]** is what makes a missing factor stop a session. Both are built. | Must |
| F13-R07 | Sessions use short-lived access tokens (≤ 15 min) with refresh tokens; refresh tokens rotate on use. | Must |
| F13-R08 | Idle timeout of 30 minutes and absolute session limit of 12 hours, both configurable. | Must |
| F13-R09 | Sign-out invalidates the local session and initiates provider sign-out. | Must |
| F13-R10 | ⚠ **Reversed for customers 2026-09-03 by [DEC-113], and for staff 2026-09-08 by [DEC-146].** There is no provider to hand any of it to **[DEC-119]**. **Password reset is the platform's, in both realms**, by an emailed single-use token; failed sign-ins carry a **progressive delay** rather than a hard lockout, because a hard lockout on a username is a denial-of-service primitive aimed at a named account **[DEC-113]**. ⚠ **The last clause is the half that survives, and it is now an obligation on this platform rather than on a provider**: nothing may leak whether an account exists. The reset request answers `202` for a known and an unknown address alike; the known-address branch **swallows and logs its own database and mail failures**, so a `500` cannot mark a real address; the send is **enqueued, never awaited**, so a stopwatch cannot either **[DEC-133]**, **[DEC-146]**; the throttle counts every request, not only the ones that find somebody; and unknown, spent and expired codes are refused identically. Original text: *"Failed logins, lockouts and password resets are handled by the provider; the platform surfaces provider errors without leaking whether an account exists **[DEC-29]**."* | Must |
| F13-R11 | Employees can sign in with the organisation's existing corporate identity if the chosen provider supports federation. Entra makes this the default path for employees **[DEC-20]**. | Should |
| F13-R45 | ⚠ **NOT BUILT — suspended 2026-09-03 by [DEC-119].** There is no identity provider, so there is no second factor to verify and no `amr` value the platform did not mint itself: the token carries `amr: ["pwd"]` and **nothing anywhere rejects on it**. The requirement below stands and is what must be reinstated when a provider exists; it is recorded as unbuilt rather than deleted, because a security requirement quietly removed is one nobody reinstates. Original text: **MFA is mandatory for customer users [DEC-92]**, and the platform **verifies the authentication-method claim** on every customer access token: a token whose `amr` carries no second-factor method is rejected and no session is established. Enforcement stays in Conditional Access on the corporate tenancy **[DEC-66]** — the platform still implements no MFA, no enrolment and no step-up **[F13-R06]** — but it no longer trusts the tenant silently. The accepted method set is **configuration, not a constant**, because Entra's `amr` values change over time; an empty, absent or unrecognised value **fails closed**. Every rejection is logged with the reason **[F15](F15-audit-and-observability.md)**, so "the tenant policy changed under us" is diagnosable in minutes rather than by inference from a support queue. | Must |

### Authorisation

**Built in the PoC [DEC-20].** Every requirement in this section is exercised from the first commit,
fed by the development context provider in **F13-R30** rather than by a token. None of it waits for
authentication. That includes the two-level role model **[F13-R41..R44]**, which the development
context provider therefore has to supply — the two exceptions are **[F13-R46]** and **[F13-R47]**,
which describe a surface **[DEC-97]** that does not exist in the PoC and whose transport is
**[OQ-95]**.

| ID | Requirement | MoSCoW |
| --- | --- | :--: |
| F13-R12 | Roles come from the token: `customer.user`, `employee.viewer`, `employee.trader`, `employee.finance`, `employee.admin` **[Actors & roles](../00-overview/03-actors-and-roles.md)**. ⚠ **Name collision resolved 2026-09-10 by [DEC-152], not reversed.** This vocabulary is the **employee** one and keeps every one of its names. A customer's membership role is a **separate** vocabulary — `admin`, `trader`, `viewer` on `customer.customer_membership` — which collides on `trader` and `viewer` and on nothing else. The collision is accepted rather than renamed away, because both spellings are the words the two populations actually use; the resolution is that **any code or document naming more than one spells all of them**: `employeeRole` for this row, **`membershipRole`** for the customer's, and `role`/job title for the descriptive field on the account record **[F01-R13]**. ⚠ **Also corrected 2026-09-03 by [DEC-119]**: the customer API carries no `roles` claim and no `customer.*` vocabulary at all **[F13-R43]** — and after **[DEC-152]** it carries no role claim of any kind, because the database is the sole authority on a membership role. ⚠ **Amended 2026-09-18 by [DEC-155]** — the **employee** realm now has a *built* role member, `is_admin` on `employee.employee`, and it too is **proven per request from the database, not carried in the token**: `EmployeeSessionMiddleware` records it and the `BackOfficeAdmin` policy reads that, so a demotion bites on the next request. The four `employee.*` names above stay the aspirational provider-era vocabulary; the built distinction is `is_admin` — **admin or ordinary**, not viewer/trader/finance/admin. | Must |
| F13-R13 | ⚠ **Reversed 2026-09-10 by [DEC-152].** There **is** a per-account permission field now, and there **is** something a customer can grant themselves — or rather grant each other: an `admin` of a business sets any member's `membershipRole`, including promoting another member to `admin`. The field does not live on the account; it lives on the **membership**, which is why one person can be `admin` in one business and `viewer` in another, and why the account record still carries no role column of its own. ⚠ **Also corrected by [DEC-152]:** the token carries **no role claim at all** — not `roles`, not `customer.*`, and no longer `is_admin` — so *"roles come from the token"* **[F13-R12]** is now true of the employee realm only. ⚠ **Amended 2026-08-19 by [DEC-71]** (superseded above). Original text: *"**Every** customer account holds exactly `customer.user`. There is no second customer role and no per-account permission field **[DEC-16]**."* …*"Still true: every customer account holds `customer.user`, and that is the role every ordinary endpoint is written against. No longer true: an account may **additionally** carry the admin flag **[F13-R41]**, projected into the token as a second entry **[F13-R43]**. There is still no third level, still no per-account permission field, and still nothing a customer can grant themselves."* | Must |
| F13-R14 | Every customer-portal token carries a `customer_id` claim identifying the **company**, established at provisioning and never derived from a request parameter. | Must |
| F13-R15 | Every customer-portal token also carries an `account_id` claim identifying the **person**. `customer_id` scopes what may be read and written; `account_id` records who did it **[DEC-17]**. | Must |
| F13-R16 | On every request the platform validates that `account_id` belongs to `customer_id` in its own records, and rejects the token if not. | Must |
| F13-R17 | Customer data access is scoped by `customer_id` at the data-access layer — a global query filter — not only in controllers **[Security](../20-architecture/07-security.md)**. | Must |
| F13-R18 | Every endpoint declares its required role explicitly; the default for an undeclared endpoint is deny. | Must |
| F13-R19 | Attempting to access another customer's object returns `404`, not `403`, so the API does not confirm the object exists. | Must |
| F13-R20 | Employees have no implicit write access to customer-owned actions (a trader cannot accept an offer on a customer's behalf). | Must |
| F13-R41 | ⚠ **Reversed 2026-09-10 by [DEC-152] — both halves, and this is the requirement the design named as the F13 side of the reversal.** The flag itself is gone: `customer_account.is_admin` is **dropped** in migration 15 and the `is_admin` **claim leaves the token**, because the database is the sole authority on role. What replaces it is a **`membershipRole`** per business, so the same person can be `admin` in one and `viewer` in another. **First half reversed:** it is no longer *"set and cleared by a PeakPower employee, never by the customer"* — a customer admin sets the role of their own colleagues, which is the self-service **[DEC-16]** refused. **Second half reversed:** it no longer *"grants no additional read or write"* — `admin` gates invitations, role change, removal and entitlements **[DEC-150]**, so the rule that any endpoint gating an ordinary write on it is a defect is withdrawn with it. ⚠ **What survives, and is still binding:** the role is **never derived from a request parameter**, and it is **never defaulted on** — there is still no *"first account of a company is admin"* rule. That clause is why migration 15's first-admin repair **writes an `audit.audit_record` naming a migration actor for every promotion** instead of quietly defaulting; a business with no active account at all is listed in the migration output and left alone. ⚠ **Named, not merely permitted:** onboarding *does* create the signer's own membership as `admin` at sign-up, by design (`OnboardingService.cs:436-437` @ debadda0) — but the code's own comment there (`:430-435`) argues, and this row agrees, that it is not the forbidden rule: it is the one moment the platform knows it is creating a business and the person signing for it in the same breath, so nothing is inferred from account order after the fact. The forbidden rule is a standing promotion applied to an *existing* account later — which is exactly what migration 15's repair does, and why that repair is the one path required to audit each promotion (**[F13-R23]** shares this source). And `admin` still grants **no additional read** **[F01-R14]**. Original text: *"A customer account carries an **admin** boolean **[DEC-71]**. It is set and cleared by a PeakPower employee **[DEC-16]**, never by the customer, never derived from a request parameter and never defaulted on (no "first account of a company is admin" rule). It grants **no additional read or write**: an admin sees and does exactly what a non-admin sees and does, and a **non-admin may still accept an offer [DEC-18]**. Its only effect is to make the account eligible to give — or refuse — a four-eyes approval **[F13-R44]**. Any endpoint that gates an ordinary read or write on the flag is a defect (§3, rule 11)."* ⚠ **Amended 2026-10-12 by [DEC-179]:** the role approves nothing; the original text's *eligibility to give or refuse a four-eyes approval* is history and the role gates the administrative writes only. | Must |
| ~~F13-R42~~ | ~~A customer **company** carries a **four-eyes enabled** boolean **[DEC-71]**. There is **no threshold**, in euros or in megawatts: ⚠ **[DEC-33]**'s threshold reference data **[F05-R50]** is replaced, not set to zero, so nothing resolves a value at acceptance time. When the flag is off, the admin flag has no behavioural effect anywhere in the platform. When it is on, the actions enumerated in [F05](F05-energy-block-trading.md) require a second admin. Changing the flag is an employee action, audited like any other **[DEC-17]**.~~ ⚠ **Removed 2026-10-12 by [DEC-179]** — the company has no four-eyes flag; the column is dropped by migration 39. | Must |
| F13-R43 | ⚠ **Corrected 2026-09-03: the flag reaches the API as its own boolean `is_admin` claim.** There is no `roles` claim and no `customer.*` role vocabulary on either API, and `ICustomerContext.IsAdmin` reads the boolean. The **re-validation** below is achieved by a different mechanism and the guarantee is intact: `is_admin` is not compared to the account row per request, but changing the flag **bumps `security_stamp`**, and the `stamp` claim IS compared on every request **[DEC-117]** — so a token minted before the flag was cleared is rejected on its next call. Original text: The admin flag reaches the API as a **second entry in the existing `roles` claim** (`customer.admin` beside `customer.user`), so that deny-by-default endpoint declaration **[F13-R18]** keeps one authorisation vocabulary instead of gaining a parallel boolean one. Like `customer_id` and `account_id` it is **re-validated against the platform's own account record on every request**, and the token is rejected on mismatch **[F13-R16]** — a claim that decides who may release money must not be trusted on the token alone, because a token issued before the flag was cleared would otherwise still approve. In the PoC it arrives from the development context provider **[F13-R30]**, for the same reason `account_id` does: the four-eyes path cannot be exercised before authentication exists otherwise. ⚠ **`four_eyes_enabled` is deliberately *not* a claim** — it is company reference data read server-side per request, so switching the mode takes effect immediately instead of at the next token refresh. ⚠ **Amended 2026-10-12 by [DEC-179]:** the claim and its re-validation stand for the administrative writes; the remarks about who may *release money* or *approve* are history. | Must |
| ~~F13-R44~~ | ~~The identity layer exposes the single predicate the four-eyes rule is built on: *account B is an **admin** of the **same** company as account A, and B ≠ A* **[DEC-71]**, **[DEC-17]**. A company-level check is not sufficient and **self-approval is rejected at this layer**, not only in the trading UI — the approval API is reached by more than one client over the platform's life.~~ ⚠ **Removed 2026-10-12 by [DEC-179]** — there is no approver predicate; `CanApproveFor` is deleted. | Must |
| F13-R46 | The customer **usage API** authorises on the same `customer_id` scope as the portal, through the same global query filter **[F13-R17]** and the same `404`-not-`403` behaviour **[F13-R19]** **[DEC-97]**. A usage credential reads the usage of **its own company** and nothing else: there is no cross-company scope, no employee scope and no "all customers" mode on this surface. | Must |
| F13-R47 | The usage API exposes **usage data only** — no forward price, no price indication, no offer and no export of either **[DEC-97]**, **[DEC-81]**, **[DEC-27]**. This is enforced by the surface not carrying those endpoints, rather than by a role check that a later change could relax. ⚠ The credential and the transport are **[OQ-95]** (API or file/FTP); the scope rule above holds whichever is chosen, which is why it is written before the transport is. | Must |
| F13-R48 | ⚠ **New 2026-09-18 by [DEC-155].** The back office authorises **staff-account management** to an **admin operator** only. `employee.employee` carries an `is_admin` boolean, **proven per request from the database, never a token claim** — `EmployeeSessionMiddleware` records it and the `BackOfficeAdmin` policy reads it, so a demotion takes effect on the next request — and that policy gates the six `/api/v1/operators` endpoints (list, create-with-invite, edit = rename + promote/demote, deactivate, reactivate, resend-invite) **on top of** the back-office tenancy classification every employee endpoint already carries; **every existing employee endpoint stays open to any operator** and the gate is additive. A new operator is invited by an emailed **set-your-password** link that reuses the `employee.password_reset_token` path **[DEC-146]** at a **14-day** lifetime (the forgot-password token stays one hour) and is redeemed through the **existing** completion endpoint — no admin sets or sees a staff password, and **[DEC-142]** makes the username the address the invite is sent to. The back office keeps **at least one active admin**: a demotion or deactivation that would leave none is **refused**, race-safe under a `SELECT … FOR UPDATE` spanning the check through the save. `app_employee_role` may write only the **non-credential** columns of `employee.employee` — `display_name, is_admin, is_active, security_stamp` (⚠ and `receives_trade_desk_mail` from 2026-10-01, [F13-R49]) — **never `password_hash` or `username`**; the token, reset and refresh tables stay **owner-connection only**. | Must |
| F13-R49 | ⚠ **New 2026-10-01 by [DEC-168].** Each operator carries a **`receives_trade_desk_mail`** setting (`boolean NOT NULL DEFAULT true`; JSON `receivesTradeDeskMail`) that decides whether that operator receives the **two trade-desk mails** — *new trade request* and *accepted — ready to confirm*. A back-office **admin** sets it on the Operators **invite** form and **edit** page, beside *Admin*, and the list shows it, behind the same `BackOfficeAdmin` gate as every other `/api/v1/operators` route **[F13-R48]**; there is no self-service toggle. It is **on by default**, so existing operators keep receiving desk mail after the migration and a new operator receives it unless the admin unticks it. It governs **only** the desk mails — the password-reset and invite mails ignore it — and a deactivated operator never receives desk mail whatever the setting says; reactivating restores it. Recipients are the operators with `is_active` **and** the setting on, admin or not; nobody opted in means the notice is marked sent with `recipient_count = 0` and a warning is logged ⚠ **Amended 2026-12-09 by [DEC-229]:** each operator carries a second, independent setting, **`receives_price_alert_mail`** (*Price data alerts*; `boolean NOT NULL DEFAULT false`, **on for every active admin** at migration 72; JSON `receivesPriceAlertMail`), that decides who is mailed when price data fails. It is set on the same invite form and edit page, behind the same gate, and the list shows it next to *Trade-desk email*; on the PUT, an absent field keeps the current value. It never affects the desk mails, and the reverse | Must |
| F13-R50 | ⚠ **New 2026-10-21 by [DEC-185].** A login with two or more active memberships can open a **read-only aggregated view** of all of them (`GET /api/v1/portfolio`): totals for the latest delivered month and one row per business. Each business's figures are read under **that business's own tenancy** (row-level security and the query filter both moved to it, membership re-proved), never across tenants in one query and never on the owner connection; the request returns to the token's business afterwards. A business the login is not an active member of never appears, by id, name or figure. | Must |
| F13-R51 | ⚠ **New 2026-10-21 by [DEC-185].** A signed-in login can **add a business**: the onboarding wizard without its personal step, started by `POST /api/v1/onboarding/applications/for-current-account`. Signing gives the **existing** account an admin membership in the new company and creates no second account; the login's other memberships and roles are unchanged. Any role may do this. | Must |
| F13-R52 | ⚠ **New 2026-11-13 by [DEC-216].** Deleting a login or a company is **session-final**: the login's security stamp is bumped (its access tokens fail on the next call) **and every refresh token it holds is revoked**, in every business, since a stamp bump never reaches a refresh row; a company's deletion also revokes every refresh token bound to the company. Whoever deletes their own login has the refresh cookie cleared in the same answer; a company's deletion is scheduled **[F01-R62]** and ends its members' sessions only when it runs, so the requester stays signed in until then. A colleague who is also in another company stays `ACTIVE` and keeps the sessions they hold there. The customer host's refusals (`company-closure-blocked`, `account-deletion-blocked`) are decided before the first write, because that host commits after any non-throwing response. | Must |
| F13-R53 | ⚠ **New 2026-11-13 by [DEC-216].** A deactivated customer login **with no live membership anywhere** can be **reopened by accepting a company invitation** sent to its address (or by the onboarding wizard for that address, `via: onboarding`, same rules): the accept treats the person as new (first name, last name and a password that meets the rules) and reactivates the **same** account row with the new password; the old hash is discarded, the stamp is bumped, every refresh token is revoked and `ACCOUNT_REACTIVATED` is audited (`via: invitation`). It never takes the token-only branch, so a deleted login's old password is never a way in. A login staff deactivated while it was still a member, and a login in `PENDING_APPROVAL`, are still refused with the one indistinguishable `409`. Deleting a company expires its open invitations, and an accept for a company that is not `ACTIVE` or `PROSPECT` gets that same `409`, decided under `FOR SHARE` on the company row. | Must |

### User lifecycle

| ID | Requirement | MoSCoW |
| --- | --- | :--: |
| F13-R21 | An employee can create a customer account and invite the person by email; the invitation is single-use and time-limited (default 14 days). ⚠ **Extended 2026-09-10 by [DEC-152], and the fourteen days is KEPT exactly.** A customer **admin** may now issue the same invitation for their own business — `POST /api/v1/company/invitations` — so the issuer is no longer only an employee. Everything else about the token is unchanged and deliberately identical to the password-reset mechanics: 32 CSPRNG bytes, only a SHA-256 digest stored, single use, and **[F13-R21]**'s fortnight rather than the reset flow's hour. ⚠ **The endpoint answers `202` whether or not the address is known**, and the throttle counts both branches, because an invitation must never reveal whether an address already has a login. ⚠ **An earlier revision of the design attributed the "accepting activates the identity" text to this row; it does not carry it** — that is **[F13-R22]**, and the invite-issuing text is R21 alone. | Must |
| F13-R22 | ⚠ **Reversed 2026-09-10 by [DEC-152]** — and already half-reversed before it: **[DEC-119]** removed the provider this row hands the credential to. The shipped accept has **three** paths behind one anonymous endpoint, and the `INVITED` → `ACTIVE` transition is only one of them (`InvitationEndpoints.cs` @ debadda0). **(i)** A known address whose login is already `ACTIVE` gets a **membership only** — no account-status change (`:453-472`, membership creator `:459`). **(ii)** A **pre-existing `INVITED` account** — for example one the back office created — is completed **in place** via `unfinished.CompleteInvitation(...)` (`:402-414`): this is the **only** real `INVITED` → `ACTIVE` transition left. **(iii)** An **unknown address** has its account created **directly** as `AccountStatus.Active` (`:417-432` — the code's own comment says so): there is no provider identity to "activate", so for this path the `INVITED` → `ACTIVE` lifecycle is carried instead by `customer_invitation.accepted_at` moving null → timestamp (`MarkAccepted`, `:472`), never by the account status. ⚠ **All three paths are anonymous and run on the owner connection** — the invitation token is the authorisation, not tenancy: a known-address accept cannot run authenticated, because `app.customer_id` would be the invitee's *current* business and the row being inserted is the very thing that would make the admin predicate true. Indistinguishability is required for the **issue** only (contract §11) — the accept's `400`/`409` responses are visible to the token holder alone. Original text: *"Accepting an invitation activates the identity in the provider, where the person sets their own credential, and links it to the platform account record. The account moves `INVITED` → `ACTIVE`."* | Must |
| F13-R23 | A company may have any number of accounts. Creating the second and subsequent accounts is the same operation as the first — there is no notion of a primary or owner account. ⚠ **Upheld 2026-09-10 by [DEC-152], and annotated because the surrounding requirements were not.** Membership introduces no owner: **owning a business is being an `admin` of it**, which is a role several people hold at once, not a single privileged seat. Membership is created by five paths as shipped, not by one uniform operation: onboarding sign-up makes the signer's own membership `admin` (`OnboardingService.cs:436-437` @ debadda0); invitation accept creates or restores one (`InvitationEndpoints.cs:459`); the back office creates one with the role named in its request (`AccountEndpoints.cs:125`); the demo seeder creates one per seeded person (`DemoDataSeeder.cs:183`); and migration 15's backfill promotes an existing account for a business left with none. None of the five designates a primary or owner account, and the only asymmetry anywhere is the **floor** (~~two admins for a four-eyes business,~~ *(struck 2026-10-12, [DEC-179])* one admin for every business), which is a minimum on a population, not a seat. ⚠ The account that *does* start as `admin` at creation is the one who signs up and creates the company — but the shipped code's own comment (`OnboardingService.cs:430-435`) argues this is not **[F13-R41]**'s forbidden standing "first account is admin" rule: it is the one moment the platform knows it is creating a company and the person who signed for it in the same breath, so nothing is inferred after the fact. Migration 15's first-admin repair is a separate, later case — a one-off data fix for a business left with none — and it **writes an audit record per promotion** precisely because a standing "first account is admin" rule is what **[F13-R41]** forbids. | Must |
| F13-R24 | An employee can deactivate a customer account, immediately revoking its sessions. Deactivation never removes the account record, so historical attribution stays resolvable **[F05-R46]**. | Must |
| F13-R25 | An admin can manage employee accounts and role assignments. | Must |
| F13-R26 | User accounts are deactivated, never deleted, so audit references stay resolvable. | Must |
| F13-R27 | An account holder can update their own first name, last name, job title, phone and notification preferences; email changes go through verification. Username is immutable. | Should |
| F13-R28 | An account holder can see the other accounts of their own company — name, job title, email, status — so they know who else can act **[DEC-62]**, **[F01-R21]**. Under **[DEC-16]** any colleague can already spend the company's money, so this discloses nothing an employee could not tell them on the phone. ⚠ **Amended 2026-08-19 by [DEC-71]**: the list also shows **who is an admin**. ~~Without it, a user at a four-eyes company cannot tell who to ask for approval, and a 30-minute offer window **[DEC-111]** is not long enough to find out by phone.~~ *(struck 2026-10-12, [DEC-179])* ⚠ **Amended again 2026-09-10 by [DEC-152].** The list becomes the **member-management surface**: it shows each colleague's `membershipRole` and, for an `admin`, offers role change and removal in place — `GET`/`PATCH`/`DELETE /api/v1/company/memberships`. The *read* stays available to every member, unchanged and un-gated, because knowing who else can act is not a privilege. ⚠ **It is scoped to the active business and to nothing else, and the reason is sharper than privacy.** The membership policy's `USING` carries a permissive `OR` on `account_id` that makes the **querying account's own** memberships in **other** businesses technically readable while it acts for this one — not a colleague's: the `account_id` branch compares against the caller's own id, so no other account's row ever satisfies it, and a genuinely different colleague's membership at some third business stays invisible under any query this endpoint could write. So every admin query carries an explicit `AND customer_id = @active`, and what it actually guards is the query, not a third party's secrecy: left unfiltered, an admin's own membership in an unrelated business would leak into what is supposed to be *this* business's member list — and, load-bearing, into the **admin floor count**, which an admin could otherwise inflate by self-registering a shell business where she is sole admin, so the count reads two where the real company has one, then removing the other admin unchallenged. **[DEC-152]**'s own rationale still describes this as showing "colleagues' **other** businesses" and carries whether to change it as registered debt; that phrasing is loose — it is always the acting account's own row the `OR` exposes, never a different colleague's — but the debt itself, and any change to the predicate, stays open there, not here. ⚠ **An earlier revision of the design attributed [F01-R21]'s "read-only; changes go through PeakPower" wording to this row. It does not carry that text** — this row was never read-only-by-wording, only by consequence. | Must |
| F13-R29 | Customer users can see their own active sessions and sign them out. | Could |

⚠ **[DEC-71] adds one field to this lifecycle, not a step.** The admin flag is set at creation and
changed afterwards by a **PeakPower employee only** **[DEC-16]**, **[F13-R41]** — there is no
self-service promotion and no customer-side user management (see the tension recorded in §1).
~~Deactivation **[F13-R24]** also removes the ability to approve, so deactivating the second admin of a
four-eyes company disables the control without disabling the mode.~~ Deactivation warns only when it removes a company's last active account **[F12-R17]**; the floor of one admin is enforced on demotion and removal **[DEC-157]**.

### Tenancy context

New with **[DEC-20]**. These exist so that "the PoC has no authentication" cannot quietly become "the
PoC has no tenancy".

| ID | Requirement | MoSCoW |
| --- | --- | :--: |
| F13-R30 | The `customer_id` / `account_id` request context is a first-class pipeline, independent of how it was obtained. In the PoC it is supplied by a **development context provider**; in production it is supplied from validated token claims **[F13-R14, R15]**. The global query filter **[F13-R17]**, row-level security and the `404`-not-`403` behaviour **[F13-R19]** read the context, never the request, and are exercised against it from the first commit **[DEC-20]**. | Must |
| F13-R31 | The development context provider is available in development and test configurations only. It cannot be activated in a production configuration, and the application refuses to start if it is present there. A dev context provider reachable in production is a tenancy bypass, which is [R-06](../70-delivery/02-risks.md) by another route **[DEC-20]**. | Must |
| F13-R32 | The Entra adapter maps provider claims onto `customer_id` and `account_id`. This mapping is the fiddliest part of the provider integration and is **spiked before the end of Phase 1** **[DEC-20]**, **against PeakPower's corporate Entra tenancy and not a throwaway developer tenant** **[DEC-67]** — proving it once against the configuration that will actually run. ⚠ **The spike therefore carries an external dependency**: tenant *access* is granted outside the delivery team and is tracked with a named owner and a date in [Roadmap §2.1](../70-delivery/01-roadmap-and-phasing.md). It has no substitute — the local OIDC container required by **[DEC-67]** proves discovery, PKCE, token validation and the claim **contract**, never Entra's claim **mapping**. If access is late the spike's date moves; it does **not** move to another tenant **[R-24]**. | Must |

### Break-glass access

New with **[DEC-53]**, which **amends [DEC-29]** and closes [OQ-44]. A managed identity provider moves
the availability risk off PeakPower; it does not remove it, and "nobody can sign in to the financial
application" needs an answer that does not depend on the thing that is down.

**This is a bounded exception.** It exists for **employees**, for **provider unavailability**, and for
nothing else. Customers stay fully provider-authenticated **[F13-R02]**; there is no customer-facing
break-glass and no "emergency password reset" for a customer account.

| ID | Requirement | MoSCoW |
| --- | --- | :--: |
| F13-R33 | The platform holds a username and a **password hash** for a small set of **explicitly named employee accounts** **[DEC-53]**. The set is enumerated in configuration and reviewed on a schedule; there is **no shared account**, no generic `admin`, and no way to create a break-glass account other than the reviewed, audited path — a break-glass account nobody can name is an unowned credential. | Must |
| F13-R34 | Break-glass accounts are **disabled by default** **[DEC-53]**. Enabling one is an explicit, audited action by a second named administrator, is **time-boxed**, and reverts to disabled automatically when the box expires. ⚠ **[DEC-53] does not state the duration.** It is configuration with no shipped default, for the same reason as the four-eyes threshold **[F05-R50]**: a guessed window is either too short to be usable in an incident or long enough to become a standing account. Set it before the path is enabled for the first time. ⚠ **The comparison, not the requirement, is dated 2026-08-19**: **[DEC-71]** replaced the four-eyes threshold **[F05-R50]** with a per-company mode, so there is no longer a threshold to be analogous to. The reasoning stands unchanged on its own, and **[DEC-53]** is untouched — the duration is still unset and is still **[OQ-89]**. | Must |
| F13-R35 | Credentials are stored **only as a hash**, using a current memory-hard password hash with per-credential salt, and are never recoverable, never logged and never displayed after issue **[DEC-53]**. Rotation is scheduled, and is **mandatory after every use** — a break-glass password that survives the incident it was used in is a standing credential wearing an emergency label. | Must |
| F13-R36 | Break-glass sign-in requires a **second factor that does not depend on the identity provider** **[DEC-53]** — a platform-verified TOTP secret or a hardware token, enrolled out of band. A second factor delivered through Entra, or through anything federated to it, fails the only test that matters: it will be unavailable exactly when the path is needed. | Must |
| F13-R37 | **Every break-glass authentication attempt, successful or not, raises an immediate alert** over a channel that does not depend on the identity provider, and is written to the audit log with the named account, timestamp, source address, the second-factor result and the stated reason **[DEC-53]**, **[F15](F15-audit-and-observability.md)**. Enabling, disabling, rotation and failed second factors alert on the same channel. Silent break-glass is indistinguishable from a compromise. | Must |
| F13-R38 | A break-glass session grants the **minimum function set** needed to run the platform through an outage, and **never** more than the same employee's normal roles **[F13-R12]**, **[F13-R20]**. It gives no customer-portal access and no ability to act on a customer's behalf. ⚠ **The function set itself is not specified by [DEC-53]** — it has to be decided with operations, written down, and enforced as a role rather than assumed from "admin". Until it is, the safe reading is read-only plus the specific actions an incident actually requires. It is registered as **[OQ-89]**, together with the time box **[F13-R34]**, and the 2026-08-19 round did **not** answer it. | Must |
| F13-R39 | The path is **rehearsed on a schedule** (at least twice a year and after any change to it), the rehearsal is recorded with date, participants and outcome, and a failed rehearsal is treated as an incident **[DEC-53]**. **An unrehearsed break-glass path is not a break-glass path** — it is an untested credential store with an optimistic name. | Must |
| F13-R40 | Break-glass sign-in has its **own** rate limiting, lockout and breach procedure, separate from anything the provider does, and a documented, practised way to disable every break-glass account at once on suspicion of compromise **[DEC-53]**. The credential store is a new asset in the threat model **[Security](../20-architecture/07-security.md)** and must be entered there as one. | Must |

## 3. Business rules

1. **Two realms, no crossover.** An employee token is never valid on the customer API and vice
   versa, enforced by audience validation.
2. **`customer_id` comes from the token, always.** Any code path that reads a customer identifier
   from a route, query string, body or header for authorisation purposes is a defect. ⚠ **This is
   an architecture test, not advice** (added 2026-09-03): *no type outside the context-provider
   assembly reads a customer identifier from `HttpContext`.* It runs from week one alongside the
   other five facts, because the slice that builds the tenancy pipeline is precisely the slice
   where taking the shortcut is tempting.
3. **Deny by default.** Both at the endpoint level and at the data-access level.
4. **Deactivate, never delete.** Audit trails must remain readable years later.
5. **Impersonation is read-only** **[F12-R31..R33]**.
6. **Provider-agnostic.** No provider-specific API calls in domain code; provisioning goes through one
   adapter. ~~**[DEC-20]** names Entra ID as the provider~~; it does not license Entra-shaped code
   outside that adapter. ⚠ **Amended 2026-09-03 by [DEC-119]: there is no provider.** With no access
   to the corporate Microsoft tenancy, the platform owns identity outright — JWT only, no Entra, no
   Microsoft integration, no external identity provider anywhere in the proof of concept. The rule
   survives its own premise and is now the thing that keeps a provider reintroducible: `ICustomerContext`
   is still the one seam, so a provider goes behind one registration rather than through a rewrite.
7. ~~**The platform holds no customer credential [DEC-29].** Not a password, not a hash, not a reset
   token.~~ ⚠ **Reversed 2026-09-03 by [DEC-113], and made permanent by [DEC-119].** The platform
   holds an **Argon2id hash** on `customer_account.password_hash`, **owns the reset path**, and
   stores hashed reset and refresh tokens. What survives of the rule is the containment: the hash is
   never logged and never returned by any endpoint, and every control the break-glass exception below
   demanded — hashing, rotation, revocation — now applies to the customer realm too. Hard lockout and
   MFA are **not** in scope; sign-in carries a progressive delay instead, because a hard lockout on a
   username is a denial-of-service primitive against a named customer. Original text and its
   exception, unchanged and still binding for employees: **[DEC-53]** amends this for **employees only**: the named break-glass accounts hold a hash
   **[F13-R33]**, disabled by default, second-factored off-provider, alerted on every use and
   rehearsed. Everything outside that enumerated set is unchanged, and the exception is not a licence
   to store any other credential "while we are at it".
8. **No authentication is not no tenancy [DEC-20].** The context pipeline, the query filter and the
   `404` behaviour are unconditional. A build with authentication disabled still scopes every query.
   ⚠ **Honoured rather than superseded by [DEC-117]** (2026-09-03): real sign-in exercises the same
   pipeline more strongly than a development switcher would, and the development context provider is
   still built and still registered — under `IsDevelopment()` only, with a startup guard that turns
   a Production host wired to one into a boot failure.
9. **Break-glass is exercised or it does not exist [DEC-53].** Rehearsal is a requirement
   **[F13-R39]**, not a good intention, and the alerting **[F13-R37]** is what makes a real use
   distinguishable from an attacker finding the same door.
10. **Customer MFA is somebody else's control [DEC-51].** The platform records the evidence and makes
    no decision. It must therefore never *claim* MFA was applied, only report what `amr` said.
    ⚠ **Amended 2026-08-19 by [DEC-92].** The *enforcement* is still somebody else's — Conditional
    Access on the corporate tenancy **[DEC-66]** — and the platform still never claims more than `amr`
    says. What changes is that it now makes exactly one decision on the evidence: **no second factor,
    no session** **[F13-R45]**.
    ⚠ **Suspended 2026-09-03 by [DEC-119], and this is the half that matters.** There is no tenant,
    so nobody is enforcing MFA at either end. The token carries `amr: ["pwd"]` — a password — and
    **nothing rejects on it**: the claim is issued and read by no one. The rule's own last clause is
    what saves it from being a false record: the platform must never *claim* MFA was applied, and it
    does not. **[F13-R45]** is recorded and unbuilt.
11. **Two levels, and the flag grants nothing [DEC-71].** ~~`customer.admin` is eligibility to approve,
    not extra access.~~ ⚠ **Amended 2026-09-10 and 2026-10-12 ([DEC-152], [DEC-179]):** `customer.admin` is the `admin` role; it gates the administrative writes and no read. Any code path that gates an ordinary read or write on it — a report, a screen, a
    higher limit — is a defect, because it turns one bit into an org chart **[F13-R41]**.
12. ~~**Nobody approves their own action [DEC-71], [DEC-17].** The approver must be a **different admin account of the same company**, checked in the identity layer **[F13-R44]** rather than in a client. A company-level check would let one person approve themselves from a second tab.~~ ⚠ **Struck 2026-10-12 by [DEC-179]:** nobody approves anything.
13. **The usage API is company-scoped and carries no price [DEC-97], [DEC-81].** It reads through the
    same `customer_id` filter as the portal **[F13-R46]** and has no price endpoints to reach
    **[F13-R47]**. An unattended credential is exactly where a scope mistake goes unnoticed longest.

## 4. Token shape

```jsonc
// Customer portal access token (claims of interest)
{
  "iss": "https://id.peakpower.example/realms/customers",
  "aud": "peakpower-customer-api",
  "sub": "9f3c…",                    // stable provider subject
  "preferred_username": "jdevries",
  "customer_id": "c-000142",         // the COMPANY — scopes every query
  "account_id": "acc-0031",          // the PERSON  — stamped on every write
  "roles": ["customer.user", "customer.admin"],
                                     // customer.user: every account, always      [DEC-16]
                                     // customer.admin: the admin flag, optional  [DEC-71]
                                     // two levels, no third; re-validated against
                                     // the platform record on every request      [F13-R43]
  "name": "Jan de Vries",
  "email": "j.devries@vandersteen.nl",
  "locale": "nl-NL",
  "amr": ["pwd", "mfa"],             // VERIFIED, not merely recorded - a token with
                                     // no second factor is rejected   [DEC-92], [F13-R45]
                                     // (was: evidence only - tenant policy decides [DEC-51])
  "exp": 1785312000
}
// (four_eyes_enabled was never a claim and no longer exists - DEC-179)
```

Two identifiers, two jobs — and they must not be confused. ⚠ **Since [DEC-71] there is a third claim
below**, which is not an identifier and answers a different kind of question:

| Claim | Answers | Used for |
| --- | --- | --- |
| `customer_id` | *Whose data is this?* | Query scoping, row-level security, `404` on cross-customer access |
| `account_id` | *Who is doing it?* | Attribution on trade events, wallet entries and audit records |
| `customer.admin` in `roles` | *May this person administer the business?* | ~~Four-eyes eligibility, and nothing else~~ **[DEC-152]**, **[F13-R41]** *(⚠ amended 2026-10-12, [DEC-179])* |

Neither is ever accepted from the request. `account_id` grants nothing — two accounts of one company
with different `account_id` values have byte-identical permissions. ~~⚠ **Amended 2026-08-19 by
[DEC-71]**: the first sentence stands for all three claims, and `account_id` still grants nothing. The
last clause is now narrower — two accounts have byte-identical permissions **on every ordinary read
and write**, and differ only in whether they may stand as the second pair of eyes. That is the whole
difference, and it is deliberately expressed in the `roles` claim rather than as a new boolean so the
deny-by-default endpoint declaration **[F13-R18]** keeps one vocabulary.~~ ⚠ **Struck 2026-10-12 by
[DEC-179]:** there is no second pair of eyes, so the original sentence stands again; the
membership role [DEC-152] is the only thing that tells two accounts apart.

The issuer and realm values above are illustrative. Under **[DEC-20]** they become the Entra corporate
tenant for employees and an External ID tenant for customers; the **claim contract does not change**,
which is what keeps the domain code provider-agnostic. In the PoC there is no token at all and the same
two values arrive from the development context provider **[F13-R30]**.

```jsonc
// Employee portal access token
{
  "iss": "https://id.peakpower.example/realms/employees",
  "aud": "peakpower-employee-api",
  "sub": "4b1a…",
  "roles": ["employee.trader", "employee.viewer"],
  "email": "…",
  "amr": ["pwd", "otp"],             // MFA evidence
  "exp": 1785312000
}
```

The `customer_id` claim is the single most security-critical field in the system. It is set once at
provisioning, is never writable by the user, and is validated against the platform's own account
record on every request — belt and braces, because the cost of getting it wrong is one customer
seeing another's trading position.

`account_id` is the second: not because it grants access, but because an attribution that names the
wrong person is worse than one that names nobody.

## 5. Provider decision — Microsoft Entra ID [DEC-20]

**Decided.** Entra ID in production; no authentication at all in the PoC. The comparison below is
kept as the record of what was considered, not as an open choice. Full detail in
[Identity provider](../30-integrations/05-identity-provider.md).

| | Authentik (self-hosted) | Microsoft Entra ID | Okta |
| --- | --- | --- | --- |
| Cost at ~200 users | Infrastructure only | Low if already licensed | Highest |
| Operational burden | **PeakPower's** — patching, HA, backups | Managed | Managed |
| Multi-realm separation | Good | Workable via External ID for customers | Good |
| Customer-facing branding | Full control | Good with External ID | Good |
| Data residency | Full control | Configurable EU | Configurable EU |
| Time to first login | Days | Hours **once access is granted** — the tenancy exists **[DEC-66]** | Hours |
| Lock-in | Low | Moderate | Moderate |

**The decision followed the recommendation:** **Entra ID for employees** and a customer-facing tenant
for customer users, which removes an availability-critical component from PeakPower's own operational
scope. Self-hosting an identity provider would mean owning uptime for the thing that gates access to
a financial application — a real and permanent cost. Entra only makes sense against an existing
Microsoft tenancy, so **[DEC-20]** effectively answers **[OQ-73]** as well — and **[DEC-66]**
confirms it: the corporate tenancy exists, so the premise held.

Two things this decision does **not** settle, and they are the ones to plan around:

| | Consequence |
| --- | --- |
| **Claim mapping** | Entra's `customer_id` claim mapping is the fiddliest part of the provider adapter. Spike it before Phase 1 ends **[F13-R32]**, against the corporate tenancy **[DEC-67]**. ⚠ It stays **unproven until tenant access arrives**, which is a deliberate trade — one proof against the real configuration, at the cost of putting an external dependency on the critical path ([Roadmap §2.1](../70-delivery/01-roadmap-and-phasing.md)) |
| **Lock-in** | Rated *moderate* above and unchanged by the decision. The provider-agnostic rule (business rule 6) is what keeps it moderate |

## 6. Edge cases

| Case | Behaviour |
| --- | --- |
| PoC request with no token at all | Served under the development context provider's `customer_id` / `account_id` **[F13-R30]**. The query filter, row-level security and `404`-not-`403` behave exactly as in production — that is the point of building it this way **[DEC-20]** |
| Development context provider found in a production configuration | The application refuses to start **[F13-R31]**. Failing to boot is the correct response to a tenancy bypass |
| Entra returns a token with no `customer_id` claim | Rejected. The claim mapping is provider configuration, and a missing mapping is a configuration failure, never a default-to-something **[F13-R32]** |
| Provider unavailable | Existing sessions keep working until token expiry; new logins fail with a clear message. **Named employees have a break-glass path [DEC-53]** — disabled until an administrator enables it, second-factored without the provider, alerted and audited on every use **[F13-R33..R40]**. Customers have none and wait for the provider |
| **Break-glass used when the provider is in fact available** | Permitted but conspicuous. The alert fires exactly as it would in an outage **[F13-R37]**, and the use is reviewed. Break-glass is not gated on a health check — a gate that has to decide whether the provider is "really" down would fail in the grey cases that matter |
| **A break-glass account is enabled and never used** | It auto-disables when its time box expires **[F13-R34]**. A standing enabled account is the failure mode this requirement exists to prevent |
| **Second factor unavailable during an incident** | The path fails closed. There is no bypass, because a break-glass path with a bypass is a password-only path **[F13-R36]**. The remedy is enrolment of more than one named account, not a weaker check |
| **Customer token whose `amr` carries no second factor** | Rejected; no session is established **[F13-R45]**, **[DEC-92]**. The remedy is enrolment in the tenant, which the platform cannot perform on the user's behalf, so the sign-in fails with a message that says exactly that and a support route. ⚠ If this starts happening to *everyone*, the tenant policy changed **[DEC-66]**, not the platform |
| **Token carries `customer.admin` but the platform record does not** | Rejected, exactly like a `customer_id` / `account_id` mismatch **[F13-R43]**, **[F13-R16]**. This is the case that matters: a token minted before the flag was cleared must not keep the administrative writes (an invitation, a bank-account change, a withdrawal) for the rest of its 15 minutes **[F13-R07]** |
| ~~**Four-eyes is enabled and the company has only one admin account**~~ | ~~The sensitive action can be taken but can never be approved, so it expires. The control is structural — the approver must be a *different* admin **[F13-R44]** — so a four-eyes company needs at least two admins. Flagged at provisioning and again when the second admin is deactivated or un-flagged, at the same point as deactivating a company's last active account **[F01-R19]**~~ ⚠ **Removed 2026-10-12 by [DEC-179]** — there is no four-eyes. |
| ~~**A non-admin accepts an offer at a four-eyes company**~~ | ~~Allowed. A non-admin keeps every ordinary privilege **[DEC-18]**, **[F13-R41]**; the approval that follows still has to come from an admin, and never from the acceptor **[F13-R44]**. ⚠ **[DEC-71]** words its rule around *an admin* taking the action, while **[DEC-18]** leaves acceptance open to any account. The reading here honours both. If the intent was that only admins may take sensitive actions at a four-eyes company, that contradicts **[DEC-18]** and has to be decided explicitly rather than inferred~~ ⚠ **Removed 2026-10-12 by [DEC-179]** — there is no four-eyes company; any active member may accept **[F05-R43]**. |
| **Usage-API credential asks for a price** | There is no such endpoint to ask **[F13-R47]**, **[DEC-81]**. Not a `403` and not an empty result — the surface does not carry prices at all, which is the only version of this rule that cannot be relaxed by a later configuration change |
| **One person works for two customer companies** | ⚠ **Reversed 2026-09-10 by [DEC-152] — this row was the entire goal of that decision, and it is the headline of it rather than a footnote.** **Supported.** One login holds one `customer.customer_membership` row per business, each with a **`membershipRole`** of `admin`, `trader` or `viewer`; the access token names the **active** business and carries no role at all, and every request proves the membership against the database before `app.customer_id` is honoured. The premise is gone rather than worked around: `customer_id` is **no longer a column on `customer_account`** (migration 15), so nothing is "fixed per account" any more. A rail switcher changes the active business without a second sign-in, and sign-in lands in the business last used. Original text: *"Not supported. They need a second account with a different username, because `customer_id` is fixed per account. Flagged at provisioning."* |
| Two accounts of one company act on one trade | Supported and expected **[DEC-18]** |
| A company reaches its last active account | Deactivating it needs explicit confirmation **[F01-R19]** |
| Employee leaves | Deactivated in the provider; sessions revoked at next token refresh, immediately for a forced revocation |
| Token with an unknown role | Treated as no role; access denied and logged |
| Customer user deactivated mid-session | Next request fails authorisation; the UI returns to sign-in |
| Invitation email never arrives | Employee can resend or reissue; the old link is invalidated |

## 7. Out of scope

- Self-service customer registration.
- Social login.
- **Break-glass, password storage or credential recovery for customer accounts** — **[DEC-53]** is an
  employee-only exception and does not extend here.
- **Platform-side MFA enforcement or exemption for customers** — tenant policy owns it **[DEC-51]**.
  ⚠ **Amended 2026-08-19 by [DEC-92]**: still out of scope to *implement* MFA, run enrolment, offer a
  step-up or hold a per-account exemption. **Verifying** the authentication-method claim is now in
  scope **[F13-R45]**.
- ~~**Any intra-company role beyond the admin flag** — a viewer / trader / approver hierarchy stays out
  **[DEC-71]**, **[DEC-16]**. Two levels, and the second exists only for four-eyes.~~ ⚠ **Moot since 2026-10-12 ([DEC-179]).**
  ⚠ **Reversed 2026-09-10 by [DEC-152], and reversed rather than narrowed** — the distinction matters,
  because an earlier revision of the design called this a narrowing and it is not. The platform ships
  that **literal triple**: `admin`, `trader` and `viewer` on `customer.customer_membership`. And the
  second level is no longer four-eyes-only: `admin` gates invitations, role changes, removals and
  entitlements **[DEC-150]** — ordinary writes, which **[F13-R41]** used to call a defect. What
  survives is the *shape* of the check — exactly one role gates anything, `trader` and `viewer` gate
  nothing, and every account of a business still sees identical data **[F01-R14]**. What is still out
  of scope is any **behavioural** difference between `trader` and `viewer`, a way to leave a business
  on your own initiative, transferring a business, and a **back-office membership screen** —
  **[OQ-105]**. ⚠ **Amended 2026-09-23 by [DEC-163]** — one behavioural difference now exists:
  depositing (iDEAL, bank transfer, and completing the company's own simulated checkout) is admin
  and trader; a viewer may not.
- **Migration or import from an existing customer-facing identity solution** — there is none
  **[DEC-110]**. No user import, no password migration, no dual run.
- **An external penetration test before go-live** — not budgeted **[DEC-102]**; **[NFR-36]** is amended
  and the residual risk is recorded in §1 rather than dropped.
- SCIM provisioning from customer directories.
- ~~API keys for machine-to-machine customer access (the PVNed endpoint has its own, separate
  scheme).~~ ⚠ **Reversed 2026-08-19 by [DEC-97]** for one surface only: a customer-facing **usage
  API**, company-scoped and usage-only **[F13-R46]**, **[F13-R47]**. Its credential and transport wait
  on **[OQ-95]**. Everything priced stays out **[DEC-81]**, and the PVNed endpoint still has its own
  separate scheme.

## 8. Dependencies

| Depends on | Why |
| --- | --- |
| [Identity provider](../30-integrations/05-identity-provider.md) | Provider selection and configuration |
| [Security](../20-architecture/07-security.md) | Enforcement design |
| [F05 Energy block trading](F05-energy-block-trading.md) | ~~Four-eyes consumes the admin flag, the company mode and the different-admin predicate **[DEC-71]**, **[F13-R41..R44]**; the action inventory lives there~~ *(struck 2026-10-12, [DEC-179])* |
| [F03 Consumption visualisation](F03-consumption-visualisation.md) | The usage API serves the same net-usage data under the same company scope **[DEC-97]**, **[F13-R46]** |
| [API contracts](../20-architecture/05-api-contracts.md) | The usage API surface and its credential, once **[OQ-95]** settles transport |
| [Non-functional requirements](../20-architecture/08-non-functional-requirements.md) | **[NFR-36]** is amended by **[DEC-102]** — no penetration test is budgeted before go-live |

## 9. Open questions

| Ref | Question |
| --- | --- |
| ~~[OQ-03]~~ | ~~Which identity provider?~~ **Closed by [DEC-20]** — Microsoft Entra ID in production, no authentication in the PoC |
| ~~[OQ-04]~~ | ~~Are differentiated roles needed within a customer?~~ **Closed by [DEC-16]** — all accounts of a company are equal. ⚠ **Amended 2026-08-19 by [DEC-71]**: still no differentiated *roles*, but one differentiated *bit* — the admin flag **[F13-R41]**, ~~which exists solely so four-eyes can name an approver and~~ which grants no additional access *(⚠ four-eyes removed 2026-10-12, [DEC-179])* |
| ~~[OQ-85]~~ | ~~What is the four-eyes threshold, and is it one global figure or per customer?~~ **Closed by [DEC-71]** — there is **no threshold**, in euros or megawatts. Four-eyes is a per-company **mode** **[F13-R42]**, so **[DEC-33]**'s threshold table **[F05-R50]** is replaced rather than populated. Recorded here because it is the reason the admin flag exists at all; the action list lives in [F05](F05-energy-block-trading.md) ⚠ **Four-eyes itself was removed 2026-10-12 by [DEC-179].** |
| ~~[OQ-43]~~ | ~~Is MFA mandatory for customer users?~~ **Closed by [DEC-51]** — governed by **Entra tenant policy**, not by the platform. The platform neither enforces nor exempts; it reads `amr` as evidence **[F13-R06]**. Employee MFA remains mandatory **[F13-R05]**. ⚠ **Amended 2026-08-19 by [DEC-92]** — closed on stronger terms: MFA for customer users is **mandatory**. Enforcement stays in Conditional Access on the corporate tenancy **[DEC-66]**, but the platform **verifies the authentication-method claim** and rejects a token without a second factor **[F13-R45]**. Onboarding friction is accepted |
| ~~[OQ-60]~~ | ~~Is an external penetration test budgeted before go-live?~~ **Closed by [DEC-102]** — **no**. ⚠ **[NFR-36]** assumed one and is amended; the residual risk is recorded in §1 with the surface it leaves untested — tenancy isolation **[F13-R17]**, **[F13-R19]**, **[F13-R30]**, the claim mapping **[F13-R32]**, the break-glass credential store **[F13-R33..R40]** and the usage API **[F13-R46]**. Internal review and the deny-by-default rules of §3 test what we thought of; nothing now tests what we did not |
| ~~[OQ-74]~~ | ~~Is there an existing customer-facing identity solution to reuse or migrate from?~~ **Closed by [DEC-110]** — **no**. Greenfield, consistent with **[DEC-56]**, and unaffected by **[DEC-66]**, which confirms an **employee** directory only. No user import, no password migration, no legacy username rule, no dual run |
| ~~[OQ-44]~~ | ~~What is the break-glass procedure if the provider is unavailable?~~ **Closed by [DEC-53]** — a platform-held username and password for **named employee accounts**, disabled by default, second-factored off-provider, alerted, audited and rehearsed **[F13-R33..R40]**. ⚠ Two details the decision leaves to be set before first use: the **time box** on an enabled account **[F13-R34]** and the **function set** a break-glass session may reach **[F13-R38]** |
| ~~[OQ-88]~~ | ~~Entra ID was chosen as the production identity provider, but there is no Microsoft tenancy — which decision moves?~~ **Closed by [DEC-66]** — **neither**. Entra ID uses PeakPower's **existing corporate Microsoft tenancy**; **[DEC-56]** is clarified rather than reversed and means no Azure **subscription, landing zone or naming standard**, with the new subscriptions created **under** that same tenant. Employee identity stays single, so **[DEC-51]** and **[DEC-53]** are unaffected and this feature can be estimated. ⚠ **The residue is a dependency, not a question**: *access* to the tenancy, with a named owner and a date in [Roadmap §2.1](../70-delivery/01-roadmap-and-phasing.md). It is deliberately not registered under an `OQ` number, and **[DEC-67]** makes **[F13-R32]** inherit it |
| ~~[OQ-73]~~ | ~~Does PeakPower run Microsoft 365 or another corporate directory?~~ **Effectively answered by [DEC-20]** and **confirmed by [DEC-66]** — the corporate Microsoft tenancy exists and is the one Entra ID uses |
| ~~[OQ-78]~~ | ~~Are credentials owned by the identity provider, or must the platform hold username and password itself?~~ **Closed by [DEC-29]** — the provider owns them; the platform never stores a customer password. ⚠ **Amended by [DEC-53]**: named employee break-glass accounts are the one bounded exception **[F13-R33]** |
| ~~[OQ-80]~~ | ~~Should a company's accounts be visible to each other in the customer portal?~~ **Closed by [DEC-62]** — yes **[F13-R28]**, **[F01-R21]** |
| **[OQ-89]** | **How long is a break-glass account enabled for, and what function set may a break-glass session reach?** ⏳ **Still open after 2026-08-19** — the round touched neither. **[DEC-53]** and **[DEC-29]** are unchanged, so the time box **[F13-R34]** and the function set **[F13-R38]** are still configuration with no shipped default. Both are needed **before the path is first enabled**, and because **[DEC-53]** makes rehearsal non-negotiable **[F13-R39]**, before the first rehearsal too. ⚠ The analogy [F13-R34] used — "for the same reason as the four-eyes threshold" — lost its referent when **[DEC-71]** replaced **[F05-R50]**; the reasoning did not |
| **[OQ-95]** | **Is customer usage delivered over an API, over file/FTP, or both?** ⏳ **Opened 2026-08-19 by [DEC-97]**, whose source names both transports without choosing. It decides the *credential*, not the scope: a client registration issuing tokens can reuse the `customer_id` scoping in **[F13-R46]**; an FTP account cannot, and would need its own per-company isolation and its own audit trail. **[F13-R46]** and **[F13-R47]** hold either way, so the rule is written and the mechanism waits |
