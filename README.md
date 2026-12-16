# Gaming Telemetry — SQL Server Data Model

![SQL Server](https://img.shields.io/badge/SQL_Server-T--SQL-CC2927?logo=microsoftsqlserver&logoColor=white) ![Data Modeling](https://img.shields.io/badge/Focus-Event_%26_Relational_Data-2563eb) ![Status](https://img.shields.io/badge/Status-Development-informational)

A SQL Server database project for modeling player progression, game sessions, match results and in-game events. I built a normalized relational schema with seed data, reusable views, a match-result procedure, and SQL exercises for gameplay analytics.

This is a **database and SQL practice implementation**. The repository does not include a live game client, streaming broker, or continuously running event-ingestion service.

## Data model

The schema is organized into four areas:

| Schema | Key tables | Purpose |
| --- | --- | --- |
| `core` | Users, games, players, levels, rewards | Player identity, game membership and progression |
| `telemetry` | Matches, match-results, event-types, player-events | Structured gameplay results and events |
| `engagement` | Achievements, player-achievements, purchases, reports | Rewards, achievements and moderation |
| `infra` | Devices, regions, audit-log | Player context and auditing |

```mermaid
flowchart LR
    U[Users] --> P[Players per game]
    G[Games] --> P
    G --> M[Matches]
    P --> R[Match results]
    M --> R
    P --> E[Player events]
    M --> E
    P --> A[Achievements & rewards]
    P --> D[Devices & regions]
    R --> L[Leaderboard & match views]
    E --> L
```

Each player record represents a user's profile in a particular game. Match results capture outcome and earned XP/coins, while individual events can be associated with a player and match.

## Implemented SQL

| File | Contents |
| --- | --- |
| [`database/create-tables.sql`](database/create-tables.sql) | Database schemas, tables, PK/FK relationships and check constraints |
| [`database/insert-into.sql`](database/insert-into.sql) | Synthetic users, games, players, matches, events and achievements |
| [`database/stored-procedures.sql`](database/stored-procedures.sql) | `telemetry.sp_record_match_result`, which inserts a result and updates player XP/coins |
| [`database/views.sql`](database/views.sql) | Player leaderboard, match summary and achievement history views |
| [`database/scenarios.sql`](database/scenarios.sql) | Ranking, CTEs, recursive CTE, temporary tables, table variables and parameterized dynamic SQL exercises |
| [`database/triggers.sql`](database/triggers.sql) | Player-update audit trigger exercise |

The seed scripts populate two games and example matches, players, event types and events. These examples let me inspect the relationships and test queries without a client application.

## Example analysis questions

- Which players have the highest XP in each game?
- How much XP has each player earned from match results?
- How do match outcomes vary by game?
- Which players have earned achievements?
- What is a player's recent gameplay event history?

For example, the ranking exercise uses `DENSE_RANK()` to find leading players within each game:

```sql
WITH ranked_players AS (
    SELECT p.game_id, p.player_id, u.username, p.xp,
           DENSE_RANK() OVER (
               PARTITION BY p.game_id ORDER BY p.xp DESC
           ) AS xp_rank
    FROM core.players AS p
    JOIN core.users AS u ON u.user_id = p.user_id
    WHERE p.xp > 500
)
SELECT *
FROM ranked_players
WHERE xp_rank <= 5;
```

## Repository structure

```text
gaming-telemetry/
├── README.md
├── LICENSE
├── database/
│   ├── create-tables.sql
│   ├── insert-into.sql
│   ├── scenarios.sql
│   ├── stored-procedures.sql
│   ├── triggers.sql
│   └── views.sql
└── docs/
    ├── assumptions.md
    ├── data-dictionary.md
    ├── schema-structure.md
    ├── chens-erd.drawio
    ├── crows-erd.drawio
    └── data-model.xlsx
```

The editable ER diagrams and data dictionary document the model and its assumptions.

## Running locally

1. Create a disposable SQL Server development instance or database.
2. Review and run `database/create-tables.sql` to create `GamingTelemetry` and its objects.
3. Run `database/insert-into.sql` to load sample records.
4. Open `database/views.sql`, `stored-procedures.sql`, and `scenarios.sql` to test individual queries.
5. Review the trigger script before running it; it currently targets `telemetry.audit_log`, while the schema defines `infra.audit_log`, and the trigger's `changed_by` value does not match the audit table's user-reference semantics.

> **Development note:** The SQL examples are not a production event pipeline. Some constraints described in `docs/assumptions.md` are design intentions rather than enforced database constraints, and the procedure currently lacks an explicit transaction around its two writes.

## Planned improvements

I plan to add transactional event ingestion with idempotency checks, enforce one player profile per game and one result per match, correct audit logging, add indexes for high-volume event lookups, and build an analytics-ready event summary layer.

## Skills demonstrated

**SQL Server · T-SQL · relational data modeling · foreign keys · constraints · stored procedures · views · triggers · CTEs · window functions · event modeling · analytical SQL**

## License

See [LICENSE](LICENSE).
