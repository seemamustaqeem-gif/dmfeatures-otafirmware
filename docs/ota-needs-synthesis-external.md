# OTA Needs Synthesis — External Research

**Scope:** Read-only synthesis of Trimble OTA discovery materials in Google Drive **External Research** (`1uoXkyxsdzcEqTvZSTWRlo0qvcGD4Zz_B`), cross-checked against [User Interview List](https://docs.google.com/spreadsheets/d/1S62Vk4F16a1aYxlMacp6KUxRC9RJYqGyvUgI0aKs6GE/edit) and [Internal synthesis](/cursor/stores/self/docs/ota-needs-synthesis-internal.md).  
**Not in scope:** Writing to Drive; inventing needs beyond interview evidence; overwriting the internal synthesis.  
**Research set date basis:** Eliot Sinclair site visit **2026-10-22**; adjacent FYI note dated **2026-10-27**.  
**Method:** Gemini meeting notes + full transcript for Eliot Sinclair; planning docs used only as context (what was intended to be asked), not as validated needs.  
**Growing interview set:** This folder will grow. Structure below uses numbered interview slots and an evidence index so later external sessions can be **appended** without rewriting prior findings. Mark new rows/sections with interview `#` and date.

---

## 1. Interview coverage

| # | Interviewee(s) | Org / role lens | Date | Session type | Counted? |
| --- | --- | --- | --- | --- | --- |
| E1 | Darren Hocken (Director); Rory Turner (surveyor ≈90% / equipment steward ≈10%) | Eliot Sinclair — NZ multi-office survey firm | 2026-10-22 | On-site Trimble visit: fleet, FW/software, maintenance | **Yes** — primary end-customer OTA/equipment session |
| E2* | Collins Tech Director (via Geoffrey Kirk email FYI) | Collins — Earthworks / machine-control theft & device history | 2026-10-27 | Forwarded customer pain (CTCT) | **Adjacent only** — asset/history, not FW OTA interview |

\*Not counted toward OTA interview totals.

**Planning / non-interview artifacts (not counted):** [Eliot Sinclair Plan](https://docs.google.com/document/d/1Wa0A4GN6-jLGkru-wFjv6a2_hlcY-0Q-MfQFb1X3VAU/edit); [Customer Admin (External) - Interview Plan](https://docs.google.com/document/d/1yI8_jLIRb1hcELOsYMJsM4RhUT2qOW1oCUty7LuLJ1Y/edit).

**Primary external OTA interview count:** **1 session**, **2 unique customer interviewees** (one firm).  
**Listed on User Interview List but not yet in this External research set:** Bob Epstein (Hunsaker — “Dimensions — have to find him”); CORS Alloy/Silk end-customer (“ask Sudam”); any further Customer Admin targets from the interview plan.

**Append protocol for future interviews:** Add a row to this table (`E3`, `E4`, …); extend personas/JTBDs/pains only with citations; bump headline needs only when evidence warrants; leave prior interview `#` citations intact.

---

## 2. Personas / roles (evidence-backed)

| Persona | Who (evidence) | OTA-relevant jobs |
| --- | --- | --- |
| **Survey director / purchaser–retirer** | Darren Hocken (E1) | Decide purchases/retirements/trade-ins; high-level equipment view; warranty/calibration philosophy for legal/insurance work |
| **Field surveyor–equipment steward** | Rory Turner (E1) — primary day-to-day gear owner | Maintain asset register; configure new controllers; perform TIM / Net9 web-UI updates; push Access/TBC versions; keep kits “ship shape” |
| **Regional surveyor / crew** | Described by E1 (Nelson, West Coast, Queenstown, Christchurch) | Book vehicle + gear; use nicknamed GPS/controller pairs; rarely self-drive Access updates unless feature value is clear |
| **Customer IT (constraint)** | Eliot Sinclair IT (E1) | Leave controllers largely unrestricted / guest-network only so field work isn’t gated offline |
| **Construction MC equipment owner (adjacent)** | Collins Tech Director (E2*) | Reconstruct last-connected devices after theft; support swap/troubleshoot timelines — **not** FW OTA |

---

## 3. Headline needs (external interview set)

Needs are user outcomes grounded in **E1** (and noted adjacent E2*) — **not** committed product requirements. Revisit numbering as the interview set grows.

1. **Cable-free / non-TIM-cable update path for receivers** — Rory: TIM FW updates are “not ideal”; friction is finding unusual COSI/receiver cables; wish for Installation Manager (or equivalent) to reach the device without that cable dance. *(E1)*
2. **Authoritative view of “what FW/SW is on my kit” + “what’s new”** — Wish for Trimble Connect (or similar) to show equipment and current firmware/software and flag newer versions; today discovery is periodic TIM checks, and out-of-warranty units may simply never hear about releases. *(E1)*
3. **Warranty-aware update practice, not continuous chasing** — Under-warranty / younger (~5–6 yr) gear kept toward latest allowable; older/out-of-warranty often left as-is; Net9 CORS bases rarely/never updated when not on warranty. *(E1)*
4. **Staged, compatibility-safe software rollout (office first)** — Don’t jump on day-one Access releases; run TBC first, then company controllers; keep versions in sync where workflows depend on it; regions updated when a feature clearly helps *their* work. *(E1)*
5. **Asset register that survives multi-office reality** — Spreadsheet (2016→) becoming unmanageable; building in-house Sinclair dashboard tying vehicle/room booking + equipment register (serial, location, status, notes). FW column exists but is incomplete/memory-based. *(E1)*
6. **Know where gear is (and optionally recover/track if lost)** — Inter-office loans forgotten in the register; geodetic jobs shuffle many receivers; mild interest in location/theft tracking; insurance covers loss. *(E1; E2* reinforces last-known-device history for MC theft — different product surface)*
7. **Field-operable controllers without IT gates** — Controllers stay unlocked enough to work without internet/IT passwords; Windows updates batch-managed by Rory every few months (now at Win10 IoT ceiling). *(E1)*

**Note on remote OTA push:** The Customer Admin interview plan asks who should control field OTA, idle/overnight automation, and mid-update failure fallbacks. **E1 did not deeply answer those push-control / fail-safe prompts**; stated desires centered on **discovery + cable-free update + inventory**. Do not treat “admin-controlled OTA campaign” as directly validated by E1 — that remains stronger in the [internal dealer/PM interviews](/cursor/stores/self/docs/ota-needs-synthesis-internal.md).

---

## 4. Jobs-to-be-done

| JTBD | Evidence signal | Interview |
| --- | --- | --- |
| **When** new gear arrives from the dealer, **I want to** assign asset ID, serial, location/status, and configure Access styles/contacts, **so** it enters the booking pool correctly. | Asset ID + serial register; Access survey styles / GNSS contacts / copy configs | E1 |
| **When** I maintain under-warranty receivers/controllers, **I want to** check TIM every ~12–18 months and update to latest allowable, **so** gear stays current without constant hunting. | Annual–18 mo TIM cadence; warranty gate | E1 |
| **When** a new Access/TBC release appears, **I want to** wait briefly, update TBC first, then controllers company-wide, **so** office↔field workflows don’t break. | Explicit TBC-before-Access sequence | E1 |
| **When** regions have different workloads, **I want to** push Access updates only when a feature helps them, **so** I don’t churn controllers for unused capabilities. | Resection / point-ID example — HQ yes, regions no | E1 |
| **When** Net9 bases need FW, **I want to** plug into network and use web UI (rarely), **so** CORS stays stable when warranty doesn’t force upgrades. | Web UI; “never” for non-warranty Net9s | E1 |
| **When** many assets move across offices/jobs, **I want** a living register + booking UI, **so** I can find kit without phone archaeology. | Spreadsheet → Sinclair dashboard | E1 |
| **When** kit is stolen or swapped on a machine (MC adjacent), **I want** last-connected device history, **so** I can identify serials / support swaps. | Collins email — last devices connected | E2* |

---

## 5. Pains

- **TIM cable logistics** for receiver FW (COSI / non-standard cables; “where are my cables?”). *(E1)*
- **Release discovery gap** — especially when gear leaves warranty: “if new firmware comes out… we don’t know… it just stays where it is.” *(E1)*
- **Incomplete FW tracking** in the register (“sometimes… if I remember”). *(E1)*
- **Spreadsheet scale / multi-office location drift** — hundreds of rows; inter-office loans and geodetic multi-receiver jobs outrun updates. *(E1)*
- **Manual instrument serial entry** into cadastral/TBC-derived reports (wish for export of instrument identity with observations). *(E1 — adjacent to FW but same equipment-identity theme)*
- **Pivot cost friction** on a shared Ross base (considering stopping Pivot share) — network ops cost, not FW. *(E1)*
- **Hardware quirks** ~monthly (flat internal batteries; TSC7 radio-module/Windows communication — required dealer upgrade). *(E1)*
- **MC theft reconstruction** — WM Status only shows currently connected devices; history lost on power cycle. *(E2*)*

---

## 6. Workflows — as practiced (E1)

### Survey GNSS / total station / controller (dominant path)
1. Learn about updates by periodically opening **Trimble Installation Manager** (~yearly / 18 months), not continuous alerts.  
2. Prefer updating gear still meaningful under warranty / mid-life; leave older out-of-warranty FW alone.  
3. Physical touch: TIM + **cables** for receivers; controllers via TIM/software push after TBC.  
4. Access policy: soft hold for bugs → update **TBC** → push Access to HQ controllers → selective regional updates by feature value.  
5. Track assets in spreadsheet → migrating to in-house booking+register dashboard; FW version field optional/incomplete.

### Customer CORS (Net9)
1. Plug base into network → **web UI** update.  
2. Cadence: effectively **never** for non-warranty bases in this interview.

### Connectivity context (shapes OTA feasibility locally)
- ~**90–95%** of work in cell range; Starlink kits (~5 h battery) and radio bases / 4G modem on a base for remote West Coast / gorge work.  
- Controllers use Trimble Connect field-to-office; IT avoids locking them behind always-on auth.

### Desired delta (stated, not built)
- TIM (or Connect-linked) path **without specialty cables**.  
- Portal that **knows** device FW/SW and signals newer versions.  
- Better **where-is-it** / optional theft track; own dashboard for booking+register (customer-built, not Trimble).

---

## 7. Trust / safety / consent

| Theme | What people said (external) |
| --- | --- |
| **Who updates** | Rory (equipment steward) performs FW/software updates — not described as field click-through of prompts. |
| **When / how often** | Conservative: yearly–18 mo FW checks; Access not day-one; TBC-first for compatibility. |
| **Warranty as gate** | Out-of-warranty → often no update chase; Net9s left alone. |
| **Field continuity** | IT deliberately **does not** gate controllers; surveyors must work offline. |
| **Calibration** | Annual TS maintenance for legal/insurance “certified accuracy”; **not** a NZ legal mandate per interviewees (good practice). |
| **OTA fail-safe / mid-job push** | **Not evidenced in E1 answers** — plan questions largely unanswered; do not invent. |
| **Theft / identity** | Low TS/GPS theft historically; insurance; mild tracking interest; Collins needs durable device-connection history (adjacent). |

---

## 8. Console implications (evidence → design tensions)

Grounded in E1 (+ E2* where noted) only:

1. **Fleet inventory with FW/SW version as first-class (and truthful)** — E1 already wants Connect-like awareness; their own register’s FW column is weak → Trimble-side truth would reduce “if you don’t know, you don’t update.”  
2. **Update path must respect cable/bench reality** until cable-free exists — UI that assumes always-reachable OTA would misrepresent today’s TIM workflow.  
3. **Warranty / entitlement visibility** beside “update available” — matches how they decide whether to care.  
4. **Release value signaling for Access-class software** — regional push is feature-ROI driven; notes that explain *why* matter.  
5. **Compatibility ordering hints** (office software before controller) if console ever orchestrates mixed artifacts.  
6. **Multi-site location / booking is a customer system today** — Trimble console should complement, not assume it replaces Sinclair’s booking board.  
7. **CORS web-UI rarity** — customer CORS may not pull OTA labor the way Alloy enterprise operators do (contrast internal Sudam session).  
8. **Controller OS/security posture** — customers may refuse heavy MDM; OTA design shouldn’t require locked-down always-online agents.  
9. **(Adjacent E2*) Device connection history / last-known hardware on machine** — more Sentinel/Earthworks asset story than FW OTA, but same “device manager” gravity well.

---

## 9. Open questions

1. For firms like Eliot Sinclair, is the **paying console user** the equipment steward (Rory-type), the director (Darren-type), or still the dealer?  
2. Would they **accept remote OTA push** to field kits, or only cable-free **office** updates? (Asked in plan; **not answered** in E1.)  
3. What **fail-safe** do they require if an update aborts on a receiver/controller? (Plan; unanswered.)  
4. How should console treat **out-of-warranty “no more upgrades”** devices — hide updates, show informational only, or dealer-upsell path?  
5. Do Net9 / small customer CORS operators want OTA at all if they currently **never** update?  
6. Remaining external bookings: **Bob Epstein / Hunsaker**, **CORS Alloy customer**, further Customer Admin targets.  
7. How much of Melissa’s earlier proxy of Eliot Sinclair still holds once more firms are interviewed? (E1 largely **confirms** register + annual TIM + manager-led updates.)

---

## 10. Evidence index

| Artifact | Drive ID | Link | Role in synthesis |
| --- | --- | --- | --- |
| External Research folder | `1uoXkyxsdzcEqTvZSTWRlo0qvcGD4Zz_B` | [Folder](https://drive.google.com/drive/folders/1uoXkyxsdzcEqTvZSTWRlo0qvcGD4Zz_B) | Root folder |
| Transcripts subfolder | `1Sqm-KU2wuLOJQ7Fd79JV6poLQ4ry3Kkv` | [Folder](https://drive.google.com/drive/folders/1Sqm-KU2wuLOJQ7Fd79JV6poLQ4ry3Kkv) | Interview artifacts |
| User Interview List | `1S62Vk4F16a1aYxlMacp6KUxRC9RJYqGyvUgI0aKs6GE` | [Sheet](https://docs.google.com/spreadsheets/d/1S62Vk4F16a1aYxlMacp6KUxRC9RJYqGyvUgI0aKs6GE/edit) | Booking / coverage context |
| Eliot Sinclair Plan | `1Wa0A4GN6-jLGkru-wFjv6a2_hlcY-0Q-MfQFb1X3VAU` | [Doc](https://docs.google.com/document/d/1Wa0A4GN6-jLGkru-wFjv6a2_hlcY-0Q-MfQFb1X3VAU/edit) | Session intent only |
| Customer Admin (External) Interview Plan | `1yI8_jLIRb1hcELOsYMJsM4RhUT2qOW1oCUty7LuLJ1Y` | [Doc](https://docs.google.com/document/d/1yI8_jLIRb1hcELOsYMJsM4RhUT2qOW1oCUty7LuLJ1Y/edit) | Intended OTA probe questions (many unanswered in E1) |
| Trimble Visit with Eliot Sinclair — Notes by Gemini (+ transcript) | `196s7G_G-wuN4-nFxMYyHvXaIZXuzuEJDocPJjhXtmYk` | [Doc](https://docs.google.com/document/d/196s7G_G-wuN4-nFxMYyHvXaIZXuzuEJDocPJjhXtmYk/edit) | **Primary evidence (E1)** |
| Collins_theft user story | `1SyGaumjhWE_taXZWDOeoR56UgWKEUiZ_fTQZH6uk1is` | [Doc](https://docs.google.com/document/d/1SyGaumjhWE_taXZWDOeoR56UgWKEUiZ_fTQZH6uk1is/edit) | Adjacent E2* only |

Parent shared drive (context only): `1j-b-KDBjL7DMFeOUaMPEimv6qaTfiH1p`.

---

## 11. Assumptions & gaps

**Assumptions (provisional)**  
- Gemini notes + transcript are directionally accurate; transcript speaker labels sometimes collapse customer speech under the note-taker name — quotes above follow content + summary attribution to Darren/Rory.  
- “Darren Hawin” in transcript = **Darren Hocken** on the interview list / plan.  
- Planning-doc questions that were not discussed are **gaps**, not negative evidence (“customers rejected X”).

**Gaps**  
- Only **one** completed external firm interview; no US construction survey (Hunsaker), no Alloy/Silk CORS end-customer.  
- Thin direct testimony on **remote OTA control, scheduling, and failure recovery** despite those prompts existing in the Customer Admin plan.  
- Collins note is **not** firmware OTA.  
- Agriculture / machine-control FW update workflows still largely absent from this folder.

**Synthesis boundary:** Findings are discovery signals from a small, growing external interview set. Prefer merging with [internal synthesis](/cursor/stores/self/docs/ota-needs-synthesis-internal.md) before treating any need as cross-validated backlog.

---

## 12. Relation to internal synthesis

| Topic | Internal (dealers / Trimble PM) | External E1 (Eliot Sinclair) | Read-across |
| --- | --- | --- | --- |
| End-customer equipment manager | Mostly **proxied** (Melissa); flagged Eliot Sinclair notes as missing | **Direct** Darren + Rory | Closes the internal gap for this firm; validates proxy on register, annual cadence, manager-led updates |
| Admin-controlled OTA campaigns / no mid-job auto-update | Strong dealer/CORS theme | Not deeply probed | Still lean on internal until more external OTA-push interviews |
| Fleet FW visibility | Strong need | Strong need (Connect / know versions) | **Aligned** |
| TIM / cable / offline paths | Hire fleets, USB bridge | TIM + COSI cable pain; cable-free wish | **Aligned** (customer restates dealer-world friction) |
| Staging / hold before fleet update | 1–2 week dealer hold; CORS pilot | Soft hold on Access; TBC-first | **Aligned** in spirit (compatibility/caution) |
| CORS OTA labor pain | Sudam: huge Alloy fleets, brick risk | Small Net9 set, rarely updated | **Different scale** — don’t generalize Sudam pain to all CORS owners |
| Connectivity | Alloy often offline TCP/IP | 90–95% cell + Starlink kits | External survey firm **more** OTA-reachable than Alloy baseline |
| Console UX fear (“another portal”) | Dealers / Kristi adjacent | Building **own** dashboard; want Connect awareness | Complementary — Trimble truth-data may feed customer systems |

**Bottom line:** External Research currently **anchors the end-customer steward persona** and reinforces **visibility + low-friction update path + conservative cadence**. It does **not** yet independently re-prove the internal headline around **campaign-style remote OTA governance**; that remains an open external validation item as the interview set grows.
