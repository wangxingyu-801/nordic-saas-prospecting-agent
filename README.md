# Nordic SaaS Prospecting Agent

A scheduled AI workflow that researches Nordic B2B SaaS prospects, checks for duplicate domains, and drafts sourced outreach for human review.

## Overview

Built with Activepieces, Tavily Search, and Google Sheets. The workflow is designed to support prospect research while keeping final review with a person.

## Workflow

1. Runs weekly on Monday at 09:00 (Europe/Stockholm).
2. Searches for Sweden- or Nordic-based B2B SaaS companies and checks public sources.
3. Reads the Prospects sheet and checks the company domain for duplicates.
4. Skips a prospect if its domain is already present.
5. For a new prospect, adds one structured row with research notes and source URLs.
6. Drafts an outreach email for human review. It does not send emails.

## Validation

- **Duplicate test:** Scrive (`scrive.com`) was found in the sheet, so the agent stopped without adding another row.
- **New prospect test:** Fintower (`fintower.ai`) was added as a new row with source links and a human-review status.
- No email was sent during testing.

## Impact measurement

Time savings have not yet been measured. A useful next step is to compare the time needed for manual research with the time spent reviewing agent-produced records across several prospects.

## Limitations

This is a tested prototype. Research and email drafts should be checked by a person before use. The workflow does not send outreach automatically.# nordic-saas-prospecting-agent
A scheduled AI workflow for researching Nordic B2B SaaS prospects and drafting sourced outreach for human review
