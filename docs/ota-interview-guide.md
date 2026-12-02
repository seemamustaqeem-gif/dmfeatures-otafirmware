# OTA Firmware Updates — Discovery Interview Guide

**Product context:** Trimble device management console — over-the-air (OTA) firmware updates for new and legacy Trimble equipment  
**Audience for this guide:** Moderators running discovery interviews  
**Interview audiences (adapt in-session):** Fleet/equipment managers · Field technicians/service · IT/security/admins · Dealers/partners · Internal Trimble PMs/support  
**Session length:** 45–60 minutes (core) · +10–15 min if deep role module or artifact walkthrough  
**Research focus:** Current firmware update workflows, pain, constraints, and what “good” looks like in a console-managed OTA experience

---

## 1. Session goals & principles

### Goals
1. Map how firmware updates happen today (who, when, tools, handoffs) for both **new** and **legacy** equipment.
2. Surface failure modes, workarounds, and time/cost/risk impact.
3. Understand constraints that shape OTA design: connectivity, downtime windows, security/compliance, dealer vs customer ownership, mixed fleets.
4. Learn what people need to **see, decide, approve, schedule, monitor, and recover** in a device management console.
5. Capture prioritized jobs-to-be-done and success criteria — not feature wishlists alone.

### Moderator principles
- **One guide, branch by role.** Start shared; deepen with the matching role module. Pull a second module only if the participant truly straddles roles.
- **Workflow first, product second.** Stay in their world (jobsite, shop, NOC, dealership) before Trimble console UI.
- **Concrete over abstract.** Prefer last-time stories: “Walk me through the last firmware update you were involved in.”
- **New vs legacy.** Explicitly compare whenever they mention a device type, fleet mix, or update path.
- **Probe ownership.** Who initiates, who approves, who executes, who is accountable when it fails.
- **Do not pitch.** Note ideas; don’t sell console features. Ask what would change their behavior.
- **Capture artifacts.** Screenshots, tickets, SOPs, and spreadsheets often beat verbal recall — request them as optional homework.

### What “good enough” looks like from one interview
- A clear as-is update journey (happy path + 1–2 failure paths)
- Named tools, people/roles, and decision gates
- 3–5 ranked pains or risks
- Stated must-haves vs nice-to-haves for console OTA
- Notes on new vs legacy differences

---

## 2. Setup / rapport / consent

### Before the call
- [ ] Confirm role, org type (customer / dealer / Trimble internal), region, and primary equipment families if known
- [ ] Note whether they manage **new**, **legacy**, or mixed fleets
- [ ] Have screen-share ready; ask if they can show a tool/ticket later
- [ ] Prep role module(s) to prioritize (see §4)

### Opening (≈3–5 min)
> Thanks for making time. We’re researching how Trimble equipment firmware gets updated today and how a device management console could make over-the-air updates safer and less painful — for both newer devices and older ones still in the field. There are no right answers; we’re here to learn your workflow, not to demo a product.

**Consent / recording**
- Confirm recording (audio/video) or note-taking only; who will see notes; anonymization if promised.
- Confirm OK to discuss process, tools, and (non-secret) operational constraints.
- Offer to skip anything sensitive (customer names, security details, commercial terms).

**Rapport / context (pick 2–3)**
- What does a typical week look like in your role?
- Roughly how many machines/devices are you responsible for (or support)?
- New vs older Trimble gear — what’s the mix you see most?
- When firmware comes up, are you the person who *decides*, *does*, *approves*, or *gets called when it’s broken*?

**Frame the session**
> We’ll start with how updates work today, then dig into what goes wrong and what you’d need from a console. I’ll adapt questions to your role as we go. If something is dealer-only / IT-only / field-only, say so — that’s useful signal.

---

## 3. Core flow (shared questions)

Use for every participant. Keep moving; park role-deep topics for §4.

