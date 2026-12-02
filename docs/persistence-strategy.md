# Persistence Strategy

## Decision

ChannelPilot uses PostgreSQL for development and production.

## Rationale

- PostgreSQL can run alongside the .NET API and Playwright worker on an ARM64 Linux VM.
- Development and production use the same EF Core provider and migration history.

## ORM

EF Core uses Npgsql. The `AppDbContext`, Fluent API configurations, and EF repositories live in `ChannelPilot.Infrastructure`.
Application timestamps represent UTC instants. Channel-specific reporting and publishing rules can use Tehran time.

## Persistence structure

Persistence is implemented under:

`backend/src/ChannelPilot.Infrastructure/Persistence/`

Current and planned structure:

- `AppDbContext.cs`
- `Configurations/`
- `Repositories/`

EF Core migrations are stored in `backend/src/ChannelPilot.Infrastructure/Migrations/`.

## Connection strings

Set `ConnectionStrings__ChannelPilotDb` for the API, Worker, and EF CLI through the environment or your deployment secret
store. For local API and Worker runs you can also update their existing .NET user-secrets with a PostgreSQL connection
string. The EF design-time factory reads the environment variable. Example connection string format with placeholders:

```text
Host=localhost;Port=5432;Database=channelpilot;Username=channelpilot;Password=YOUR_PASSWORD
```

From the `backend` directory, apply the baseline to a new PostgreSQL database before starting the API:

```powershell
dotnet ef database update --project src/ChannelPilot.Infrastructure --startup-project src/ChannelPilot.Api
```

## Initial database scope

The PostgreSQL baseline covers:

- `TelegramChannels`
- `ContentSources`
- `ContentItems`
- `FootballNewsItems`
- `TrendNewsItems`
- `TrendSignals`
- `Novels`
- `NovelEpisodes`
- `NovelPublishingPlans`
- `PublishQueueItems`
- `PublishedPosts`

## Migration status

The PostgreSQL baseline is `InitialPostgreSql`. It creates the schema and does not copy data from the former SQL Server
database or from TelegramAggregator. Any existing SQL Server database keeps its original schema and data.

Idempotent database seeding is implemented for the three default managed channels and runs from API startup in Development only. See [Initial Seed Strategy](seed-strategy.md).
