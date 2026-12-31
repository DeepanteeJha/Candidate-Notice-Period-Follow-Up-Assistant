# Candidate Notice Period Follow-Up Assistant

**Created by Deepantee Jha**

## Project overview
A recruitment automation proof of concept built with Microsoft Power Automate Desktop, Excel and Gmail to streamline post-offer candidate engagement. It prepares a follow-up email draft when a candidate reaches the midpoint of their notice period.

## Business problem
Recruiters often spend time checking notice-period progress and preparing repetitive follow-up emails after offer acceptance.

## Solution
Excel calculates an estimated joining date and a midpoint follow-up date from the entered offer acceptance date and notice period. Power Automate reads the first candidate record, compares the follow-up date with the current local system date and generates a personalised Gmail draft only if the dates match. The recruiter reviews the draft before sending.

| Notice period | Follow-up milestone |
| --- | --- |
| 30 days | Day 15 |
| 60 days | Day 30 |
| 90 days | Day 45 |

These are configurable business rules, not statutory notice-period requirements. Estimated joining dates assume the notice period starts on the entered acceptance date.

## Tools and skills
- Microsoft Power Automate Desktop: Excel actions, variables, IF condition, browser automation and UI interaction
- Microsoft Excel: structured candidate data and date formulas
- Google Chrome and Gmail: draft preparation using an existing signed-in browser session

## Workflow
1. Launch Excel and read cells A2:H2.
2. Display the extracted candidate details.
3. Retrieve today's date (system time zone, date only).
4. Compare the scheduled follow-up date with today's date.
5. If equal, attach to Gmail in Chrome, open Compose, enter the recipient, populate the subject and insert the role-specific email body.
6. If unequal, skip the email actions.

## Validation
| Test scenario | Result |
| --- | --- |
| Read the 30-day demo candidate from Excel | Passed |
| Follow-up due on 31 Dec 2026 | Draft generated |
| Follow-up changed to 1 Jan 2027 | No draft generated |
| Recipient, subject and dynamic job title | Verified in the successful draft |

## Project evidence
The following photos are from the actual local prototype and are cropped/redacted for privacy.

**Workflow: data extraction and date condition**

![Workflow start](01_Workflow_Start.png)

**Workflow: conditional email actions**

![Conditional actions](02_Workflow_Conditional_Actions.png)

**Date-validation configuration**

![Date condition](03_Date_Condition.png)

**Successfully generated Gmail draft**

![Draft with recipient redacted](04_Generated_Draft.png)

[Download the sample Excel tracker](Sample_Candidate_Tracker.xlsx)

## Business value
The workflow demonstrates how date-based automation can improve follow-up consistency and reduce repetitive email drafting, while retaining recruiter oversight. No quantified time savings were measured.

## Current scope and limitations
- Manual desktop execution; not a scheduled or cloud-hosted service.
- Processes the first data row only; sample Excel includes 30/60/90-day examples, but end-to-end testing was performed on the 30-day record.
- Creates drafts rather than automatically sending emails.
- Requires a signed-in Gmail session, Chrome extension and compatible screen layout.
- Does not track sent status or prevent repeated drafts; no ATS integration.
- The public repository contains documentation, evidence and dummy data, not an executable flow.

## Author
**Deepantee Jha** — Talent Acquisition Professional with 12+ years of experience.

Independent recruitment automation portfolio project.
