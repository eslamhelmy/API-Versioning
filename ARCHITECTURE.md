# Architecture Summary

## Overview

This is an **ASP.NET Core 8.0 Web API** project demonstrating **URL-based API versioning** using the `Asp.Versioning` library. The solution consists of a single project (`TestApiVersioning`) that exposes versioned REST endpoints with Swagger/OpenAPI documentation for each version.

## Technology Stack

| Component       | Technology                          |
|-----------------|-------------------------------------|
| Language        | C# / .NET 8.0                       |
| Framework       | ASP.NET Core Web API                |
| Versioning      | Asp.Versioning.Mvc 8.1.0            |
| API Docs        | Swashbuckle (Swagger/OpenAPI) 6.6.2 |

## Project Structure

```
APIVersioning.sln
└── TestApiVersioning/
    ├── Program.cs                          # Entry point & middleware pipeline
    ├── Controllers/
    │   ├── V1/WeatherForecastController.cs # v1 endpoint
    │   └── V2/WeatherForecastController.cs # v2 endpoint
    ├── WeatherForecast.cs                  # V1 response model
    ├── WeatherForecastV2.cs                # V2 response model
    ├── appsettings.json                    # Configuration
    └── Properties/launchSettings.json      # Launch profiles
```

## Versioning Strategy

The project uses **URL segment versioning**, where the API version is embedded in the route path:

- **V1**: `GET /v1/weatherforecast`
- **V2**: `GET /v2/weatherforecast`

Key configuration (in `Program.cs`):

- `UrlSegmentApiVersionReader` extracts the version from the URL path.
- Default version is `1.0` when unspecified.
- Supported versions are reported in response headers.

Each version has its own controller (namespaced under `V1`/`V2`) annotated with `[ApiVersion("1.0")]` or `[ApiVersion("2.0")]`, and its own response model. This allows **breaking changes** between versions (e.g., `Date` in V1 was renamed to `TemperatureDate` in V2).

## Application Pipeline

```
WebApplication.CreateBuilder
  ├── AddControllers()
  ├── AddApiVersioning()          → URL segment reader, default v1.0
  │   └── AddApiExplorer()        → Swagger version grouping
  ├── AddSwaggerGen()             → Separate docs for v1 and v2
  └── Build()

Middleware:
  ├── UseSwagger()                (Development only)
  ├── UseSwaggerUI()              (Development only, with v1/v2 docs)
  ├── UseAuthorization()
  └── MapControllers()
```

## Design Patterns

- **MVC Controller pattern** -- Controllers inherit `ControllerBase` and are annotated with `[ApiController]`.
- **Constructor injection** -- `ILogger<T>` is injected into each controller.
- **Model-per-version** -- Separate DTO classes (`WeatherForecast`, `WeatherForecastV2`) allow independent evolution of each API version's contract.
- **Namespace-based organization** -- Controllers are separated into `V1`/`V2` namespace folders, keeping versioned code physically isolated.

## API Documentation

Swagger UI is served at `/swagger` during development with separate documents:

| Document | Path                        |
|----------|-----------------------------|
| V1       | `/swagger/v1/swagger.json`  |
| V2       | `/swagger/v2/swagger.json`  |

## Running the Application

The default launch profile starts the API at `http://localhost:5238` and opens the Swagger UI.
