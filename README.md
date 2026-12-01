<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">vgi-us-soccer</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-us-soccer/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-us-soccer/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-us-soccer/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-us-soccer?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/us-soccer/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-us-soccer</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

MLS, NWSL, MLS NEXT Pro and USL standings, schedules, statistics and xG as ordinary DuckDB
tables, fetched on demand from three public, keyless sources: the official MLS Stats API, the
official NWSL Sports Data Platform, and American Soccer Analysis (xG, goals added and
salaries). It needs no credentials, and it does not rehost or persist any dataset.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/us-soccer/">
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

ATTACH 'us_soccer' AS us_soccer (
  TYPE vgi,
  LOCATION 'uvx --from git+https://github.com/Query-farm/vgi-us-soccer@v0.3.1 vgi-us-soccer'
);

-- The current MLS table contains club rows with stable identifiers.
SELECT count(*) > 0 AND count(club_id) = count(*) AS populated
FROM us_soccer.mls.current_standings;

-- FC Cincinnati lost 0-2 at home to Columbus Crew on 18 October 2026.
SELECT home_club_abbreviation, home_goals, away_goals,
  away_club_abbreviation
FROM us_soccer.mls.match('MLS-MAT-0009NL');

-- The final 2025 MLS regular-season table has 30 clubs.
SELECT count(*) AS clubs FROM us_soccer.mls.standings(season := 2025);
```

## Documentation

- **[Orchard: vgi-us-soccer](https://query.farm/products/orchard/connectors/us-soccer/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/us-soccer/#catalog): the full list of functions and tables with their arguments and columns.
- [Executed notebooks](notebooks/README.md): worked analyses using the published worker.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```sh
make check   # everything CI runs: lint, unit tests, SQL tests, metadata lint
```

## License

MIT, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
