# Dashboard authoring

How to build a dashboard, reuse one that already exists, and keep ownership clear.

## Starting from a template

Templates ship with a tile layout and a set of placeholder metrics. Pick a template
from **New dashboard → Start from template**, then map each placeholder to a column
in your data source.

## Cloning an existing dashboard

Before building from scratch, search the workspace gallery. Cloning copies the layout
and the filter defaults but not the schedules attached to the original.

1. Open the dashboard you want to reuse.
2. Select **⋯ → Duplicate to workspace**.
3. Rename the copy and swap the data source if needed.

## Ownership and maintenance status

Every dashboard carries an owner and one of three statuses:

- **Maintained** — the owner has confirmed it in the last 90 days.
- **Unmaintained** — no confirmation in 90 days; the header shows a warning banner.
- **Archived** — hidden from the gallery, still reachable by direct link.

Set the status from the dashboard header. New members should filter the gallery to
**Maintained** before they build anything new.

## Maintenance confirmation

Every 90 days, the dashboard owner is prompted to confirm that the dashboard is
still maintained. If they do not confirm, its status changes to **Unmaintained**
until they act. To transfer responsibility, use the ownership control in the
dashboard header to assign a new owner.

## Filters

- Tile filters apply to a single tile.
- Dashboard filters apply to every tile that shares the filtered column.
- Filter defaults are saved with the dashboard and travel with a clone.

## Publishing

Draft dashboards are visible only to their owner. Publishing moves a dashboard into
the workspace gallery and makes it eligible for scheduled delivery.

## Duplicate detection

When a new dashboard uses the same data source and more than half the same columns as
an existing one, the editor shows a link to the existing dashboard before publishing.
The author can dismiss the notice, but the link is recorded on both dashboards so
teams can see where the overlap came from.
