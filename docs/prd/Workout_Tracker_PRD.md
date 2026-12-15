# Workout Tracker — Product Requirements Document
**Version:** 1.1 | **Baseline:** 2026-12-11 | **Status:** Requirement discovery confirmed; detailed requirements pending.

## 1. Purpose and scope
A personal Android workout tracker that replaces manual conversational logging with structured training, equipment, body metrics and feedback history. External AI analyzes exported data and returns optional structured plan changes; the app does not call AI APIs. Windows + Codex is the development environment; Android physical device and emulator are the verification targets. No account, backend, cloud sync or app-store publication is required.

## 2. Core user journey
Configure a gym and equipment → create/import a routine or start an empty workout → record sets with optional feedback → finish and review history/analytics → export an AI analysis package → review AI report and structured changes → validate and confirm changes → continue training. Back up data independently.

## 3. Product requirements and confirmed decisions
Each FR is a product-level requirement candidate linked to a confirmed decision. Draft verification is not a final acceptance specification.

### D-001 — Product vision
**Decision:** AI-ready personal workout tracker; external AI only
**Rationale:** Keep recording independent of AI and backend
**Scope:** MVP

- **FR-001 — Product boundary:** Single-user app records, analyzes and exchanges data without AI API or account.  
  Draft verification: Core workflows work offline; no automatic third-party upload.

### D-002 — Workout initiation
**Decision:** Routine and empty workout share one session model
**Rationale:** Avoid forcing a plan before training
**Scope:** MVP

- **FR-002 — Start workout:** Start from routine or empty session; add, remove, replace and reorder exercises during training.  
  Draft verification: Both starts reach same logging flow; edits do not change routine.
- **FR-003 — Save as routine:** Allow completed workout to become a new routine.  
  Draft verification: New routine created without altering historical session.

### D-003 — Flexible routine
**Decision:** Option C; optional targets; previous, target and actual separated
**Rationale:** Support plans without unnecessary maintenance
**Scope:** MVP

- **FR-004 — Routine editor:** Name and exercise list; optional sets, fixed/range reps, weight, rest, RPE/RIR and notes.  
  Draft verification: Save routine with blank targets and display distinct previous and target values.

### D-004 — Auto-fill precedence
**Decision:** Confirmed target > comparable history > routine default > manual input; per parameter
**Rationale:** Respect user-confirmed goals without rewriting facts
**Scope:** MVP

- **FR-005 — Prefill:** Apply per-field precedence; user/AI confirmed target persists until changed; use comparable equipment history.  
  Draft verification: Confirmed 17.5 kg beats prior actual 15 kg; missing reps use eligible history.
- **FR-006 — Actual confirmation:** Prefill is draft only; completion records actual; new sets may copy prior set inputs.  
  Draft verification: Unconfirmed sets excluded; actual result never silently changes confirmed target.

### D-005 — Structured plan import
**Decision:** Persistent batch updates after user confirmation; preserve history
**Rationale:** Close the external AI feedback loop
**Scope:** MVP

- **FR-007 — Plan update:** Paste/import structured proposal; review selected changes and apply to active routine/targets persistently.  
  Draft verification: Accepted change affects future sessions; unselected and historical data unchanged.

### D-006 — Equipment-aware planning
**Decision:** Option B: filter and alternatives; gym-specific profiles and equipment instances
**Rationale:** Make plans feasible in actual gym
**Scope:** MVP

- **FR-008 — Gym profile:** Create multiple gym profiles with available/unavailable/unconfirmed equipment and accessories; choose default gym.  
  Draft verification: Switch gym changes available exercise results.
- **FR-009 — Equipment-aware search:** Show machine names/photos and supported exercises by muscle; filter on confirmed availability.  
  Draft verification: Unavailable equipment not presented as confirmed available.
- **FR-010 — Temporary substitution:** Offer alternatives when absent/occupied; validate equipment and accessory requirements.  
  Draft verification: User confirms substitution; original routine remains unchanged.
- **FR-011 — Comparable history:** Record exercise and equipment instance IDs; avoid comparing non-equivalent loads.  
  Draft verification: Different machine weights do not automatically share trend/prefill.

### D-007 — Progressive logging
**Decision:** Option C: simple set confirmation; optional exercise/session feedback
**Rationale:** Minimize interruptions during training
**Scope:** MVP

- **FR-012 — Set logging:** Edit weight/reps or type-specific fields, confirm each set; optional RPE/RIR.  
  Draft verification: One tap completes valid prefilled set.
