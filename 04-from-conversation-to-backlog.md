# From Conversation to Backlog: Example Workflow
**Technical Product Owner Playbook – Phase 1 Example**

---

## Overview

This document explains how a single client discovery conversation was converted into a structured, developer-ready Azure DevOps backlog. It walks through the thinking process: what was heard, what was ambiguous, what was resolved, and why the backlog is structured the way it is.

The goal is not just to document requirements. The goal is to remove the need for developers to interpret or assume anything before they start work.

---

## Step 1: Hear the Outcome, Not the Feature

When the client said *"managers spend 45 minutes manually pulling and emailing reports every Monday,"* the instinct can be to immediately jump to solution design. That is the wrong instinct.

The right question first: **what problem does this solve?**

Answer: manual aggregation and distribution of data that already exists in a structured source. The solution space is wide. A scheduled job, a portal, an email digest, a Google Chat bot — many options could address this.

By staying outcome-focused in the first part of the call, we avoid prematurely locking into a solution that the client assumed was the only option.

**What we heard:** "Manual reports are wasted time."  
**What we documented:** Core pain = aggregation and distribution of existing structured data.

---

## Step 2: Surface the Hidden Complexity Early

The client said the template was "mostly standard." That phrase is a signal.

In requirements work, "mostly" means: there are exceptions you do not know about yet, and those exceptions will break your implementation if you assume they do not exist.

Follow-up question: *"How is the data actually structured across all 30 managers — same template or variation?"*

Answer revealed: Template drift. Column names, column order, and extra columns vary by manager.

This single discovery meant the entire parsing approach had to be designed differently. A fixed-column parser would have failed on real-world data. A header-resolution layer with normalized matching is now required.

**What the client said:** "Mostly standard template."  
**What we documented:** Template drift confirmed. Parser must resolve columns by header name, not position. Canonical field list required before build begins.

---

## Step 3: Confirm Technical Assumptions Before Backlog Is Written

Before writing a single story, three technical assumptions needed validation:

| Assumption | How It Was Confirmed | Impact If Wrong |
|---|---|---|
| Service account can access Shared Drive without per-user OAuth | Client confirmed Business Standard tier; IT lead confirmed Shared Drive structure | If wrong, auth architecture changes significantly |
| Google OAuth SSO is feasible for portal login | Explicitly confirmed with IT lead | If wrong, a separate identity service is needed |
| Data does not contain PII in Phase 1 | Not confirmed — flagged as open question | If wrong, data handling and compliance requirements apply |

Assumptions that are confirmed unlock story writing. Assumptions that are unconfirmed become blockers noted in story dependencies.

Assumptions that are never surfaced become production incidents.

---

## Step 4: Separate Features That Were Conflated

The client described two distinct capabilities in the same sentence: aggregating data and flagging anomalies.

These feel related but have very different complexity profiles:

- **Aggregation:** deterministic, well-bounded, buildable in Phase 1
- **Anomaly detection:** requires defining what "normal" means, threshold configuration, alerting logic — a separate feature with its own discovery

Mixing these into one phase would have created an undefined scope. By explicitly separating them on the call, Phase 1 becomes clearly scoped and Phase 2 has a named placeholder that requires its own discovery.

**Client's original framing:** "Directors want visibility and to see if numbers are off."  
**How it was resolved:** Two distinct features. Phase 1 = aggregation and display. Phase 2 = anomaly detection (requires separate discovery session).

---

## Step 5: Define Roles Before Writing Any Story

Every story in this backlog requires a clear actor. Before writing stories, the role model was established:

| Role | What They See | How They Authenticate |
|---|---|---|
| Manager | Their own data only | Google OAuth |
| Director | All manager data, aggregated | Google OAuth |
| Executive (future) | Company-wide roll-up | Not in scope for Phase 1 |

Noting the executive role as a future consideration — without building it — is an important backlog decision. It means the data model is designed with a hierarchy in mind, but no sprint work is allocated to it yet. This prevents future rework.

---

## Step 6: Write Stories in Dependency Order, Not Feature Order

The backlog was sequenced so that each story's dependencies are resolved before it begins:

```
Sprint 1
  ├── Story 1002: Authentication (no dependencies)
  ├── Story 1003: Service Account Ingestion (depends on IT provisioning)
  └── Story 1004: Sheet Parser (depends on 1003 + canonical field approval)

Sprint 2
  ├── Story 1005: Director Dashboard (depends on 1002, 1003, 1004 + UX wireframe)
  └── Story 1006: Manager Self-View (depends on 1002)
```

Sequencing by dependency rather than by perceived priority prevents blocked sprints. A story that looks like "quick work" but depends on an unresolved external dependency should be placed in a later sprint, not Sprint 1.

---

## Step 7: Edge Cases Are Requirements, Not Nice-to-Haves

Every story in this backlog contains explicit edge cases. These are not added as afterthoughts — they are written before development starts.

Edge cases represent the behavior of the system when assumptions break. If the system does not define behavior for these cases, developers will make a decision without business context. Sometimes they get it right. Often they do not.

Example: *What happens when a manager's email in the portal doesn't match the email on their sheet file?*

Without an edge case definition: developer guesses. Maybe they throw a 500 error. Maybe they show all data. Maybe the app crashes.

With an edge case definition: system shows empty state with an IT contact prompt. No ambiguity.

---

## Step 8: Acceptance Criteria Must Be Testable, Not Descriptive

Weak acceptance criteria:  
*"The dashboard should load quickly and show the right data."*

This cannot be tested. "Quickly" and "right" are not measurable.

Strong acceptance criteria follow the Given/When/Then format because it forces three things:
- A defined starting state (Given)
- A specific trigger (When)
- A verifiable outcome (Then)

Every acceptance criterion in this backlog is written so that a QA engineer can read it, set up the test scenario, execute it, and definitively say pass or fail. No interpretation required.

---

## Summary: What Changes When Discovery Is Done Well

| Without Structured Discovery | With Structured Discovery |
|---|---|
| Developer asks PO mid-sprint to clarify requirements | Stories are clear before sprint begins |
| Edge cases discovered during QA, extending timeline | Edge cases documented before development starts |
| Scope expands when client sees early demo | Scope is defined; Phase 2 items are named and deferred |
| Technical assumptions fail late | Assumptions are confirmed or flagged before backlog is written |
| Stories sequenced by gut feel | Stories sequenced by dependency map |

The value of a Technical Product Owner is not writing user stories. It is removing the reasons developers have to stop and ask questions.

---

*This document is part of the Technical PO Playbook Demo. See also: discovery transcript, user stories, and backlog JSON export.*