### 3.1 Scope & landscape (≈5 min)
1. Which Trimble products/platforms or equipment types are in scope for you?
2. Where does firmware update responsibility sit today — customer, dealer, Trimble support, mixed?
3. Do you distinguish **firmware** vs **application/software** vs **config/maps/data** updates? How?
4. Connectivity reality: cellular, Wi‑Fi, USB/local, dealer bench, intermittent jobsites?

**Probes**
- “For devices that *can’t* update over the air today — what do you do instead?”
- “What counts as ‘legacy’ in your world?”

### 3.2 Last-time journey (≈10–12 min) — primary shared exercise
> Walk me through the **last** firmware update you were involved in, start to finish.

Capture on a simple timeline: **Trigger → Plan → Package/source → Schedule → Execute → Verify → Close/communicate**

**Probes (use as needed)**
- What triggered it (advisory, bug, feature, compliance, install, support case)?
- How did you know an update was available / required?
- Who had to say yes before it ran?
- Where did the firmware file/package come from? How did you trust it?
- Was the machine in the field, in the yard, or at a dealer/service bay?
- How long did end-to-end take? How long was the asset unavailable?
- How did you know it succeeded? What did you check?
- Who else needed to be told?

**New vs legacy fork (always ask)**
- Would that path be the same on older equipment? What’s different (tooling, risk, downtime, who does it)?

### 3.3 Scale, cadence & planning (≈5 min)
5. How often do updates happen (per device / per fleet / per season)?
6. Do you batch updates, stage by site/crew, or do one-offs?
7. How do you pick **when** (maintenance windows, weather, shift change, between jobs)?
8. What would make you delay or refuse an update?

### 3.4 Pain, risk & workarounds (≈8 min)
9. What’s the hardest or most stressful part of firmware updates?
10. Tell me about a time an update failed, bricked, rolled back, or left a machine half-updated.
11. What workarounds or tribal knowledge do people rely on?
12. Where do tickets / Slack / dealer calls / spreadsheets fill gaps?

**Impact probes**
- Time lost (labor, travel, machine downtime)
- Safety, compliance, warranty, or customer SLA risk
- Who gets blamed or called at 2 a.m.?

### 3.5 Ideal console OTA (≈5–7 min) — still shared, light
13. If updates were managed in a device management console, what would you need to **see** on day one?
14. What decisions should a human still make vs what can be automatic?
15. What would make you trust an OTA enough to run it without being physically at the machine?
16. Non‑negotiables for legacy devices still in the fleet?

**Avoid:** diving into UI chrome. Stay on jobs, permissions, visibility, and recovery.

### 3.6 Transition to role module
> Based on your role, I want to go deeper on [fleet planning / field execution / IT & security / dealer operations / internal Trimble support]. OK if we spend the next ~10 minutes there?

---

## 4. Role-specific workflow modules

**How to use:** Run **one primary module** (~8–12 min). Add a second only if they clearly own that workflow too. Each module: workflow questions → probes → console implications.

### Module A — Fleet / equipment managers

**Focus:** Planning, downtime, fleet readiness, who authorizes.

**Workflow**
- How do you track which assets are on which firmware version today?
- How do you decide *which* machines get an update and *in what order*?
- How do updates interact with utilization, rentals, project schedules, or peak season?
- Who can approve fleet-wide vs single-asset updates?
- How do you communicate planned downtime to ops/crews/customers?

**Probes**
- “Show me (or describe) the report/spreadsheet you trust for version status.”
- “What % of the fleet can you *not* update the ‘standard’ way?”
- “If two sites need the same fix, how do you sequence?”
- “What does ‘update complete’ mean for you as a manager — version string, smoke test, crew sign-off?”

**Console implications to listen for**
- Fleet inventory & version drift visibility
- Scheduling / maintenance windows
- Approval workflows & audit trail
- Rollout waves, holdouts, exclusions (esp. legacy)
- Downtime and status reporting to non-technical stakeholders

---

### Module B — Field technicians / service

**Focus:** On-machine execution, tools, recovery, jobsites.

