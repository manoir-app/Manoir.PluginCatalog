# Manoir.DailyLife

The main "smart life" part of MaNoir: the **Today** (`Aujourd'hui`) home, what matters right now.

It is the first application domain of the MaNoir navigation (`today`). Gaia installs it with the minimum services, like the Platform, it cannot be uninstalled, and `/` leads to its home page (`/today/home`).

It owns the daily-life business truth (what is not owned by another domain), its public contracts, its API, and its admin UI. The Today home may show what other domains expose (agenda, house alerts, meals...), but only through their public APIs, clients, or messages.

## Repository Layout

```text
/
  apps/
    MaNoir.DailyLife.Api/          API controllers, mounted in the admin UI host under /v1.0/dailylife
    MaNoir.DailyLife.AdminUi/      .NET host of the admin UI (also publishes the plugin descriptor)
  packages/
    MaNoir.DailyLife/              domain logic and the plugin descriptor
    MaNoir.DailyLife.Contracts/    public contracts
  ui/
    MaNoir.DailyLife.AdminUi.Front/  React front (Kit @manoir-app/core-admin-ui-kit)
  tests/
    MaNoir.DailyLife.UnitTests/
  deploy/docker-compose.yml        deployed by Gaia
  manoir.plugin.yaml               source of the plugin catalog entry
```

## Endpoints

- `GET /v1.0/dailylife/today`: the current day in the installation's time zone (date, local time, part of the day).

## Build

```bash
dotnet build Manoir.DailyLife.slnx
dotnet test tests/MaNoir.DailyLife.UnitTests/MaNoir.DailyLife.UnitTests.csproj
cd ui/MaNoir.DailyLife.AdminUi.Front && npm ci && npm run build
```

The `build` workflow publishes the `ghcr.io/manoir-app/manoir-dailylife-adminui` image (`:dev` from `dev`, `:latest` from `main`) and, on `main`, the catalog entry (it needs the `PLUGIN_CATALOG_TOKEN` secret).
