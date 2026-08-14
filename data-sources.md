# Data sources

A data source is a connection between Northwind and a warehouse, database, or file store.
Every dashboard tile reads from exactly one data source.

## Supported sources

- Postgres
- BigQuery
- Snowflake
- CSV upload

## Who can connect a source

Today only workspace admins can add a new data source. Analysts request one from
**Workspace settings → Data sources → Request access**, and the request lands in the
admin queue. Admins see pending requests in the workspace inbox.

## Connecting a warehouse

1. Go to **Workspace settings → Data sources**.
2. Select **New source** and pick the source type.
3. Paste the connection string and the read-only credentials.
4. Run **Test connection**, then save.

## Refresh behaviour

- Each source refreshes on its own interval; the default is 15 minutes.
- A manual refresh is available from the source detail page and is rate limited to
  once per minute.
- Failed refreshes retry three times, then the source is marked **stale** and every
  tile that reads from it shows the last successful timestamp.

## Limits

- 25 data sources per workspace.
- Credentials are stored encrypted and are never shown again after saving.

## Source retirement

A data source with no active tiles for 60 days is flagged for retirement. Retiring a
source keeps its query history for audit but blocks new tiles from selecting it, and
any admin can restore it from the source detail page within 30 days.