**Workflow**
- When you’re assigned a firmware update, what do you actually bring/do on site?
- What tools/cables/apps/portals do you use today (including non-Trimble)?
- How do you prep the machine (power, ignition, implement state, network)?
- What do you do when connectivity drops mid-update?
- How do you recover from a failed or interrupted update?
- How do you document what you did for the customer or dealer?

**Probes**
- “What’s different updating in a shop vs on a dusty/remote jobsite?”
- “Walk me through the last time you had to fall back to USB/local or a dealer bench.”
- “What warnings or symptoms tell you *not* to start?”
- “If OTA started from a console while you’re on site, what would you need on your phone/laptop?”

**Console implications to listen for**
- Tech-facing job queue / device status
- Pre-flight checks & readiness signals
- Progress, logs, and clear failure reasons
- Safe retry / rollback guidance
- Offline / poor-connectivity behaviors
- Handoff between remote OTA and on-site intervention

---

### Module C — IT / security / admins

**Focus:** Access, identity, policy, compliance, network, audit.

**Workflow**
- Who is allowed to trigger or approve firmware updates in your org?
- How do identities and roles work today (SSO, local accounts, dealer access)?
- What security or compliance reviews apply to firmware sources and update channels?
- Network constraints: proxies, allowlists, private APNs, air-gapped sites?
- What audit evidence do you need (who/what/when/which hash/version/outcome)?
- How do you handle third parties (dealers, Trimble support) touching devices?

**Probes**
- “What’s your threat model for a bad or tampered firmware package?”
- “Would you allow unattended OTA? Under what policy?”
- “Any segregation between production fleet control and sandbox/test devices?”
- “What would block adopting console-based OTA even if ops loved it?”

**Console implications to listen for**
- RBAC / approvals / segregation of duties
- Signed packages, provenance, integrity verification
- Network & egress requirements
- Immutable audit logs / export for compliance
- Break-glass and support access patterns
- Retention and change-management hooks

---

### Module D — Dealers / partners

**Focus:** Multi-customer support, entitlements, service revenue, remote vs on-site.

**Workflow**
- For a typical customer, who owns firmware updates — you or them?
- How do you learn a customer’s fleet needs an update?
- What’s the path for remote support vs truck roll vs “customer self-serve”?
- How do entitlements, warranties, or service contracts change what you’re allowed to do?
- How do you juggle many customers’ fleets and versions?
- Where does Trimble support hand off to you, and vice versa?

**Probes**
- “Describe a multi-customer week during a critical advisory.”
- “What do customers expect you to handle that they won’t touch?”
- “What’s painful about legacy equipment from a dealer tooling perspective?”
- “If customers could OTA themselves from a console, what would you still need visibility into?”

**Console implications to listen for**
- Partner tenancy / customer switching
- Delegated admin & scoped access
- Service case linkage / remote session + OTA
- Entitlement-aware actions
- Bulk ops across a customer’s fleet (not across customers by accident)
- Branding/comms for customer-facing status

---

### Module E — Internal Trimble PMs / support

**Focus:** Advisories, escalations, release readiness, cross-product reality.

**Workflow**
- How do firmware releases/advisories get communicated internally and to the field?
- What does support see when a customer/dealer is stuck mid-update?
- Which products/platforms are furthest ahead or behind on OTA-capable updates?
- Where do console, product teams, and field support disagree about ownership?
- What tickets or war-room patterns repeat every major firmware push?
- What legacy constraints keep getting deferred — and what breaks because of that?

**Probes**
- “What’s the #1 reason OTA isn’t used even when it’s technically possible?”
- “Which metrics would tell you console OTA is working (success rate, time-to-remediate, repeat contacts)?”
- “Where do new-product assumptions fail on older devices still supported?”
- “What would you need in the console to deflect or resolve L1/L2 faster?”

**Console implications to listen for**
- Support-readable device/update timeline
- Release/advisory linkage to eligible devices
- Cross-product consistency of status semantics
- Escalation tools (logs, package IDs, last error)
- Feature flags / staged rollouts coordinated with support
- Explicit legacy support matrix in-product

