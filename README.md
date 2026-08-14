Internal documentation for Northwind Analytics, a dashboard product for operations teams.

| Doc | What it covers |
| --- | --- |
| [Data sources](./data-sources.md) | Connecting warehouses, who can connect them, refresh behaviour |
| [Dashboard authoring](./dashboard-authoring.md) | Building, cloning, publishing, and owning dashboards |
| [Scheduled reports](./scheduled-reports.md) | Sending a saved view on a fixed schedule |

Each page is reviewed once per quarter. If a page has not been reviewed in the last
quarter, open an issue rather than editing it silently, so that the review history
stays accurate.

These docs are written for teams rolling Northwind out company-wide. Keep every
page task-first: what the reader is trying to do, then the steps, then the limits.

## Conventions

- One H1 per page, sentence case for headings.
- Steps are numbered; options and limits are bulleted.
- Write in present tense and address the reader as "you".
- Any behaviour that differs between personal and workspace scope must say so explicitly.

## Filter context

Every scheduled report stores the filter set that produced it and prints it in the
report header, so recipients can reproduce the numbers they see.