- **FR-013 — Exercise feedback:** Optional difficulty, activation, technique/notes, discomfort severity/location and description; actual device.  
  Draft verification: Blank feedback stays unknown, not no discomfort.
- **FR-014 — Session feedback:** Record start/end, gym, duration, exercise/set summaries, optional energy and notes.  
  Draft verification: Finish without optional feedback; can edit later.

### D-008 — Tracking types
**Decision:** Eight fixed tracking types; custom exercises select existing type
**Rationale:** Different modalities require different units and progress logic
**Scope:** MVP

- **FR-015 — Tracking type fields:** Support weight/reps, bodyweight/reps, weighted bodyweight, assisted bodyweight, duration, weight/duration, distance/duration, weight/distance.  
  Draft verification: Each type displays appropriate fields; assisted weight explicitly identified.
- **FR-016 — Type-aware analytics:** Use applicable metrics and comparison direction; retain raw inputs.  
  Draft verification: Lower assistance is not misclassified as lower strength; no universal tonnage.

### D-009 — Set types
**Decision:** Normal, warm-up, drop and failure marking; failure is attribute
**Rationale:** Keep training statistics meaningful
**Scope:** MVP

- **FR-017 — Set classification:** Default normal; mark warm-up, drop stages and failure flag; preserve stage relationships.  
  Draft verification: Warm-up excluded from working-set stats; failure can coexist with normal/drop.

### D-010 — Rest timer
**Decision:** Auto start, global/exercise targets, controls and background notification
**Rationale:** Support hands-free training rhythm
**Scope:** MVP

- **FR-018 — Rest controls:** Start on set completion; adjust, skip, pause, disable; exercise target overrides default.  
  Draft verification: Timer resumes correctly after lock/switch; notification subject to OS permission.
- **FR-019 — Rest measurement:** Store target and measured actual only if next set start is known.  
  Draft verification: No inferred actual rest from completion-to-completion interval.

### D-011 — Session lifecycle
**Decision:** One active session; auto-save, pause/resume, finish/discard, edit/backfill
**Rationale:** Protect real training records
**Scope:** MVP

- **FR-020 — Lifecycle:** One unfinished session; persist edits; recover after process exit/reboot; confirm discard.  
  Draft verification: Restart restores prior confirmed sets and drafts; no duplicate sessions.
- **FR-021 — Finish and history edits:** Allow incomplete groups; edit and backfill historical records; recalculate stats.  
  Draft verification: Only completed sets counted; corrected data reflected in analytics.
- **FR-022 — Plan snapshot:** Preserve targets and plan revision at session start.  
  Draft verification: Later plan edits do not change historical target comparisons.

### D-012 — Workout history
**Decision:** Session list, calendar, exercise history and filters
**Rationale:** Retrieve complete cross-plan history
**Scope:** MVP

- **FR-023 — History views:** List, calendar and exercise detail; filter dates, routine, muscle, exercise, gym and device.  
  Draft verification: Find matching sessions and inspect sets/targets.
- **FR-024 — History management:** Edit, backfill, delete with confirmation; recalculate affected aggregates.  
  Draft verification: Deletion does not delete unrelated plans or exercise definitions.

### D-013 — Exercise analytics
**Decision:** Applicable weight, reps, volume, sets, e1RM, PR, frequency, targets and feedback
**Rationale:** Measure progress without unsupported interpretation
**Scope:** MVP

- **FR-025 — Exercise metrics:** Compute applicable maximum weight/reps, total reps, working sets, external-load volume, e1RM, PR, frequency and target achievement.  
  Draft verification: Metrics scoped to comparable device/type; e1RM marked estimate.
- **FR-026 — Feedback trends:** Show RPE/RIR, activation and discomfort history.  
  Draft verification: Missing values excluded or labeled unknown; no fabricated normal status.

### D-014 — Overall analytics
**Decision:** Direct and indirect muscle sets independently; overall activity and adherence
**Rationale:** Avoid arbitrary secondary-muscle coefficients
**Scope:** MVP

- **FR-027 — Overview statistics:** Show sessions, duration, consistency, working sets, applicable volume, PR and adherence.  
  Draft verification: Totals reconcile with qualifying sessions and sets.
- **FR-028 — Muscle distribution:** Aggregate primary/direct and secondary/indirect sets separately; prevent duplicate counts within parent group.  
  Draft verification: Four pulldown sets show four direct back and four indirect arm sets, not eight overall sets.

