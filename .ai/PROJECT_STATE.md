# Project state

- **Completed phase:** Real EF-backed Content Source Management API.
- **Current goal:** Review and approve CommodityRadar MVP Slice 1 before implementation.
- **Implemented:** Domain and Application foundations, API and Worker skeletons, PostgreSQL `AppDbContext`, Fluent API configurations, EF repositories, Infrastructure DI registration, and the `InitialPostgreSql` baseline migration.
- **Persistence decision:** PostgreSQL for development and production using Npgsql and EF Core.
- **Database update:** The PostgreSQL baseline is ready to apply to a new database. Existing SQL Server data requires a separate import.
- **Seed implementation:** Development API startup creates only missing channel types, uses non-routable placeholders, and does not overwrite existing channels.
- **Management APIs:** Channel and Content Source management now use EF Core repositories and PostgreSQL.
- **CommodityRadar:** Integration decision and Domain design are documented. MVP Slice 1 proposes item, variant, source, raw observation, and normalized record only; no implementation exists yet.
- **Not implemented yet:** Production seeding, real Telegram identifiers, production database configuration, authentication, Telegram integration, AI integration, scraping, real job pipelines, real publishing orchestration, and frontend.
