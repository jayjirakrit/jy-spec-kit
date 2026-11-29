# Feature Specification: Standardize Skill Metadata and Structure

| Feature Branch | Created | Status | Owner |
|---|---|---|---|
| `001-standardize-skill-metadata` | 2026-11-29 | ✅ Closed (delivered in 0.4.1) | Jirakrit |

**Input**: User description: "Review existing skills in the jy-sdd plugin. Update skills description to
have same function and improve format and consistency across every skill, using Anthropic's skill best
practices. Reduce each description to one line starting with 'Use when …' and move the detail into the
skill body."

---

## 💼 Business Context

### Current State

The plugin ships four skills that a team runs in order: set up a repo, check the setup, write the
specification documents, then build the code. Each skill has a short summary that the assistant reads
to decide when to offer it, and a body that tells it what to do.

### Problem / Opportunity

- The summaries were long paragraphs mixing what a skill does, when to use it and its limits, and
  each was worded differently.
- Some summaries contained characters that stricter readers of the skill header reject, so a skill
  could fail to load in some tools.
- The bodies used different section layouts and step naming (lettered steps in one skill, numbered
  in another, an unnumbered review gate in a third), so moving between skills meant relearning the
  layout.
- One skill listed rules meant for the coordinator under the rules handed to engineers, so engineers
  received instructions that were not theirs.
- Small mismatches with the project's own docs: one review gate had no name although the docs call
  it GATE 3, and a suggested commit tag did not match the configured tags.

### Desired Outcome

Every skill opens with a one-line summary that starts "Use when …", and follows the same layout,
so a reader or the assistant can find the purpose, input, rules, steps, report and finish criteria
in the same place in every skill. Behaviour is unchanged.

---

## 📈 Business Value

### Before / After

| Situation | Before | After |
|---|---|---|
| Deciding which skill to run | Read a 400+ character paragraph per skill | Read one "Use when …" line per skill |
| Loading the skill in stricter tools | Summary could be rejected | Summary always loads |
| Following a skill's steps | Four different layouts and step schemes | One layout, numbered steps, named gates |
| Engineer instructions | Included coordinator-only rules | Only the rules an engineer needs |

---

## 📐 Scope

### In Scope

- The summary and body layout of all four skills: setup, health check, documentation half, code half.
- Fixing the misplaced rules, the unnamed gate and the mismatched commit tag found during review.
- Recording the change in the changelog and the plugin version.

### Out of Scope

- Any change to what a skill does, which agents it calls, or the order of its steps.
- Turning off automatic starting of skills by the assistant (offered as a follow-up, not applied).
- The specialist agents' own summaries.

---

## 👤 User Stories & Acceptance Scenarios

### US1: Pick the right skill at a glance · 🔴 P1

**As a** plugin user, **I want** each skill's summary to be one line saying when to use it **so
that** I and the assistant choose the right skill without reading paragraphs.

**Why P1**: The summary is what decides whether a skill is offered at all.

**Independent test**: Read the four summaries; each is one line starting "Use when …".

| ID | Given | When | Then |
|---|---|---|---|
| US1.AS1 | The four skills | A user lists them | Each summary is one line beginning "Use when" |
| US1.AS2 | The detail removed from a summary | A user opens that skill | The same detail appears at the top of its body |
| US1.AS3 | Any skill header | A strict reader loads it | It loads without error |

---

### US2: One layout across skills · 🟠 P2

**As a** maintainer, **I want** every skill to use the same sections and step naming **so that** I
can review and change any skill without relearning its structure.

**Why P2**: Consistency lowers the cost of every later edit.

**Independent test**: Open each skill; sections appear in the same order and steps are numbered.

| ID | Given | When | Then |
|---|---|---|---|
| US2.AS1 | Any skill | A maintainer opens it | It has a title, purpose, rules or preconditions, numbered steps, a completion report and a finish checklist |
| US2.AS2 | A human review gate | It is referenced in a skill | It is named GATE 1, 2 or 3, matching the project docs |

---

### US3: Engineers get only their rules · 🟡 P3

**As an** engineer agent, **I want** the instructions handed to me to contain only engineer rules
**so that** I don't act on coordinator-only rules.

**Why P3**: Lower risk than the above, but a correctness fix found in review.

**Independent test**: Read the rules the code-half skill passes to engineers; no routing,
dependency or report-handling rules appear there.

| ID | Given | When | Then |
|---|---|---|---|
| US3.AS1 | The code-half skill | It dispatches an engineer | The engineer rules cover testing only; routing and report handling sit with the coordinator |

---

## ⚠️ Edge Cases

| ID | Situation | Expected behavior |
|---|---|---|
| EC-1 | The health check scans skills for framework-specific words | No new hits are introduced |
| EC-2 | A skill takes no input (health check) | It has no input section rather than an empty one |

---

## 📋 Requirements

### Functional Requirements

| ID | Requirement | Traces to |
|---|---|---|
| FR-001 | Each skill summary MUST be a single line starting "Use when" | US1 |
| FR-002 | Detail removed from a summary MUST be kept in that skill's body | US1 |
| FR-003 | Skill headers MUST load in strict readers | US1 |
| FR-004 | All skills MUST share one section order and numbered steps | US2 |
| FR-005 | Review gates MUST be named GATE 1, 2, 3 as in the project docs | US2 |
| FR-006 | Engineer instructions MUST contain only engineer rules | US3 |
| FR-007 | Each skill's behaviour MUST stay the same | US1, US2, US3 |

---

## 🎯 Success Criteria

| ID | Outcome | Target / how measured | Result |
|---|---|---|---|
| SC-001 | Summary length | One line each, all under 140 characters | ✅ 110-132 characters |
| SC-002 | Header validity | All four headers load in a strict reader | ✅ Pass |
| SC-003 | Framework-word check | No hits outside the setup and health-check skills | ✅ Pass |
| SC-004 | Behaviour | No step, agent or gate added or removed | ✅ Reviewed |

---

## 🚨 Risks

| Risk | Probability | Impact | Mitigation |
|---|---|---|---|
| Shorter summaries make the assistant offer a skill less often | Low | Med | Skill names stay descriptive; purpose bullets open every body |

---

## 📝 Assumptions

- Anthropic's skill guidance applies: summaries say when to use the skill, no tag-like characters,
  short bodies with numbered workflows and checklists.
- No other file quotes the old summaries word for word.

---

## ✅ Closure

| Item | Outcome |
|---|---|
| Delivered | All four skills updated; changelog entry and plugin version 0.4.1 |
| Fixes found in review | Engineer rules separated from coordinator rules; review gate named GATE 3; setup's suggested commit tag aligned with configured tags; header characters that strict readers reject removed |
| Deferred | Preventing the assistant from starting the setup and code-half skills on its own (follow-up decision) |
| Closed | 2026-11-29 |
