# Feature Specification: [FEATURE NAME]

| Feature Branch | Created | Status | Owner |
|---|---|---|---|
| `[###-feature-name]` | [DATE] | Draft | [name / team] |

**Input**: User description: "$ARGUMENTS"

> **How to read this spec.** Business context and scope come first, then user stories with
> their acceptance scenarios, then the requirements and how success is measured. Everything is
> written in business language: "the system", "the user", "the record". No frameworks, APIs,
> file paths, database tables or tool names.
>
> **Language rule (for the author).** If a requirement, acceptance scenario, constraint or risk
> can't be stated without a technical name, it is a design decision. Leave it out here; the
> plan/design captures it. Two things must still come through in business terms:
> (1) **traceability**: if something must be auditable ("every adjustment can be traced to who
> approved it"), keep that as a Non-Functional Requirement; (2) **operational risk**: if leaving
> out a technical detail also hides a risk ("could break an existing report another team uses"),
> restate the risk under Risks.

<!--
  ID conventions. Downstream artifacts (plan, test-design, tasks, analyze) reference these IDs,
  so keep them stable and in spec order:
    US<n>        user story, with priority P1/P2/P3 (P1 = MVP)
    US<n>.AS<m>  acceptance scenario m of story n
    EC-<n>       edge case
    FR-###       functional requirement
    NFR-###      non-functional requirement (optional)
    SC-###       success criterion
  Delete every bracketed placeholder and every optional section that doesn't apply.
-->

---

## 💼 Business Context *(mandatory)*

### Current State

<!-- What exists today: the baseline people work with. -->

[e.g., "Accounting staff calculate each employee's annual benefit by hand in a spreadsheet."]

### Problem / Opportunity

<!-- What is wrong with the current state, or what new opportunity has come up. -->

[e.g., "Manual calculation takes two days each month-end and errors are found only after payout."]

### Desired Outcome

<!-- The target state once delivered: what success looks like. -->

[e.g., "Staff upload the month's data and get a correct, ready-to-file benefit summary in minutes."]

<!--
  speckit-clarify inserts "## Clarifications" (with "### Session YYYY-MM-DD") right here,
  after Business Context. Don't add it by hand.
-->

---

## 📈 Business Value

### Before / After

| Situation | Before | After |
|---|---|---|
| [e.g., Month-end benefit run] | [Current pain point] | [Concrete outcome once delivered] |

### Why Now *(optional)*

<!-- One short paragraph: the trigger or urgency. Delete if there is none. -->

<details>
<summary>🖼️ Visualization (optional; delete if not used)</summary>

<!-- A before → after workflow, a context sketch (where the feature sits for the user), or a
     use-case table (Actor | Action | Outcome). ASCII first; mermaid only when ASCII gets too dense.
     Business view only: no system components. -->
```
[ASCII before → after, or context sketch]
```

</details>

---

## 📐 Scope *(mandatory)*

### In Scope

- [What this iteration delivers]

### Out of Scope

- [What is explicitly excluded, and why]

---

## 👤 User Stories & Acceptance Scenarios *(mandatory)*

<!--
  Order stories by priority. Each story must be INDEPENDENTLY TESTABLE: if only that story is
  built, it is still a usable slice that delivers value (US1 alone is the MVP). Tasks are
  grouped by these stories, one phase per story in priority order.
-->

### US1: [Brief Title] · 🔴 P1

**As a** [role], **I want** [capability] **so that** [benefit].

**Why P1**: [The value, and why it ranks here]

**Independent test**: [How to check this story on its own, e.g., "Upload a sample month and confirm the summary matches the hand-calculated figures"]

| ID | Given | When | Then |
|---|---|---|---|
| US1.AS1 | [initial state] | [action] | [expected, observable outcome] |
| US1.AS2 | [initial state] | [action] | [expected, observable outcome] |

---

### US2: [Brief Title] · 🟠 P2

**As a** [role], **I want** [capability] **so that** [benefit].

**Why P2**: [The value, and why it ranks here]

**Independent test**: [How to check this story on its own]

| ID | Given | When | Then |
|---|---|---|---|
| US2.AS1 | [initial state] | [action] | [expected, observable outcome] |

---

### US3: [Brief Title] · 🟡 P3

**As a** [role], **I want** [capability] **so that** [benefit].

**Why P3**: [The value, and why it ranks here]

**Independent test**: [How to check this story on its own]

| ID | Given | When | Then |
|---|---|---|---|
| US3.AS1 | [initial state] | [action] | [expected, observable outcome] |

<!-- Add more stories as needed, each with a priority. -->

---

## ⚠️ Edge Cases *(mandatory)*

<!-- Boundary conditions, bad input, missing data, and what the user sees in each case. -->

| ID | Situation | Expected behavior |
|---|---|---|
| EC-1 | [e.g., The uploaded file has no rows for the selected month] | [e.g., The user is told no data was found; nothing is calculated] |
| EC-2 | [Error scenario] | [What the user sees / what the system does] |

---

## 📋 Requirements *(mandatory)*

### Functional Requirements

<!--
  One testable capability per row, phrased "System MUST …" / "Users MUST be able to …".
  "Traces to" names the stories/edge cases it serves. Use at most 3
  [NEEDS CLARIFICATION: question] markers, and only where scope, security/privacy or user
  experience really depends on the answer. Otherwise make a reasonable guess and record it
  under Assumptions.
-->

| ID | Requirement | Traces to |
|---|---|---|
| FR-001 | System MUST [specific capability] | US1 |
| FR-002 | Users MUST be able to [key interaction] | US1, US2 |
| FR-003 | System MUST [behavior] for [NEEDS CLARIFICATION: question] | US3, EC-1 |

### Non-Functional Requirements *(optional)*

<!-- Quality obligations in business terms: speed users notice, data privacy, audit trail,
     availability, accessibility, language/locale. Delete if none apply. -->

| ID | Category | Requirement |
|---|---|---|
| NFR-001 | [Performance] | [e.g., "Results appear within 10 seconds for a typical month's data"] |
| NFR-002 | [Traceability] | [e.g., "Every calculated figure can be traced back to the input row it came from"] |

### Key Entities *(include if the feature involves data)*

| Entity | What it represents | Key information / relationships |
|---|---|---|
| [Entity 1] | [Business meaning] | [Attributes in business terms; links to other entities] |

---

## 🎯 Success Criteria *(mandatory)*

<!-- Measurable and technology-agnostic: time, volume, accuracy, task completion, business impact. -->

| ID | Outcome | Target / how measured |
|---|---|---|
| SC-001 | [e.g., Staff complete the month-end benefit run] | [e.g., In under 10 minutes, down from 2 days] |
| SC-002 | [e.g., Calculation accuracy] | [e.g., 100% match against the hand-checked sample month] |

---

## 🔒 Constraints *(optional)*

<!-- Limits on the solution space set by the business: regulation, calendar/currency conventions,
     deadlines, who may see what. Not implementation ideas. -->

- [Business or regulatory limit]

## 🔗 Dependencies *(optional)*

- **Hard (blocks delivery):** [Must exist before this can ship]
- **Soft (affects completeness):** [Preferred but not blocking]

## 🚨 Risks *(optional)*

<!-- State the business consequence (wrong payout, missed deadline, compliance exposure, a broken
     downstream report), not just what fails technically. -->

| Risk | Probability | Impact | Mitigation |
|---|---|---|---|
| [Risk and its business consequence] | Low/Med/High | Low/Med/High | [Plan] |

---

## 📝 Assumptions *(mandatory)*

<!-- Every reasonable default chosen because the description didn't say: users, scope, data,
     environment, dependencies on existing systems. -->

- [e.g., "Only accounting staff use this feature; no employee self-service"]
- [e.g., "Input data follows the existing monthly template layout"]

<details>
<summary>👥 Stakeholders (optional)</summary>

| Role | Name / Team | Interest |
|---|---|---|
| Primary users | [team/users] | [what they need] |
| Decision maker | [name] | [what they approve] |

</details>
