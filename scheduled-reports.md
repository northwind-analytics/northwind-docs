# Scheduled reports

Send a saved dashboard view to a channel or an inbox on a fixed schedule.

## What a schedule contains

- Cadence: daily, weekly, or monthly
- Recipients: workspace members, email addresses, or a Slack channel
- Format: PDF, CSV, or an inline summary
- Owner: the member who created the schedule

## Creating a schedule

1. Open the dashboard you want to send.
2. Select **Share → Schedule**.
3. Choose a cadence, recipients, and a format.
4. Save. The first delivery goes out at the next matching slot.

## Editing and pausing

Schedules are listed under **Workspace settings → Deliveries**. Pausing a schedule
keeps its history; deleting it removes the delivery log as well.

## Limits

- A workspace can run up to 50 active schedules.
- A single delivery renders at most 20 dashboard tiles.
- Deliveries larger than 25 MB are sent as a download link instead of an attachment.

## Filter context

Every scheduled report stores the filter set that produced it. The report header
prints those filters so recipients can reproduce the numbers.
