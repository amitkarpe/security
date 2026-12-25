# 🛡️ Coordinated Security Disclosures

A public **progress tracker** for defensive security findings from an
authorized research program, published under **responsible, coordinated
disclosure**.

> ℹ️ This page tracks *status only*. It contains **no exploit details, no
> reproduction steps, and no raw evidence** — by design.

---

## 🔬 Scope & method

- 🧪 All testing runs in **authorized, local, isolated synthetic labs**. No
  external, LAN, cloud, or third-party live system is ever targeted.
- 🤖 Findings are validated with **AI-agent-assisted analysis and live tests**
  inside those labs, then **independently reviewed** before any report is sent.
- 🔒 Reports go **privately** to the maintainer or the ecosystem's security
  channel **first**. Nothing unverified is presented as confirmed.
- 🙊 Technical detail is published **only after** a finding is public through
  the proper channel (vendor advisory, CVE/GHSA, or fix) — within its embargo.
- ⏳ Embargoes respected: **WordPress.org 60-day**; **Drupal coordinated
  disclosure** (Drupal findings stay fully confidential until their security
  team publishes).

---

## 📊 Program scoreboard

> **As of 2026-12-25 08:30 IST** · snapshot date 25 Dec 2026 · refreshed daily ~09:00 IST.
> Counts are reported **conservatively**: a reply is only an "acknowledgement"
> or "confirmation" if the team or developer actually said so. Unresolved
> items are marked **unverified** rather than guessed. A failed send is **not**
> counted as sent. "Reports sent" is taken straight from the send records —
> one count per report actually emailed, de-duplicated by message ID.

| Metric | 🟦 WordPress plugins | 🔷 Drupal modules |
|---|:--:|:--:|
| Reports sent — total *(verified from send records)* | 44 | 35 bundles / 36 findings |
| Sent today | 0 *(on hold)* | 0 *(on hold)* |
| Dropped at review — not sent | 3 | 8 |
| Failed send — held for retry *(not counted as sent)* | 0 | 1 |
| Queued / approved, awaiting send *(held)* | 14 | 0 |
| **Replies — acknowledged by team** | **0** | **0** |
| **Replies — forwarded to developer by team** | **0** | 0 |
| Replies — directed to "contact developer first", no action | 22 *(verified)* | 0 |
| Replies — report quality disputed | 4 *(verified)* | 0 |
| Replies — could not confirm / no security impact | 2 *(verified)* | 0 |
| **Confirmed / fixed / CVE assigned** | **0** | **0** |

**Program totals: 79 reports sent · 0 acknowledgements · 0 confirmed fixes · 0 CVEs.**

> **Program status (as of 25 Dec 2026):** the program remains on the **owner-directed
> hold** that began 22 Dec 2026 — **no discovery, new sends, or inbox monitoring
> are in progress**. All counts above are **unchanged since the 22 Dec snapshot**
> and carry forward the last verified figures; no count is a guess. The last
> inbox reconciliation found **0 acknowledgements, 0 confirmed fixes, and 0 CVEs**.

> **Routing (under review):** the WordPress disclosure route is **under review**.
> The WordPress.org Plugins Team channel is **stopped** — its replies directed
> the researcher to contact the plugin developer directly first and the team
> took no action. A coordinator (CNA) pilot for a small number of the strongest
> findings is **proposed but not yet confirmed**. The queue is **held**; **no
> sends are in progress**. Drupal reports remain fully confidential and
> unacknowledged.

> **Note (22 Dec 2026):** earlier versions of this page showed higher "sent"
> counts and described replies as "forwarded to developers" / "acknowledged / in
> progress." Those were re-checked against the send records and the teams'
> **actual replies**. "Reports sent" is now counted directly from the send
> records, de-duplicated by message ID (the earlier WordPress figure of 54 was
> higher than the verified number and is corrected to 44). No reply has been
> confirmed as an acknowledgement, a forward-to-developer, or a confirmation.
> The figures above are conservative.

---

## 🗂️ How to read the tiers

| Tier | Meaning | What is shown |
|:----:|---------|----------------|
| 🟢 **A — Public / fixed** | A public advisory, CVE/GHSA, or fix exists | Project · class · status · link to the public advisory/fix |
| 🟡 **B — Acknowledged / in progress** | A maintainer or security team has the report and is acting | Project · status · date — **no technical detail** |
| ⚪ **C — Privately reported** | Reported privately, not yet confirmed/fixed | **Aggregate counts by ecosystem only — no project names** |

---

## 🟢 Tier A — Public / fixed

_None yet._ No finding currently has a public advisory, CVE/GHSA, or published
fix to link to. ✅ This section fills in as disclosures become public.

## 🟡 Tier B — Acknowledged / in progress

_None yet._ **No** WordPress or Drupal finding has been acknowledged or marked
in-progress by a maintainer or security team. The WordPress.org Plugins Team's
replies direct the researcher to contact the plugin developer directly first;
no team action has been recorded on these reports.

## ⚪ Tier C — Privately reported (aggregate)

All findings to date sit here: privately reported and/or in coordinated
disclosure preparation, **details withheld**. Shown as aggregate counts by
ecosystem only — **no project names** — until a maintainer confirms. Drupal
findings remain fully confidential until the Drupal security team publishes.

---

<sub>Defensive security research in isolated labs · coordinated disclosure
only · AI-agent-assisted validation with human review before any report is
sent · refreshed daily as disclosures progress.</sub>