### D-015 — Body metrics & goals
**Decision:** Optional measurements and goals, source/date/notes; no nutrition or sleep tracker
**Rationale:** Track body changes alongside strength
**Scope:** MVP

- **FR-029 — Measurements:** Height, weight, body fat, waist, chest, shoulder, hip, arm, thigh, calf; multiple readings per day.  
  Draft verification: Save optional entries with measurement timestamp/source; graph chosen metric.
- **FR-030 — Derived metrics and goals:** BMI, waist/height, fat and lean mass only with required inputs; optional target/date.  
  Draft verification: Missing body fat does not produce estimated fat mass; goals independent of measurement.

### D-016 — Analysis boundary
**Decision:** Option B: L1 descriptive, L2 comparative, L3 rule observations; L4 external
**Rationale:** Distinguish observation from prescription
**Scope:** MVP

- **FR-031 — Rule observations:** Training gap, missed targets, unchanged weight, volume/frequency change, repeated discomfort; thresholds TBD.  
  Draft verification: Show evidence and window; no automatic diagnosis or plan adjustment.

### D-017 — Data export
**Decision:** CSV standard, AI JSON+Markdown package, full backup
**Rationale:** Support independent analysis and ownership
**Scope:** MVP

- **FR-032 — Standard export:** Select content and date/routine/exercise/gym filters; export CSV with stable identifiers and units.  
  Draft verification: CSV matches selected data and handles missing fields.
- **FR-033 — AI export:** Generate training_data.json, ai_analysis_guide.md, plan_import_schema.json; period/purpose/data choices.  
  Draft verification: Package includes chosen profile, plans, history, feedback, metrics, equipment, changes and analytics; share locally.
- **FR-034 — Backup package:** Separate complete versioned backup with media/settings.  
  Draft verification: Backup retains data not needed for AI analysis.

### D-018 — AI analysis protocol
**Decision:** Reading guide, dictionary, rules, safety and dual outputs
**Rationale:** Provide machine-readable recommendations without API
**Scope:** MVP

- **FR-035 — Guide generation:** Include context, data definitions/relationships, units, comparison rules, purpose, constraints, schema and output instructions.  
  Draft verification: Guide tells AI to return readable report and optional structured changes; never edit history.

### D-019 — Hybrid import
**Decision:** Option C: complete create, incremental update; archive old plan
**Rationale:** Keep unrelated data and cross-plan history intact
**Scope:** MVP

- **FR-036 — Create routine:** Import full new routine with new ID and existing exercise references; old routine preserved/archiveable.  
  Draft verification: New plan can query comparable historical exercise data.
- **FR-037 — Update routine:** Patch targeted fields/items via routine_exercise_id; add/remove/replace/reorder; no whole-plan deletion or history mutation.  
  Draft verification: Unspecified fields and unrelated routines remain unchanged.

### D-020 — Validation and conflicts
**Decision:** Schema/reference/business validation, field conflict review, atomic selected updates
**Rationale:** Prevent malformed, duplicate or stale changes
**Scope:** MVP

- **FR-038 — Import validation:** Validate JSON/schema version, IDs, units, ranges, supported operations; warnings for device gaps/large load jumps.  
  Draft verification: Invalid fields blocked; warnings distinguished from errors; no medical safety guarantee.
- **FR-039 — Conflict and duplicate check:** Use base revision and old values; field-level conflict; prevent replay; preview before confirmation.  
  Draft verification: Unrelated revision changes allowed if no actual conflict; stale same-field change requires resolution.
- **FR-040 — Atomic application:** Validate chosen changes and dependencies; apply all selected or none.  
  Draft verification: Failure leaves plans and records unchanged.

### D-021 — Version data foundation
**Decision:** MVP revision, snapshots and change log; full version UI and rollback deferred
**Rationale:** Enable conflict checks and future versioning
**Scope:** Partial MVP

- **FR-041 — Revision and change data:** Record revision, modified time, source, reason and before/after values; retain session target snapshots.  
  Draft verification: Import detects stale values; historical snapshot survives plan update.

### D-022 — AI analysis history
**Decision:** Option B: save report, range, recommendation acceptance; no automatic effect evaluation
**Rationale:** Support longitudinal AI feedback
**Scope:** MVP

- **FR-042 — Report archive:** Paste/import Markdown/text report; link export period, proposal and accepted/rejected changes.  
  Draft verification: Report can be included in future AI export; no automatic evaluation.

### D-023 — Exercise library
**Decision:** Option C: family plus distinct variants
**Rationale:** Allow independent histories and family grouping
**Scope:** MVP

