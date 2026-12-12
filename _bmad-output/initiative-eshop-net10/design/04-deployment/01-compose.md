---
kind: deployment
id: DEP-01
---

# Containers and compose

Source: planning doc §2.7 W0-5. Image tags are still TO VERIFY.

- Build image: `mcr.microsoft.com/dotnet/sdk:10.0`
- Runtime image: `mcr.microsoft.com/dotnet/aspnet:10.0`
- Compose file: `eShopNet10/docker-compose.yml`
- Profiles: `mock`, `sql`, `legacy`
- Secrets stay in `.env.example` only. No secret files are committed.
- SQL mode uses SQL Server in a container. Storefront and NTier keep separate databases (DEC-004).

Exit: `docker compose --profile mock up` leaves every health check green.

This command cannot run on this machine until the Docker daemon is up and the .NET 10 SDK is installed. See [this machine](04-this-machine.md).
