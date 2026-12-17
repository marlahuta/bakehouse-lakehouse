# bakehouse-lakehouse
## Setup

Notebook: `notebooks/00_setup`

Creates the Unity Catalog objects for the lakehouse:

| Object | Name | Purpose |
|---|---|---|
| Catalog | `bakehouse` | Top level for all project data |
| Schemas | `bronze`, `silver`, `gold` | Medallion layers |
| Schema | `ops` | Service tables (load log) |
| Volume | `bakehouse.bronze.landing` | Raw source files land here |

- All names are set in the first cell (config). Change them there only.
- The notebook is idempotent: it uses `IF NOT EXISTS`, so it is safe to run many times.
- The last cell checks that every object exists and stops with a clear error if not.

How to run: open `notebooks/00_setup` on Serverless compute and click **Run all**.