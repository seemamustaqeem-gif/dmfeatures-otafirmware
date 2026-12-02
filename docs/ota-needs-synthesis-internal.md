# OTA Needs Synthesis — Internal Research

**Scope:** Read-only synthesis of Trimble OTA discovery materials in Google Drive **Internal Research** (`1afGGDDXWOlvZtXlglQ2CYaKlsWgkFpyE`), cross-checked against [User Interview List](https://docs.google.com/spreadsheets/d/1S62Vk4F16a1aYxlMacp6KUxRC9RJYqGyvUgI0aKs6GE/edit).  
**Not in scope:** External Research folder; inventing product requirements beyond interview evidence.  
**Research set date basis:** Interview notes dated Sep–Oct 2026.  
**Method:** Gemini meeting notes + transcripts (where present); planning docs used only as context, not as validated needs.

---

## 1. Interview coverage

| # | Interviewee | Role lens | Date | Session type |
| --- | --- | --- | --- | --- |
| 1 | Hamish Clarke | Ex–AllTerra NZ hire-fleet / geospatial support | 2026-09-09 | Firmware updates / dealer perspective |
| 2 | Anthony McClaren | Ex–UPG AU tech support + sales leadership | 2026-09-15 | Device management / dealer perspective |
| 3 | Melissa Harrington | Ex–Altera NZ / Sitech Hawaii ops & GM | 2026-10-08 | Distributor ops, QA, systems |
| 4 | Melissa Harrington (cont.) | Same + survey-firm fleet practices | 2026-10-14 | Calibration, fleet tracking, OTA control |
| 5 | Sudam Fernando | Trimble PM — Silk / Alloy / RTN hardware | 2026-10-02 | Alloy/Silk OTA & CORS operator needs |
| 6* | Kristi King | Trimble Direct Sentinel admin (power user) | 2026-10-14 | Sentinel web migration — **adjacent** console admin, not FW OTA |

\*Included only for device-management console implications (assignment, lists, admin handover). Not counted as a firmware-OTA discovery interview.

**Primary OTA interview count:** **5 sessions**, **4 unique interviewees** (Melissa ×2).  
**Planning / incomplete artifacts (not counted as interviews):** Ex-Dealers interview plan; Silk OTA interview planning; partial Dealer User Stories.

**Listed but not in this Internal research set (gaps):** Sean Dane, Alexander Heinlein, Ethan Quam (not booked); CORS end-customer (sheet now names Pascal Stickel — still not booked). Eliot Sinclair visit (Darren Hocken / Rory Turner, Oct 22) and later external sessions live in [External synthesis](/cursor/stores/self/docs/ota-needs-synthesis-external.md), not this folder.

---

## 2. Personas / roles (evidence-backed)

| Persona | Who (evidence) | OTA-relevant jobs |
| --- | --- | --- |
| **Dealer / distributor service & hire-fleet steward** | Hamish (AllTerra hire fleet); Anthony (UPG config/service); Melissa (Altera/Sitech ops) | Keep rental/demo/customer kits on known FW; stage updates safely; prep gear before delivery |
| **Distributor technical ops / logistics admin** | Melissa | Pre-sale QA (FW + licenses + pairing); serial/license control across fragmented systems |
| **Customer equipment / survey manager** | Described by Melissa (Elliot Sinclair, national firms); implied by Hamish/Anthony | Track versions across offices; decide *when* fleet updates; avoid mid-job version splits |
| **Field surveyor / crew** | Described across dealer interviews | Prefer stability; rarely self-track FW; risk clicking update prompts mid-survey |
| **CORS / RTN network operator (Alloy owner)** | Sudam (customer/operator model) | Upgrade many remote bases; protect 99% uptime; recover bricked remote units |
| **Trimble product / console admin** | Sudam (PM); Kristi (Sentinel admin) | Fleet visibility, permissions, invite/transfer, usable device lists |

---

## 3. Headline needs (7)

Needs are stated as user outcomes grounded in interviews — **not** committed product requirements.

1. **Admin-controlled rollout, not unsupervised field auto-update** — Equipment managers / dealers want to *choose* devices, timing, and phases; fear field users updating mid-survey or splitting a day across FW versions. *(Melissa cont.; Anthony; Hamish)*
2. **Never interrupt an active job; only update when idle / office / scheduled downtime** — Overnight, after inactivity, weekend/off-hours (CORS), or during known office power-on windows. *(Hamish; Anthony; Sudam)*
3. **Conservative staging / hold-back before fleet-wide deploy** — Dealers wait ~1–2 weeks post-release; CORS operators want test-network / subset first, then enterprise. *(Hamish; Sudam; Dealer User Stories)*
4. **Fleet firmware visibility without spreadsheet archaeology** — See current versions across units; large firms track well, smaller/multi-office fleets mismatch versions; Trimble lacks telemetry of customer Alloy FW today. *(Melissa cont.; Sudam; Hamish)*
5. **Safe failure / recovery expectations** — Failed or interrupted updates are high-stakes for customers (lost field day) and catastrophic for remote CORS (physical retrieve + WinFlash). OTA must not make bricking easier. *(Hamish; Anthony; Sudam)*
6. **Connectivity-realistic paths (cellular *and* bridged/USB/local)** — Many devices lack always-on data; Alloy today ~80% without active TCP/IP to Pivot; hire/survey gear often updated via TIM/USB/laptop bridge. *(Hamish; Sudam; Anthony)*
7. **Clear, in-context release value + simple console UX** — Value-driven release notes (why update — e.g. tilt); dual notify field + manager; avoid bloated/hard portals (past VRS/Land-to-Point/TIM bloat called out). *(Anthony; Melissa cont.; Sudam; Kristi adjacent)*

---

## 4. Jobs-to-be-done

| JTBD | Evidence signal |
| --- | --- |
| **When** a new FW drops, **I want to** evaluate risk for a hold period / pilot set, **so I** don’t ship bugs to paying customers or hire fleets. | Hamish 1–2 week wait; Sudam selective test groups |
| **When** gear returns to office / hire turn / annual calibration, **I want to** bring devices to a known good FW (often via TIM/Atlas), **so** kits leave ready. | Hamish; Melissa pre-sale QA; Anthony service-center TS FW |
| **When** I manage a multi-office or national fleet, **I want to** see versions and push selectively, **so** I avoid coordinating physical batch office visits and version mismatches. | Melissa cont. |
| **When** I operate a CORS network of dozens–hundreds of bases, **I want to** upgrade without weeks of per-unit web UI logins, **so** labor and uptime risk stay manageable. | Sudam (India ~1000 units ≈ month of work) |
| **When** an update is available, **I want** field users informed of *value* while managers retain go/no-go, **so** adoption happens without chaos. | Anthony dual-access dashboard + Access alerts idea |
| **When** ownership or admin changes, **I want** invite / permission transfer, **so** only designated admins can manage devices. | Sudam TID invite; Kristi admin handover |

---

## 5. Pains

- **Manual, one-by-one updates** at scale (CORS web UI; kitchen-bench GNSS/controller nights; hire-fleet TIM).
- **Fragmented systems** for dealers (SAP, MTP, I-Store, virtual warehouse, Atlas, TIM) — FW version often *not* tracked at ship-out.
- **Low end-user FW awareness** — “if it ain’t broke…”; updates deferred until feature need (e.g. ProPoint satellites) or calibration visit.
- **Inconsistent dealer→customer FW communication** (newsletters under-read).
- **Bricking / interrupt anxiety** — mid-survey stop; wiped static logs; remote CORS retrieval after aborted web UI.
- **Multi-office version drift** and weak serial tracking at smaller firms.
- **Legacy update friction** (CD/WinFlash/TSC2 dial codes) vs newer TIM — still preferred offline path for many.
- **Console admin friction (adjacent):** long mobile device lists, assignment bugs, VW→Sentinel lag — relevant if OTA lands in same device-manager surface.

---

## 6. Workflows — legacy vs newer / connected

### Legacy / today’s dominant survey–dealer path
1. Learn about release via newsletter / forum / word of mouth.  
2. Wait / evaluate (dealer hold; customer “don’t fix”).  
3. Physical touch: TIM (controllers), WinFlash/web UI (receivers), **service center only** for many total-station FW (brick fear).  
4. Often bundled with annual EDM/calibration or hire turnaround.  
5. Spreadsheet or tribal knowledge for “what’s on what.”

### Newer / connected aspirations (stated wishes + Silk/Alloy IoT path)
1. Portal/dashboard shows fleet versions.  
2. Admin selects devices or pilot group → schedules or triggers update.  
3. Device must be reachable (LTE eSIM / Alloy 2 LTE / office USB-bridge / power-on).  
4. Guardrails: not-in-use checks; idle/overnight; post-update smoke test on known points still desired.  
5. Success/fail callback; release notes in-console; permissions via Trimble ID invite.

### CORS / Alloy-specific today → desired
| Today | Desired (from Sudam session) |
| --- | --- |
| Manual HTTPS web UI or Pivot; ~80% lack active TCP/IP path | OTA via IoT (MQTT discussed); LTE on Alloy 2 |
| ~6-month irregular releases (features + security) | Same cadence, less labor |
| Brick recovery = site visit + WinFlash | Safer OTA with subset test then roll |
| No Trimble telemetry of field FW versions | Version visibility in device manager (Sentinel-shaped prototype shown) |

---

## 7. Trust / safety / consent

| Theme | What people said |
| --- | --- |
| **Who controls** | Manager / equipment manager / crew chief — **not** unattended auto-live updates; **not** junior field click-through alone. |
| **When** | Idle, overnight, weekend/off-hours; seasonal delay (e.g. NA winter training, avoid spring job disruption). |
| **Consent / awareness** | Notify field *and* manager; clear release notes; optional Critical vs summary alerts (email/dashboard). |
| **Compatibility / validation** | Service tech processor/hardware checks for TS; post-OTA known-point smoke test for peace of mind. |
| **Failure stakes** | Dealer inconvenience vs customer lost essential gear; CORS physical retrieve. |
| **Identity / access** | Restrict who can assign licenses / push FW; TID invite on ownership transfer; many Alloy customers lack TID today. |

No interview asserted a full legal/compliance consent model; treat CRA/security as **open** relative to this research set (Sudam noted security-driven releases).

---

## 8. Console implications (evidence → design tensions)

Grounded implications only — not a PRD:

1. **Fleet inventory + FW version columns** (and filters) as first-class — replace spreadsheets for managers who care.  
2. **Explicit update campaign model:** select devices → target version → schedule / require idle → progress + callbacks.  
3. **Role split:** notifier (field) vs approver/pusher (manager/dealer/admin).  
4. **Hold / pilot / promote** stages (1–2 week dealer habit; CORS test network).  
5. **Release notes in-product** (DocuShare/link at minimum; embedded preferred).  
6. **Offline / bridge story** must coexist with OTA — TIM offline valued; USB-bridge and power-on-update called out.  
7. **Connectivity honesty** in UI (reachable vs not; Alloy TCP/IP gap; eSIM/LTE assumptions).  
8. **UX bar:** simple login, clear lists, desktop-scale tables (Kristi: mobile scrolling failed Sentinel admin work); avoid “another painful portal.”  
9. **Permissions & transfer invites** for device ownership/admin changes.  
10. **Batch operations** matter (multi-device update; Kristi also wants multi-device → same user group — sheet note / Sentinel context).

---

## 9. Open questions

1. Who is the **primary paying / accountable** console user for survey OTA — dealer, end-customer equipment manager, or both with different entitlements?  
2. For **total stations**, can/should OTA ever leave the service-center constraint, or remain bench-only given brick risk?  
3. What is the **minimum safe-state signal** per device family (powered, docked, not logging, not in survey, CORS neighbor coverage)?  
4. How do **mixed fleets** (legacy TIM-only + IoT-ready Silk/Alloy 2) appear as one console without false “updateable” promises?  
5. **CORS end-customer** voice still missing — Sudam is internal PM; sheet names Pascal Stickel but still not booked.  
6. Ex-dealer enablement voices (Sean Dane, Heinlein, Quam) still **not booked** — may shift Africa/Sitech nuances.  
7. Eliot Sinclair and later external sessions are synthesized in [External synthesis](/cursor/stores/self/docs/ota-needs-synthesis-external.md) (equipment-manager JTBD no longer Internal-only proxy).  
8. Exact relationship between **Sentinel** asset-tracking product and **OTA device manager** (prototype reuse vs separate) — implied in Sudam/Kristi sessions, not settled in needs language.

---

## 10. Evidence index

| Artifact | Drive ID | Link |
| --- | --- | --- |
| Internal Research folder | `1afGGDDXWOlvZtXlglQ2CYaKlsWgkFpyE` | [Folder](https://drive.google.com/drive/folders/1afGGDDXWOlvZtXlglQ2CYaKlsWgkFpyE) |
| User Interview List | `1S62Vk4F16a1aYxlMacp6KUxRC9RJYqGyvUgI0aKs6GE` | [Sheet](https://docs.google.com/spreadsheets/d/1S62Vk4F16a1aYxlMacp6KUxRC9RJYqGyvUgI0aKs6GE/edit) |
| Hamish — Firmware Updates/Maintenance notes | `1MaLzoNAibi92B4gpR0iNs2L-OzGMWfGLiH2ViXyOEQ0` | [Doc](https://docs.google.com/document/d/1MaLzoNAibi92B4gpR0iNs2L-OzGMWfGLiH2ViXyOEQ0/edit) |
| Hamish — Meeting copy (same content) | `1KmNXlgXZcNkhPwZyn143SEnMI0_WX8BsAlW87mv7KNo` | [Doc](https://docs.google.com/document/d/1KmNXlgXZcNkhPwZyn143SEnMI0_WX8BsAlW87mv7KNo/edit) |
| Hamish — Recording (copy in folder) | `1eLvzn087YnJYgvQtLWXHtvg53Jqdy4KB` | [File](https://drive.google.com/file/d/1eLvzn087YnJYgvQtLWXHtvg53Jqdy4KB/view) |
| Anthony — Device Management dealer notes | `1nw9cuh-o42fSn_B5MevZTb9YdJnreuEw6f7aEnUd3e8` | [Doc](https://docs.google.com/document/d/1nw9cuh-o42fSn_B5MevZTb9YdJnreuEw6f7aEnUd3e8/edit) |
| Melissa — Firmware + DM questions | `1ldvJQaiVYap_u5KxyMcGsJwCMwDmyWY5m1TjgsmWqcI` | [Doc](https://docs.google.com/document/d/1ldvJQaiVYap_u5KxyMcGsJwCMwDmyWY5m1TjgsmWqcI/edit) |
| Melissa — Continuation of Distributor Discussions | `11jOBDSPwV7dY0fPE_qEwEu3EZG9G1nAfb8q7a9hCvzQ` | [Doc](https://docs.google.com/document/d/11jOBDSPwV7dY0fPE_qEwEu3EZG9G1nAfb8q7a9hCvzQ/edit) |
| Sudam/Seema — Silk OTA FW Updates | `1TZRc1GSoltoXFTe0tSHSTxe0thPWc2tabvoTu01E_sc` | [Doc](https://docs.google.com/document/d/1TZRc1GSoltoXFTe0tSHSTxe0thPWc2tabvoTu01E_sc/edit) |
| Sentinel Web Release notes (shortcut target) | shortcut `1W6nSsHzDhcDO0pOKLX_2PNBEqL0DtpzL` → `1Z8OsIw3kH0uesqBDCzHBhBwZLTjDvJYmNWNrcSoKxb0` | [Doc](https://docs.google.com/document/d/1Z8OsIw3kH0uesqBDCzHBhBwZLTjDvJYmNWNrcSoKxb0/edit) |
| Dealer User Stories (partial) | `17FQF1oigWknJY8T5CKqLtw3ra4cEh5eIFrGzSzK1MIQ` | [Doc](https://docs.google.com/document/d/17FQF1oigWknJY8T5CKqLtw3ra4cEh5eIFrGzSzK1MIQ/edit) |
| Ex-Dealers Interview Plan | `1Nz6N1XIuGHECfSZL74055GnkxcG3BHNoGIvDiWMd85Y` | [Doc](https://docs.google.com/document/d/1Nz6N1XIuGHECfSZL74055GnkxcG3BHNoGIvDiWMd85Y/edit) |
| Silk OTA Interview Planning | `1ii3fVJpoEFF5WxTXdTji_3pMqr2IOM2zoOJY-xWd0TE` | [Doc](https://docs.google.com/document/d/1ii3fVJpoEFF5WxTXdTji_3pMqr2IOM2zoOJY-xWd0TE/edit) |

Parent shared drive (context only): `1j-b-KDBjL7DMFeOUaMPEimv6qaTfiH1p`.

---

## 11. Assumptions & gaps

**Assumptions (treat as provisional)**  
- Gemini notes are directionally accurate; recordings were not re-transcribed for this synthesis.  
- “Someone in Room GA02” in Melissa sessions is Melissa Harrington (invite list + sheet).  
- “Someone in 321 Mt. Tyree” in Silk session is Sudam Fernando.  
- Kristi/Sentinel informs **console UX/admin** only; FW needs above stand without it.

**Gaps**  
- No completed **end-customer** OTA interview **inside** Internal Research (those now sit in External Research: Eliot Sinclair, Solli & Hoff, NV5/Duncan Parnell). CORS Alloy customer still unbooked.  
- Three ex-dealer internals still unbooked.  
- Thin direct evidence on **agriculture / machine-control** OTA (Sitech/CAT service agreement mentioned; not deep FW workflow).  
- Dealer User Stories doc is a **stub** (one Hamish story).  
- Security/compliance consent beyond operational caution is under-specified in this research set.

**Synthesis boundary:** Needs above are discovery findings. Fold with [External synthesis](/cursor/stores/self/docs/ota-needs-synthesis-external.md) before treating any need as prioritized backlog.
