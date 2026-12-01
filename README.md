<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">Query Grafana Dashboards, Alerting and Data Sources With SQL in DuckDB</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-grafana/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-grafana/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-grafana/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-grafana?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/grafana/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-0BSD-blue" alt="License: 0BSD"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-grafana</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

Grafana knows which dashboards exist, what every panel queries, who changed what, which
alerts fire and where they are routed, but it only shows you one screen at a time. This
worker turns the **Grafana HTTP API** (Grafana OSS, Enterprise and Grafana Cloud) into SQL
tables in DuckDB, so you can audit, inventory and join all of it, and run **any Grafana
data source query** from SQL through Grafana itself.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/grafana/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/products/orchard/orchard-banner-dark.png">
      <img src="https://query.farm/media-kit/products/orchard/orchard-banner-light.png" alt="Documentation and hosting on Orchard: every function and table with runnable examples; run it yourself or let Query.Farm host it" width="640">
    </picture>
  </a>
</p>

## Quick start

```sql
SET allow_extension_repositories = 'allowed';

CREATE EXTENSION REPOSITORY IF NOT EXISTS query_farm
    WITH PREFIX 'https://duckdb-extensions.query.farm';

INSTALL vgi FROM query_farm;
LOAD vgi FROM query_farm;

ATTACH 'grafana' AS grafana (
  TYPE vgi,
  LOCATION 'github-auto://Query-farm/vgi-grafana'
);

-- How many dashboards each folder holds
SELECT folder_path, count(*) AS dashboards
FROM grafana.main.dashboards
GROUP BY folder_path
ORDER BY dashboards DESC, folder_path;

-- The folder tree as paths
SELECT folder_path, depth FROM grafana.main.folders ORDER BY folder_path;

-- Which visualizations are used most
SELECT type, count(*) AS panels
FROM grafana.main.panels
WHERE type <> 'row'
GROUP BY type
ORDER BY panels DESC, type;
```

## Secrets and configuration

Every table reads a DuckDB secret of type `grafana`:

| Field | Meaning |
|---|---|
| `BASE_URL` | Grafana root, e.g. `https://grafana.example.com`, `https://acme.grafana.net`, or `https://example.com/grafana` when served from a sub-path. Must not contain `user:password@`. |
| `TOKEN` | Service account token or API key, sent as `Authorization: Bearer …`. Redacted. |
| `USERNAME` / `PASSWORD` | Basic auth (used when no `TOKEN` is set). Password redacted. |
| `ORG_ID` | Sent as `X-Grafana-Org-Id`: read another organization than the credential's current one. |
| `PAGE_SIZE` | Page size for paged endpoints (search, users, teams, service accounts, library panels, annotations); default 1000. |

```sql
-- Grafana Cloud with a service account token
CREATE SECRET cloud (TYPE grafana, BASE_URL 'https://acme.grafana.net', TOKEN 'glsa_...');
-- Self-hosted, second organization, basic auth
CREATE SECRET partner (TYPE grafana, BASE_URL 'https://grafana.internal', USERNAME 'auditor', PASSWORD '...', ORG_ID '2');

-- Several Grafanas at once: one ATTACH per instance, each naming its secret.
ATTACH 'grafana' AS cloud (TYPE vgi, LOCATION '...', secret_name 'cloud');
ATTACH 'grafana' AS partner (TYPE vgi, LOCATION '...', secret_name 'partner');
SELECT * FROM cloud.main.dashboards UNION ALL BY NAME SELECT * FROM partner.main.dashboards;

-- The table functions also take secret_name := directly.
SELECT * FROM grafana.main.search(query := 'latency', secret_name := 'partner');
```

With more than one `grafana` secret and no `secret_name`, DuckDB picks one of them, so name
the secret explicitly. Credentials are read from the secret on every request and never enter
table-function state, logs or error messages. Measured against Grafana 12.1.1 with default roles,
a **Viewer** service account token reads every table except `dashboard_versions` (needs
Editor), `users`, `teams`, `team_members` and `service_accounts` (need org Admin), and gets
only its current org from `orgs` (listing every org needs a server admin). Custom RBAC
roles or other Grafana versions can differ.
Requests that get 429, 502, 503 or 504 are retried with exponential backoff, honouring
`Retry-After`; other errors carry the HTTP status and Grafana's message.

## Documentation

- **[Orchard: Query Grafana Dashboards, Alerting and Data Sources With SQL](https://query.farm/products/orchard/connectors/grafana/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/grafana/#catalog): the full list of functions and tables with their arguments and columns.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```sh
make check   # everything CI runs: lint, unit tests, SQL tests, metadata lint
```

## License

0BSD, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