- **FR-043 — Exercise catalog:** Stable ID, family, bilingual names/aliases, classification, muscle roles, tracking type, requirements, instructions, optional media.  
  Draft verification: Variants have distinct history; family grouping works; search bilingual names.

### D-024 — Equipment library
**Decision:** Category, type, instance; common types only
**Rationale:** Recognize real equipment and setup
**Scope:** MVP

- **FR-044 — Equipment catalog:** Common categories/types with names, reference images, resistance and exercise mappings.  
  Draft verification: User can identify device and view supported actions.
- **FR-045 — Equipment instance:** Optional brand/model, photo, unit, increment/range, mechanism, setup notes.  
  Draft verification: Save seat setup and per-device historical identity.

### D-025 — Muscle and movement taxonomy
**Decision:** Two-level muscle taxonomy and standardized movement patterns
**Rationale:** Support consistent matching and rollups
**Scope:** MVP

- **FR-046 — Classification:** Maintain major/detail muscles, primary/secondary roles and movement patterns; allow multiple mappings.  
  Draft verification: Catalog entries map to controlled taxonomy; parent rollup avoids double count.

### D-026 — Alternative matching
**Decision:** Option C: curated relationships then rule matches
**Rationale:** Balance reliable candidates and coverage
**Scope:** MVP

- **FR-047 — Match alternatives:** Filter confirmed available device/accessories; rank curated links, movement, primary muscles, compound/isolation and secondary attributes.  
  Draft verification: Same muscle alone not labeled equivalent; missing requirements excluded or marked unknown.
- **FR-048 — Apply substitute:** Explicit confirmation; use substitute-specific history and targets rather than old load.  
  Draft verification: No automatic weight transfer or routine modification.

### D-027 — Custom data
**Decision:** User-owned actions/types/instances, photos, aliases/notes; archive referenced items
**Rationale:** Fill catalog gaps without breaking history
**Scope:** MVP

- **FR-049 — Custom records:** Create/edit/archive custom exercise/equipment; choose existing tracking types and taxonomy; personal aliases/notes on preset entries.  
  Draft verification: Catalog update preserves custom data; referenced records remain resolvable after archive.

### D-028 — Foundation acquisition
**Decision:** Common coverage only; 60–100 exercises and 25–40 types indicative, not quotas
**Rationale:** Keep initial catalog small and usable
**Scope:** MVP

- **FR-050 — Seed dataset:** Cover common fixed/cable/free-weight/bodyweight/cardio/core exercises; verify mappings and media license.  
  Draft verification: Common personal gym scenarios covered; gaps documented; no unlicensed assets shipped.

### D-029 — Navigation
**Decision:** Home, Workout, History, Progress, Profile; active session independent
**Rationale:** Make frequent actions accessible
**Scope:** MVP

- **FR-051 — Navigation:** Five tabs with quick start, routines/library, history, analytics/body metrics, profile/gym/exchange/settings.  
  Draft verification: Active session persists when navigating; return to it easily.

### D-030 — Local-only storage
**Decision:** Single user, no cloud, account or backend
**Rationale:** Minimize infrastructure and preserve offline use
**Scope:** MVP

- **FR-052 — Offline storage:** All core workflows available offline; persist records and local images; no cloud sync.  
  Draft verification: Airplane mode supports logging, analytics, matching and file exchange.

### D-031 — Backup and restore
**Decision:** Manual complete backup and full replacement restore; no merge
**Rationale:** Protect long-term local records
**Scope:** MVP

- **FR-053 — Backup:** Export full versioned package including settings, reports, records, snapshots, custom data and photos; reminder.  
  Draft verification: File saved outside app private storage and can be read back.
- **FR-054 — Restore:** Validate format/integrity, summarize, confirm replacement, create pre-restore backup, restore atomically.  
  Draft verification: Invalid backup leaves data intact; successful restore reproduces data/media.

### D-032 — Platform and deployment
**Decision:** Android-first; Windows + Codex; APK/ADB; no store publication; iOS deferred
**Rationale:** Simplify personal installation and updates
**Scope:** MVP

- **FR-055 — Deployment:** Build installable Android APK; emulator and physical-device testing; stable application ID/signing and increasing version code.  
  Draft verification: ADB installs on target phone and updates without uninstalling.
- **FR-056 — Migration:** Every schema change has tested migration; preserve user records; isolate test data; protect signing key.  
  Draft verification: Upgrade seeded old database without data loss; no destructive fallback.

