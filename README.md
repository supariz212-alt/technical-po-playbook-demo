# Technical PO Playbook – Demo Repository

This repository demonstrates how a Technical Product Owner converts a client discovery conversation into a structured, developer-ready Azure DevOps backlog.

It is organized as a complete end-to-end example based on a realistic scenario: integrating Google Workspace Sheets data into a .NET web application with role-based access for Managers and Directors.

---

## Contents

| File | Description |
|---|---|
| `01-discovery-transcript.md` | A realistic client discovery meeting transcript with post-call notes and logged assumptions |
| `02-user-stories.md` | 5 fully structured user stories with business objectives, acceptance criteria (Given/When/Then), edge cases, non-functional requirements, dependencies, and definition of done |
| `03-backlog-export.json` | Azure DevOps-style backlog export in JSON format including Epic, User Stories, priorities, story points, sprint assignments, and dependency links |
| `04-from-conversation-to-backlog.md` | A walkthrough document explaining the thinking process: how ambiguity was resolved, how conflated features were separated, and how edge cases became requirements |

---

## What This Demonstrates

- How to run a discovery session that surfaces real requirements, not just stated requests
- How to identify and document assumptions before writing a single story
- How to sequence backlog by dependency rather than gut feel
- How to write acceptance criteria that can actually be tested
- How to handle template drift and other real-world data messiness in backlog decisions

---

## Tech Stack Referenced

- .NET (web application backend)
- Google Cloud Platform (Sheets API, Drive API, Secret Manager)
- Google Workspace (Shared Drive, OAuth SSO)
- Azure DevOps (backlog and sprint management)

---

*This is a demonstration artifact. Names and scenarios are fictional.*
