# Discovery Meeting Transcript
**Project:** Google Workspace Integration – Employee Reporting Portal  
**Date:** (Example: Week 3, Sprint 0)  
**Attendees:** Sarah M. (Client – Operations Director), Derek T. (Client – IT Lead), Alex R. (Technical Product Owner)

---

## Transcript

**Alex:** Thanks for making time today. Before we talk features, I want to make sure I understand the outcome you're trying to reach. What problem does this solve for your team today that isn't being solved?

**Sarah:** Right now, our managers have to manually pull reports from Google Sheets every Monday. They export it, paste it into a different spreadsheet, and email it to their directors. It takes each manager about 45 minutes. We have 30 managers. That's a lot of time wasted on something that should just... happen.

**Alex:** Got it. So the core pain is manual aggregation and distribution of data that already exists in Google Sheets. Is the data always in the same Sheets structure, or does each manager maintain their own format?

**Sarah:** Mostly the same. We have a template, but honestly some people have added columns or rearranged things over the years.

**Alex:** That's an important detail. So we have a "mostly standard" template but with real-world drift. Derek, how is access to those sheets controlled today? Are they all in a shared Drive, individual accounts, a Shared Drive?

**Derek:** They're in a Shared Drive under our Google Workspace org. Managers own their own files but they're all inside the same top-level folder.

**Alex:** Good. So programmatic access via a service account should be feasible without needing per-user OAuth for every manager. I want to confirm that assumption before we go further — Derek, is your org on Google Workspace Business or Enterprise?

**Derek:** Business Standard.

**Alex:** That works. Service account with Drive API scope should cover read access. Now — Sarah, when you say "report goes to directors" — is the format they need the same as what's in the sheet, or do they want something summarized? A dashboard? A PDF? An email digest?

**Sarah:** Honestly we haven't decided. The directors said they want "visibility." But I think what they actually want is to see if anyone's numbers are off. Like a flag if something is outside normal range.

**Alex:** So there are two different needs here. One is aggregation — pull the data together. The second is analysis — highlight anomalies. Those are separate features and we should build them in order rather than at the same time. Does that framing make sense?

**Sarah:** Yes, actually. Let's do aggregation first and make sure it's right before we add the smart alerts.

**Alex:** Agreed. Let me ask about delivery. How do directors want to consume this? Web portal, email, something in Google Chat?

**Sarah:** Web portal would be ideal. Something they can log into and see a dashboard.

**Alex:** Single sign-on via Google Workspace, I'd assume?

**Derek:** Yes, that's what we'd want. We don't want another set of credentials.

**Alex:** Makes sense. So authentication is Google OAuth, role-based — managers see their own data, directors see everything. Is there a level above director, like an exec who might want a company-wide roll-up?

**Sarah:** Not now. Maybe later.

**Alex:** I'll note that as a future consideration so we design data models that don't block it. Last question for today — what does "on time" look like? Is there a date this needs to be live, or is it more important that it's done right?

**Sarah:** We have a Q3 planning cycle in about 8 weeks. If we could at least show directors a working prototype by then, that would be great.

**Alex:** That's workable for a first milestone. I'll draft backlog based on what we covered today and share stories for review before our next session. I'll flag assumptions clearly so you can correct anything I got wrong.

---

## Key Discoveries (Post-Call Notes)

| # | Discovery | Impact |
|---|-----------|--------|
| 1 | Template drift across manager sheets | Parser must be resilient to column variation |
| 2 | Service account access confirmed feasible | No per-user OAuth needed for read operations |
| 3 | Aggregation and anomaly detection are separate features | Scope Phase 1 to aggregation only |
| 4 | Google OAuth SSO required | Auth story required before portal stories |
| 5 | Role model: manager vs director (exec future state) | Design data layer to support hierarchy extension |
| 6 | 8-week prototype deadline | Prioritize core data pipeline and basic dashboard |

---

## Assumptions Logged

- Google Workspace service account can be granted read access to Shared Drive without IT escalation
- Sheet structure is "mostly standard" — tolerance for minor column variation, not full schema flexibility
- No PII in scope for Phase 1 (to be confirmed)
- Directors access via web browser only (no mobile-first requirement stated)
- Anomaly detection logic is undefined — will require a separate discovery session in Phase 2