### D-033 — Language, units and preferences
**Decision:** English/Chinese UI and independent names; kg/lb per equipment; settings
**Rationale:** Support bilingual gym labels and accurate inputs
**Scope:** MVP

- **FR-057 — Localization:** English/simplified Chinese UI; English/Chinese/both exercise/equipment labels.  
  Draft verification: Switch settings without changing IDs or historical data.
- **FR-058 — Units:** Preserve original input value/unit plus normalized value; distance units; per-device weight unit.  
  Draft verification: Switch display units without repeated rounding or load equivalence assumptions.
- **FR-059 — Preferences:** Default gym/rest, weekly goal, week start, theme, timer notifications and backup reminders.  
  Draft verification: Settings persist locally and apply to respective flows.

### D-034 — Privacy and ownership
**Decision:** Local data; no account/upload; export control; destructive confirmation
**Rationale:** User controls sensitive information
**Scope:** MVP

- **FR-060 — Privacy controls:** Select export data; warn about health information; clear all with confirmation; treat imports as inert data.  
  Draft verification: No automatic uploads; import cannot execute code; deletion confirmation required.

### D-035 — Non-functional requirements
**Decision:** Responsiveness, integrity, recovery, accessibility, extensibility and efficient storage
**Rationale:** Reliable daily use
**Scope:** MVP

- **FR-061 — Quality constraints:** Fast logging, durable writes, atomic updates, offline operation, migration, accessible controls and compressed photos; measurable targets TBD.  
  Draft verification: Round 2 defines and tests measurable limits; no silent loss or partial import.

## 4. Conceptual data model (not physical schema)
- Exercise family → exercise variant (stable exercise ID); controlled muscle roles, movement patterns and tracking type. Equipment category/type → gym-specific instance; gym availability includes unknown. Exercise/device/accessory mappings and curated alternatives are separate.
- Routine → routine exercise (stable item ID) → optional planned fields. Distinguish ordinary defaults from explicit confirmed targets, with provenance. Session references routine optionally and captures immutable target snapshot/revision. Session exercise references exercise and actual equipment instance; sets hold typed raw measurements, original units, completion and optional intensity.
- Feedback at exercise/session level; body measurements with timestamp/source; goals independent of measurements. Null is unknown; zero is a measured value when valid. Raw facts remain separate from derived statistics.
- Import package, change records and AI reports link to export scope and revision. Catalog archival preserves references. User-created data is isolated from preset catalog updates.
- Backup is versioned and includes media and settings. Stable IDs, schema migrations and consistent units are necessary for long-term data integrity.

## 5. AI exchange contract (conceptual)
Export: `training_data.json`, `ai_analysis_guide.md`, `plan_import_schema.json`. Standard CSV and full backup are separate. Guide defines fields, units, references, scope, analysis requirements and limitations. External AI returns a readable report plus optional structured operations. Full create uses new routine ID; existing plan updates use incremental changes with stable item references, base revision, old/new values, units and reason. Validate syntax, schema, references and business rules; compare affected fields; preview errors/warnings/conflicts; confirm selected dependent changes atomically. Prevent duplicate application. No external import modifies actual workout history. Confirmed targets persist until explicitly changed. Exact schema and thresholds remain to be designed.

## 6. Deferred scope
- **DF-01 / D-021:** Full plan version history, comparison and rollback — Retain revisions, snapshots and change records now.
- **DF-02 / D-001/D-016:** Embedded AI, automatic prescriptions or plan generation — External AI and user-confirmed imports.
- **DF-03 / D-009:** Superset, cluster and rest-pause — Normal/warm-up/drop/failure now.
- **DF-04 / D-015:** Nutrition, sleep and daily activity tracking — Not MVP.
- **DF-05 / D-030/D-031:** Cloud sync, cloud backup and database merging — Local backup/replacement restore.
- **DF-06 / D-032:** iOS, watch, Apple Health, Garmin, web/desktop — Android only.
- **DF-07 / D-022:** Automatic AI recommendation effectiveness evaluation — Archive reports and acceptance.
- **DF-08 / D-033:** Workout reminders — Backup/rest reminders retained.
- **DF-09 / D-024/D-028:** Comprehensive brands/models and large media catalog — Common types and user photos.
- **DF-10 / D-001/D-034:** Accounts, social, subscriptions, public store release — Personal use only.