---

### Cross-role cheat sheet (quick branch)

| If they say… | Go to |
|---|---|
| Version drift, scheduling, downtime cost | Module A |
| Cables, jobsite, failed flash, “I was there” | Module B |
| SSO, audit, allowlists, policy | Module C |
| Multiple customers, truck rolls, entitlements | Module D |
| Advisories, escalations, product gaps | Module E |
| “Dealer does it for us” | Core ownership + Module D (and/or A) |
| “Only on new gear” | Core new-vs-legacy + whichever role module |

---

## 5. Closing & prioritization (≈5–7 min)

### Prioritization (force tradeoffs)
17. Of everything we discussed, what are your **top 3** problems to solve first?
18. If we could only ship one console OTA capability in the first release, what should it be — and what’s explicitly later?
19. What would make you say “this is trustworthy enough to use on production machines”?
20. What would make you refuse to use it?

### Success criteria
21. Six months after a good OTA console experience, what is measurably better for you? (time, downtime, tickets, travel, confidence, compliance…)

### Open / logistics
22. Who else should we interview (role + why)?
23. OK to follow up on one clarifying email?
24. Any topic we skipped that matters for firmware updates?

### Thank-you close
> This was hugely helpful — especially [mirror 1–2 specifics]. We’ll use this to shape how OTA works in the device management console for both newer and older equipment. Thank you.

---

## 6. Optional homework / artifacts to request

Ask at the end or in a follow-up email. Make it optional and low-burden; redact customer PII as needed.

| Artifact | Why it helps |
|---|---|
| Screenshot or export of current version inventory / fleet list | Ground-truth of drift & naming |
| Redacted ticket or case of a failed/painful update | Failure taxonomy |
| SOP / checklist techs use on site | Pre-flight & verification steps |
| Advisory / release email that triggered a campaign | Trigger & comms patterns |
| Spreadsheet or tool used to plan rollout waves | Scheduling mental model |
| Photo of update tooling (bench, laptop, cable kit) | Legacy vs modern path |
| Policy snippet (who can approve / change windows) | IT constraints |
| Example “done” verification (version screen, test steps) | Success definition |

**Light homework prompt (email-ready)**
> If you’re willing, any one of these would help us design better: (1) a redacted screenshot of how you track firmware versions, (2) a checklist or ticket from a recent update, or (3) a short note on how legacy equipment is updated differently from newer gear. No need for anything confidential.

---

## Appendix A — Moderator run-of-show (60 min)

| Min | Block |
|---|---|
| 0–5 | Setup, consent, rapport |
| 5–10 | Landscape & ownership (3.1) |
| 10–22 | Last-time journey + new/legacy (3.2) |
| 22–30 | Cadence, pain, failures (3.3–3.4) |
| 30–37 | Ideal console constraints (3.5) |
| 37–50 | Primary role module (A–E) |
| 50–58 | Prioritization & success (5) |
| 58–60 | Homework ask + thank you |

*If only 45 min:* shorten 3.3 and ideal console; keep journey + pain + one role module + top-3 prioritization.

---

## Appendix B — Note-taking scaffold (copy per interview)

```
Participant / role / org type:
Fleet mix (new / legacy / both):
Primary module used:

Journey trigger → … → verify:
Tools named:
Owners (decide / do / approve / accountable):
New vs legacy deltas:
Top pains (ranked):
Trust / non-negotiables:
Console must-haves vs later:
Artifacts promised:
Follow-ups / other interviewees:
```

---

## Appendix C — Phrases that unlock detail

- “Walk me through the last time…”
- “What happened next?”
- “Who else touched that step?”
- “What would have to be true to do that remotely?”
- “How is that different on older equipment?”
- “What do you do when that fails?”
- “If you couldn’t travel, what’s the backup path?”
- “What do you wish you’d known before starting?”
