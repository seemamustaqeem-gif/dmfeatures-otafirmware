# OTA Needs Synthesis — External Research

**Scope:** Read-only synthesis of Trimble OTA discovery materials in Google Drive **External Research** (`1uoXkyxsdzcEqTvZSTWRlo0qvcGD4Zz_B`) and parent-folder notes that sit beside it, cross-checked against [User Feedback List](https://docs.google.com/spreadsheets/d/1S62Vk4F16a1aYxlMacp6KUxRC9RJYqGyvUgI0aKs6GE/edit) and [Internal synthesis](/cursor/stores/self/docs/ota-needs-synthesis-internal.md).  
**Not in scope:** Writing to Drive; inventing needs beyond interview evidence; overwriting the internal synthesis.  
**Research set date basis:** Eliot Sinclair **2026-10-22**; NV5 / Duncan Parnell **2026-09-28**; Device 360 VoC emails **Nov 2026**; Solli & Hoff **2026-12-01**.  
**Method:** Gemini meeting notes + transcripts where present; emailed VoC replies treated as evidence; planning docs used only as context, not as validated needs.  
**Growing interview set:** Numbered interview slots (`E1`, `E2*`, …) and an evidence index support append-only updates. Leave prior `#` citations intact when adding new rows.

---

## 1. Interview coverage

| # | Interviewee(s) | Org / role lens | Date | Session type | Counted? |
| --- | --- | --- | --- | --- | --- |
| E1 | Darren Hocken (Director); Rory Turner (surveyor ≈90% / equipment steward ≈10%) | Eliot Sinclair — NZ multi-office survey firm | 2026-10-22 | On-site Trimble visit: fleet, FW/software, maintenance | **Yes** — primary end-customer OTA/equipment session |
| E2* | Collins Tech Director (via Geoffrey Kirk email FYI) | Collins — Earthworks / machine-control theft & device history | 2026-10-27 | Forwarded customer pain (CTCT) | **Adjacent only** — asset/history, not FW OTA interview |
| E3 | Stian Øvrebø | Solli & Hoff — Norwegian survey / scanning / monitoring (~20–25 instruments, ~22 crews) | 2026-12-01 | Device management VoC interview (Gemini notes + transcript) | **Yes** — primary European survey end-customer |
| E4 | Neil Robicheau (Duncan Parnell enterprise consultant) speaking for **NV5** enterprise asset needs | NV5 via Duncan Parnell — US enterprise / multi-brand survey fleets | 2026-09-28 | Asset management / Admin Console / FW control session (Gemini notes + transcript) | **Yes** — primary enterprise asset + OTA-control session (sheet labels “Emailed Feedback”) |
| E5* | Flatiron Dragados VoC emails (Dan Smith; Jody D Leggitt; Scott Threet; Joe Reyna; Shaun Carman) | Flatiron Dragados — US construction survey / WorksManager | ~2026-11 | Device 360 / WorksManager emailed VoC | **Adjacent** — device health / FW status + fleet roles; mostly WorksManager |
| E6* | Jesse Hansel / FD Corp VoC email | FD Corp — construction survey / WorksManager | ~2026-11 | Device 360 emailed VoC | **Adjacent** — roles, design version on device; not FW OTA interview |
| E7* | Kiewit VoC notes (speaker unnamed; Scott Bridges RSM CCFS pointer) | Kiewit — construction / Siteworks + Access | ~2026-11 | Device 360 VoC notes | **Adjacent** — permissions, nicknames, Access-in-fleet; FW push control not deep |

\*Adjacent rows are not counted toward primary OTA interview totals.

**Planning / non-interview artifacts (not counted):** [Eliot Sinclair Plan](https://docs.google.com/document/d/1Wa0A4GN6-jLGkru-wFjv6a2_hlcY-0Q-MfQFb1X3VAU/edit); [Customer Admin (External) - Interview Plan](https://docs.google.com/document/d/1yI8_jLIRb1hcELOsYMJsM4RhUT2qOW1oCUty7LuLJ1Y/edit); [Solli & Hoff interview guide](https://docs.google.com/document/d/1FXI3m-0A3noz4-HMPlA97y1NoFTrSlDETjkUb8IYGGY/edit); [Device 360 VoC synthesis](https://docs.google.com/document/d/1ZBl4d0O4ZHmiwi1MCyL8NpYPEaJ4dsi0lDIE35M1Sf8/edit) (rollup of E5*–E7*).

**Primary external OTA interview count:** **3 sessions** (E1, E3, E4), covering **NZ survey**, **Norwegian survey**, and **US enterprise (dealer-proxied NV5)**.  
**Still open on User Feedback List:** Bob Epstein (Hunsaker); Pascal Stickel / CORS Alloy–Silk customer; Korec rental fleet; Judy Rodda / Mike Denham (University of Otago — visit photos only in Drive); **Seiler** marked “Emailed Feedback” on the sheet but **no Seiler feedback artifact found** in this Drive tree.

**Append protocol:** Add `E8`… rows; extend personas/JTBDs/pains only with citations; bump headline needs only when evidence warrants.

---

## 2. Personas / roles (evidence-backed)

| Persona | Who (evidence) | OTA-relevant jobs |
| --- | --- | --- |
| **Survey director / purchaser–retirer** | Darren Hocken (E1) | Decide purchases/retirements/trade-ins; high-level equipment view; warranty/calibration philosophy |
| **Field surveyor–equipment steward** | Rory Turner (E1); Stian Øvrebø (E3, with a colleague) | Maintain register; perform TIM / web-UI updates; keep kits ready; coordinate dealer service |
| **Regional surveyor / crew** | Described by E1; dedicated crew packages at E3 | Use assigned kits; sync jobs; rarely self-drive FW unless prompted |
| **Customer IT (constraint)** | Eliot Sinclair IT (E1) | Leave controllers largely unrestricted / guest-network only |
| **Enterprise asset / replacement planner** | Neil Robicheau for NV5 (E4) | Cross-region inventory, depreciation/replacement waves, multi-brand lists, FW control policy |
| **Construction survey / WorksManager admin (adjacent)** | Flatiron / FD / Kiewit (E5*–E7*) | Device lists, roles, remote support/updates, design version on device |
| **Construction MC equipment owner (adjacent)** | Collins Tech Director (E2*) | Reconstruct last-connected devices after theft |

---

## 3. Headline needs (external interview set)

Needs are user outcomes grounded in **E1, E3, E4** (and noted adjacent rows) — **not** committed product requirements.

1. **Authoritative fleet view of firmware, software, service, and licenses** — Central portal that shows what is on each instrument, what is newer, service papers / certificates, and license/lease state. Eliot wants Connect-like FW/SW awareness; Stian compares Trimble unfavorably to Leica’s portal and wants FW + release-change detail; NV5 needs inventory that includes **legacy** units for replacement planning. *(E1; E3; E4)*
2. **Customer-controlled firmware updates with field-visible prompts — not silent auto-push** — NV5: portal-triggered updates are valuable, but office-initiated automation must not interrupt field work; controller should surface “update available” with battery/time estimates; customers (not only distributors) should own the decision. Stian: cellular-connected fleet makes remote updates feasible, but mismatched office vs field FW already caused delays. *(E4; E3; aligns with internal admin-control theme)*
3. **Cable-free / low-friction update path for receivers** — Rory: TIM FW updates hurt because of unusual COSI/receiver cables; want Installation Manager (or equivalent) without that cable dance. *(E1)*
4. **Warranty-, lease-, and lifecycle-aware update practice** — Under-warranty / younger gear kept current; older/out-of-warranty often left; Net9s rarely updated; Stian’s 5-year leases drive replacement cycles; NV5 plans multi-year controller/GNSS replacement waves from inventory truth. *(E1; E3; E4)*
5. **Staged, compatibility-safe software rollout (office first)** — Soft hold on Access; TBC before controllers; keep office↔field versions coherent. *(E1)*
6. **Asset register that replaces spreadsheet archaeology (and includes legacy / multi-brand)** — Eliot’s register and Sinclair dashboard; Stian’s serial/assignment/lease spreadsheet; NV5’s hundreds of assets across Excel + Deltek/SharePoint. Legacy TSC3 / third-party gear must still appear somehow. *(E1; E3; E4)*
7. **Know where gear is; optional theft / lock / geofence as value-add** — Mild location interest at Eliot; remote monitoring theft at Solli & Hoff; severe rover/base theft in Florida for NV5; tracking + lockout framed as basic-tier justification for expensive GNSS. Collins reinforces last-connected device history. *(E1; E3; E4; E2*)*
8. **Device health + firmware status for proactive field support (adjacent construction VoC)** — Joe Reyna (Flatiron): battery, storage, **firmware status**, connectivity, stale sync, with notifications. Kiewit: field technician role that can remote-support / update without import/export. *(E5*; E7*)*

**Note on remote OTA push:** E1 still did not deeply answer campaign scheduling / fail-safe prompts. **E3 and E4 now strengthen external validation** of admin/customer control, field notification, and (for E3) cellular reachability — while E4 explicitly rejects unsupervised auto-update.

---

## 4. Jobs-to-be-done

| JTBD | Evidence signal | Interview |
| --- | --- | --- |
| **When** new gear arrives from the dealer, **I want to** assign asset ID, serial, location/status, and configure Access styles/contacts, **so** it enters the booking pool correctly. | Asset ID + serial register; Access survey styles | E1 |
| **When** I maintain under-warranty receivers/controllers, **I want to** check TIM every ~12–18 months and update to latest allowable, **so** gear stays current without constant hunting. | Annual–18 mo TIM cadence; warranty gate | E1 |
| **When** a new Access/TBC release appears, **I want to** wait briefly, update TBC first, then controllers company-wide, **so** office↔field workflows don’t break. | Explicit TBC-before-Access sequence | E1 |
| **When** I run a small cellular-connected survey fleet, **I want** a portal that shows FW versions and available updates with change detail, **so** I stop relying on webinars/announcements and Leica-like competitor portals. | Central portal wish; Leica comparison | E3 |
| **When** office and field firmware diverge, **I want** coordinated updates, **so** crews are not delayed by version mismatch. | Prior mismatch → field delay; cellular makes remote updates feasible | E3 |
| **When** I plan enterprise replacements, **I want** one inventory of legacy + new assets with FW/location/health signals, **so** directors can fund multi-year controller/GNSS waves. | 360–500+ unit scale; replacement emails | E4 |
| **When** FW can be triggered from a portal, **I want** field prompts + battery/time estimates and no mid-job auto install, **so** crews are not interrupted. | Controller pop-up analogy to Windows Update; reject silent auto | E4 |
| **When** kit is stolen or swapped on a machine (MC adjacent), **I want** last-connected device history / lockout options, **so** I can identify serials or neutralize resale. | Collins history; NV5 theft; Solli remote-monitoring theft | E2*; E4; E3 |
| **When** I manage WorksManager devices (adjacent), **I want** nicknames/tags, company-wide roles, and design/FW status on the device, **so** crews and admins act on the right kit. | Dorothy/Tin Man nicknames; job roles; firmware status ask | E5*–E7* |

---

## 5. Pains

- **TIM cable logistics** for receiver FW (COSI / non-standard cables). *(E1)*
- **Release discovery gap** — webinars/announcements or periodic TIM; out-of-warranty gear “just stays where it is.” *(E1; E3)*
- **Incomplete FW tracking** in customer registers / spreadsheets. *(E1; E3; E4)*
- **Spreadsheet scale / multi-office or multi-region drift** — Eliot loans; NV5 regional directors; Stian service-paper extraction vs Leica. *(E1; E3; E4)*
- **Office vs field FW mismatch** causing field delays. *(E3)*
- **Legacy exclusion** from Admin Console / subscription-centric views (TSC3, third-party). *(E4)*
- **Theft exposure** for rovers/bases (US) and unattended monitoring kits (NO). *(E4; E3; E2*)*
- **WorksManager-adjacent:** coarse Admin/User roles; missing nicknames; design version drift; TBC→Connect pain. *(E5*–E7*)*
- **Seiler emailed feedback** listed on the sheet but **missing from Drive** — coverage gap.

---

## 6. Workflows — as practiced

### E1 — Survey GNSS / total station / controller
1. Learn about updates by periodically opening **Trimble Installation Manager** (~yearly / 18 months).  
2. Prefer updating under-warranty / mid-life gear; leave older out-of-warranty FW alone.  
3. Physical touch: TIM + **cables** for receivers; controllers via TIM/software after TBC.  
4. Access policy: soft hold → **TBC** → HQ controllers → selective regional updates.  
5. Track assets in spreadsheet → migrating to in-house booking+register dashboard.

### E1 — Customer CORS (Net9)
1. Plug base into network → **web UI** update.  
2. Cadence: effectively **never** for non-warranty bases in this interview.

### E3 — Solli & Hoff
1. Track ~20–25 instruments (plus leases, assignments, service) in a detailed spreadsheet.  
2. Coordinate maintenance/updates with the distributor; watch webinars/announcements for FW news.  
3. All devices have cellular (GNSS corrections / server) → remote updates viewed as feasible.  
4. Desire: centralized portal for HW status, FW updates, service history, licenses; employee booking view with pricing restricted to management.  
5. Theft rare except remote monitoring sites; interested in tracking / future remote lock (product-side mention).

### E4 — NV5 via Duncan Parnell
1. Enterprise inventory lives in fragmented spreadsheets / office systems; dealer helps build replacement plans.  
2. Admin Console / subscription views help for newer devices but omit much legacy.  
3. Desired: portal FW visibility + customer-controlled update trigger with **on-controller notification** and anti-interrupt controls.  
4. Location: last-known / last powered-on is enough; theft protection / geofence / lockout valued as bundled basics.

### Connectivity context
- E1: ~90–95% cell + Starlink kits for remote work.  
- E3: cellular on all devices → OTA-reachable small fleet.  
- E4: enterprise fleets; connected-device story stronger for new gear than legacy.

---

## 7. Trust / safety / consent

| Theme | What people said (external) |
| --- | --- |
| **Who updates** | E1: equipment steward. E3: firm + distributor collaboration. E4: **customer** should control; distributors should not be the only path. |
| **When / how often** | E1: conservative yearly–18 mo. E3: service-driven + portal visibility. E4: valuable for new gear; never silent mid-job. |
| **Field notification** | E4: controller pop-up with battery / completion-time cues. |
| **Warranty / lease as gate** | E1 warranty; E3 five-year leases; E4 multi-year replacement planning. |
| **OTA fail-safe** | Still thin on abort/rollback specifics; E4 stresses prevent-interrupt controls more than recovery steps. |
| **Theft / identity** | E1 mild; E3 remote-monitoring; E4 severe regional theft; E2* connection history. |
| **Privacy** | E3: do not expose employee locations universally (EU privacy). |

---

## 8. Console implications (evidence → design tensions)

1. **Fleet inventory with FW/SW (+ service/license) as first-class and truthful** — reinforced by E1, E3, E4.  
2. **Include legacy / multi-brand somehow** — even if properties are sparse — or enterprise buyers will keep Excel. *(E4)*  
3. **Campaign / trigger model with field consent UI** — customer selects/triggers; device prompts; no silent auto. *(E4; E3 feasibility)*  
4. **Update path must still respect cable/bench reality** for non-connected receivers. *(E1)*  
5. **Warranty / lease / entitlement beside “update available.”** *(E1; E3; E4)*  
6. **Location + theft features sit in the same gravity well as OTA** for enterprise and monitoring fleets — package carefully vs EU privacy. *(E3; E4)*  
7. **Roles finer than Admin/User** for construction Device 360 (adjacent) — field tech can update/support without data import/export. *(E7*; E5*)*  
8. **Nicknames / tags / filterable identifiers** — survey and construction both live by human names for kits. *(E1; E7*)*  
9. **Device health row should expose firmware status** alongside battery/sync. *(E5*)*

---

## 9. Open questions

1. Paying console user for survey firms: steward, director, or dealer — and does Norway (E3) differ from NZ (E1)?  
2. For E3, who should approve an OTA push day-to-day once the portal exists (Stian vs distributor)?  
3. Fail-safe / half-updated recovery still under-specified externally.  
4. How to show **legacy** devices without promising false OTA eligibility.  
5. Seiler “Emailed Feedback” artifact location — missing from this Drive tree.  
6. Remaining bookings: Hunsaker, CORS Alloy customer (Pascal Stickel), Korec, University of Otago interview (photos only so far).  
7. Should Device 360 construction VoC (E5*–E7*) stay adjacent, or merge into a shared Device Management needs doc?

---

## 10. Evidence index

| Artifact | Drive ID | Link | Role in synthesis |
| --- | --- | --- | --- |
| External Research folder | `1uoXkyxsdzcEqTvZSTWRlo0qvcGD4Zz_B` | [Folder](https://drive.google.com/drive/folders/1uoXkyxsdzcEqTvZSTWRlo0qvcGD4Zz_B) | Root folder |
| Transcripts subfolder | `1Sqm-KU2wuLOJQ7Fd79JV6poLQ4ry3Kkv` | [Folder](https://drive.google.com/drive/folders/1Sqm-KU2wuLOJQ7Fd79JV6poLQ4ry3Kkv) | NV5 + Collins |
| User Feedback List | `1S62Vk4F16a1aYxlMacp6KUxRC9RJYqGyvUgI0aKs6GE` | [Sheet](https://docs.google.com/spreadsheets/d/1S62Vk4F16a1aYxlMacp6KUxRC9RJYqGyvUgI0aKs6GE/edit) | Booking / coverage |
| Eliot Sinclair Gemini notes (+ transcript) | `196s7G_G-wuN4-nFxMYyHvXaIZXuzuEJDocPJjhXtmYk` | [Doc](https://docs.google.com/document/d/196s7G_G-wuN4-nFxMYyHvXaIZXuzuEJDocPJjhXtmYk/edit) | **E1** |
| Collins_theft user story | `1SyGaumjhWE_taXZWDOeoR56UgWKEUiZ_fTQZH6uk1is` | [Doc](https://docs.google.com/document/d/1SyGaumjhWE_taXZWDOeoR56UgWKEUiZ_fTQZH6uk1is/edit) | E2* |
| NV5 asset management Gemini notes (+ transcript) | `1-9HsYbwe9HAWjniP27NhHL1MxnvEtJfPqamMHuj-FQg` | [Doc](https://docs.google.com/document/d/1-9HsYbwe9HAWjniP27NhHL1MxnvEtJfPqamMHuj-FQg/edit) | **E4** |
| Stian — Solli & Hoff notes (+ transcript) | `1VN971OFbHceYg70IwHgb3g3-bmXUUaqZxr9lwZEDggE` | [Doc](https://docs.google.com/document/d/1VN971OFbHceYg70IwHgb3g3-bmXUUaqZxr9lwZEDggE/edit) | **E3** |
| Solli & Hoff interview guide | `1FXI3m-0A3noz4-HMPlA97y1NoFTrSlDETjkUb8IYGGY` | [Doc](https://docs.google.com/document/d/1FXI3m-0A3noz4-HMPlA97y1NoFTrSlDETjkUb8IYGGY/edit) | Planning only |
| Device 360 VoC synthesis | `1ZBl4d0O4ZHmiwi1MCyL8NpYPEaJ4dsi0lDIE35M1Sf8` | [Doc](https://docs.google.com/document/d/1ZBl4d0O4ZHmiwi1MCyL8NpYPEaJ4dsi0lDIE35M1Sf8/edit) | Rollup E5*–E7* |
| Device 360 VoC traceability | `14kTzE7DbhgET_r4wPa1nnxVU74NPFjNO-h5MaffKJ4A` | [Sheet](https://docs.google.com/spreadsheets/d/14kTzE7DbhgET_r4wPa1nnxVU74NPFjNO-h5MaffKJ4A/edit) | Statement log |
| Dan Smith / Flatiron feedback | `1Mzew5VcITOy6hQ52Xlh0CTxHDLPcNjvSCL0gGTk5P0M` | [Doc](https://docs.google.com/document/d/1Mzew5VcITOy6hQ52Xlh0CTxHDLPcNjvSCL0gGTk5P0M/edit) | E5* |
| Jesse Hansel — SAM CCFS (incl. Joe Reyna / Shaun Carman) | `1hSf8JstaEFfwdWEhpw_uqLHKeQkBVmB6QlbXpyQAnx4` | [Doc](https://docs.google.com/document/d/1hSf8JstaEFfwdWEhpw_uqLHKeQkBVmB6QlbXpyQAnx4/edit) | E5* / E6* |
| Feedback from FD corp | `17kltKgTaMDdB2MUJrixGGJlCF-Y7a1dHpQBwZxi5ajI` | [Doc](https://docs.google.com/document/d/17kltKgTaMDdB2MUJrixGGJlCF-Y7a1dHpQBwZxi5ajI/edit) | E6* |
| Kiewit VoC feedback | `118Mb31_bZ6X10nLiqNimKvTlBRbqL5kPvvlEhkl7E5M` | [Doc](https://docs.google.com/document/d/118Mb31_bZ6X10nLiqNimKvTlBRbqL5kPvvlEhkl7E5M/edit) | E7* |
| Scott Bridges — RSM CCFS | `1FKG-us0p25lG0h62XiTYupZuQKy_6zjQNwiIVhBAS4c` | [Doc](https://docs.google.com/document/d/1FKG-us0p25lG0h62XiTYupZuQKy_6zjQNwiIVhBAS4c/edit) | E7* pointer |
| VoC Quotes — Quick Look | `1VFM8JGCMXg6Oi62FZBOZ-V2gl52YdmMghvy_sA4ZU9o` | [Doc](https://docs.google.com/document/d/1VFM8JGCMXg6Oi62FZBOZ-V2gl52YdmMghvy_sA4ZU9o/edit) | Quote board (E1/E2*/NV5) |
| Customer Admin interview plan | `1yI8_jLIRb1hcELOsYMJsM4RhUT2qOW1oCUty7LuLJ1Y` | [Doc](https://docs.google.com/document/d/1yI8_jLIRb1hcELOsYMJsM4RhUT2qOW1oCUty7LuLJ1Y/edit) | Intent only |
| Eliot Sinclair Plan | `1Wa0A4GN6-jLGkru-wFjv6a2_hlcY-0Q-MfQFb1X3VAU` | [Doc](https://docs.google.com/document/d/1Wa0A4GN6-jLGkru-wFjv6a2_hlcY-0Q-MfQFb1X3VAU/edit) | Intent only |

Parent shared drive (context only): `1j-b-KDBjL7DMFeOUaMPEimv6qaTfiH1p`.

---

## 11. Assumptions & gaps

**Assumptions (provisional)**  
- Gemini notes + transcripts are directionally accurate.  
- Neil speaks as Duncan Parnell enterprise consultant **about NV5** requirements; treat as strong enterprise signal, not a direct NV5 employee interview.  
- Stian Øvrebø is the Solli & Hoff contact (`stian@solli-hoff.no`).  
- Device 360 VoC emails are construction/WorksManager-first; only OTA-relevant slices are folded above.  
- Planning-doc questions not discussed remain **gaps**, not rejections.

**Gaps**  
- Seiler emailed feedback not present in this Drive tree.  
- University of Otago folder has photos only (no notes/transcript).  
- No Alloy/Silk CORS end-customer interview yet (Pascal Stickel on sheet).  
- Abort/rollback fail-safe still thin externally.  
- Agriculture / machine-control FW workflows still thin (Collins is theft/history only).

**Synthesis boundary:** Discovery signals from a growing external interview set. Prefer merging with [internal synthesis](/cursor/stores/self/docs/ota-needs-synthesis-internal.md) before treating any need as cross-validated backlog.

---

## 12. Relation to internal synthesis

| Topic | Internal (dealers / Trimble PM) | External (E1 + E3 + E4) | Read-across |
| --- | --- | --- | --- |
| End-customer equipment manager | Mostly proxied historically | **Direct** NZ + Norway; US enterprise via dealer consultant | Gap closed for survey steward; enterprise scale added |
| Admin-controlled OTA / no mid-job auto-update | Strong dealer/CORS theme | **E4 validates**; E3 finds remote updates feasible | External now **supports** internal control headline |
| Fleet FW visibility | Strong | Strong across E1/E3/E4 | **Aligned** |
| TIM / cable / offline paths | Hire fleets, USB bridge | E1 cable pain remains | Still required for non-cellular receivers |
| Staging / hold | Dealer 1–2 weeks; CORS pilot | E1 soft hold; E4 anti-auto | **Aligned** |
| Legacy inclusion | Mixed | E4 insists legacy must appear | Raises console design tension |
| Theft / location | Thin / Sentinel-adjacent | E3/E4 stronger | External adds packaging signal |
| Construction Device 360 VoC | — | Adjacent E5*–E7* | Roles, nicknames, device health/FW status |

**Bottom line:** External Research now **anchors three primary sessions** (Eliot Sinclair, Solli & Hoff, NV5/Duncan Parnell) plus construction Device 360 emailed VoC. Visibility + low-friction update + conservative cadence remain central, and **customer-controlled remote update with field notification** is now externally evidenced (especially E4), while fail-safe detail and Seiler/CORS gaps remain open.