## 7. Open issues and feasibility gates
- **OI-01:** Native Kotlin/Compose vs Flutter; actual SDK/device setup (Deployment spike).
- **OI-02:** Catalog sources, licenses, bilingual accuracy, image rights (Foundation spike).
- **OI-03:** Metric formulas, e1RM eligibility, denominators and L3 thresholds (Round 2).
- **OI-04:** Per-set matching, ranges, drop-stage counting, unilateral and load semantics (Round 2).
- **OI-05:** Formal schema, ID resolution, conflict and dependency handling (Round 2).
- **OI-06:** Android timer permissions and background behavior on target device (Deployment spike).
- **OI-07:** Backup compatibility, limits, integrity and migration tests (Round 2/spike).
- **OI-08:** Alternative scoring and curated relationship accuracy (Foundation spike/Round 2).
- **OI-09:** User flow, accessibility and measurable performance targets (Round 2/UI).
- **OI-10:** APK signing-key storage, minimum Android version and phone model (Technical design).
- **OI-11:** Actual rest capture: FR-019 needs next set start, but FR-012 records completion only; no set-start event exists. Add start action or store target rest only (FR-012/FR-018/FR-019; Round 2).
- **OI-12:** Active routine definition: FR-007 applies changes to "active routine" while FR-036 allows multiple routines and archiving. Single vs multiple active routines; selection rule (FR-007/FR-036, D-003/D-005; Round 2).
- **OI-13:** Unconfirmed equipment handling: FR-009 filters on confirmed availability; FR-047 excludes or marks unknown. Choose show-as-unknown vs hide, consistently (FR-008/FR-009/FR-047, D-006/D-026; Round 2).
- **OI-14:** Confirmed target source: whether targets entered manually in routine editor count as confirmed target or routine default; affects precedence vs history (FR-005, D-004; Round 2).
- **OI-15:** Comparable history scope: same equipment instance only, or same model across gyms (FR-005/FR-011, D-004/D-006; Round 2).
- **OI-16:** Session duration and pause: whether paused time counts toward duration (FR-014/FR-020, D-011; Round 2).
- **OI-17:** "Incomplete groups" meaning: exercise, set or drop-set stage (FR-021, D-011; Round 2).
- **OI-18:** "Chosen profile" in AI export: user profile vs gym profile. AI reports must be includable in later exports (FR-042) but are not listed in FR-033 package content (FR-033/FR-042, D-017/D-022; Round 2).
- **OI-19:** Unconfirmed draft sets at finish: discard or retain (FR-006/FR-020/FR-021, D-004/D-011; Round 2).
- **OI-20:** Custom record naming: whether custom exercise/equipment requires both Chinese and English names (FR-049/FR-057, D-027/D-033; Round 2).
- **OI-21:** Duplicate backup requirement: FR-034 and FR-053 describe the same full backup; merge into one FR (FR-034/FR-053, D-017/D-031; Round 2).

### Technical spikes
- **FS-01:** Find exercise/equipment datasets, validate licensing and image rights. Evidence: Source register and license evidence.
- **FS-02:** Normalize bilingual sample, family/variants, muscle/movement taxonomy. Evidence: Small validated seed dataset and coverage gaps.
- **FS-03:** Validate device/accessory mappings and alternatives. Evidence: Representative matching tests and failure cases.
- **DS-01:** Windows SDK/Codex build and APK/ADB install on target Android. Evidence: Reproducible build/install instructions.
- **DS-02:** Stable signing/application ID, version upgrade and migration. Evidence: Data survives APK upgrade without uninstall.
- **DS-03:** Offline writes, process death/reboot recovery, background timer/notifications. Evidence: Real-device results and limitations.
- **DS-04:** File import/export, photo storage, full backup and restore. Evidence: Roundtrip proof with integrity checks.

## 8. Next review and delivery controls
Round 2: refine each FR into detailed business rules, input constraints, edge cases, data requirements, measurable acceptance criteria and tests. Review user flows/UI, select architecture, execute the two feasibility spikes before committing to full implementation; deployment spike may run earlier to reduce risk. Define implementation sequence and dependencies after review. Maintain one shared requirement baseline, track changes by ID, and do not add scope silently. Every installable release must protect existing real user data.

## 9. Baseline notes
English is used for the Codex-facing artifacts. Requirement IDs and draft verification checks are newly assigned for review; they are not independently approved detailed specifications. No catalog assets, APK, technical validation or implementation are delivered in this baseline. D-021 is confirmed as partial MVP: retain necessary metadata, defer full version management UI/rollback. Suggested seed counts are not quotas.

**v1.1 (2026-12-11):** Added OI-11 to OI-21 from baseline review (conflicts, ambiguities, FR-034/FR-053 duplication). No requirements changed.
