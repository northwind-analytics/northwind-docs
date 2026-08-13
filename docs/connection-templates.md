# Connection templates

A connection template lets an admin vet a warehouse once so that analysts can create
data sources from it without waiting for a review.

## Why templates exist

Today every new data source needs an admin, and new teams stall on day one waiting
for that approval. Templates move the review to the warehouse level instead of the
per-source level.

## Publishing a template

1. Go to **Workspace settings → Data sources → Templates**.
2. Select **New template** and pick a vetted connection.
3. Choose which schemas the template may expose.
4. Name the template and publish it.

Only workspace admins can publish or edit a template.

## Creating a source from a template

1. Select **New source → From template**.
2. Pick a published template.
3. Supply the schema and the table prefix.
4. Save. The source is live immediately, with no approval step.

## Access rules

- A templated source inherits the read-only credentials of its template.
- Row-level rules on the template apply to every source created from it.
- Revoking a template disables every source created from it within one refresh cycle.
- Credentials are never exposed to the analyst who creates the source.

## Limits

- 10 published templates per workspace.
- A template cannot span more than one warehouse.

## Revoking a template

Revoking a template disables every source created from it within one refresh cycle. Existing dashboards keep their layout but show a stale-source warning until an admin republishes the template or the analyst points the tile at another source.

## Revoking a template

Revoking a template disables every source created from it within one refresh cycle. Existing dashboards keep their layout but show a stale-source warning until an admin republishes the template or the analyst points the tile at another source.
