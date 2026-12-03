# OpsDemo

## Description

OpsDemo is an ASP.NET Core web application that demonstrates request logging, file-based logging, health checks, and basic operational diagnostics.

## Features

- Built-in ASP.NET Core logging.
- Request logging through middleware.
- Persistent logging to `logs/app.log`.
- HTTP request paths and status codes.
- Request processing durations.
- Health check endpoint.
- Application version information.
- UTC timestamps.
- Available disk space monitoring.

## Running the Application

1. Clone the repository.
2. Open the project in Visual Studio or a terminal.
3. Ensure the .NET SDK is installed.
4. Run `dotnet run`.
5. Open the localhost URL displayed in the terminal.
6. Navigate to `/health` to view application health information.

## Sample Health Check JSON

```json
{
  "status": "Healthy",
  "appVersion": "1.0.0",
  "timestamp": "2026-12-03T00:32:39.1581647Z",
  "diskFreeBytes": 206958481408
}
```

## Sample Log Entries

Logs are written to `logs/app.log`.

```text
2026-12-03T00:30:36.7789421Z GET / 200 5ms
2026-12-03T00:30:36.8085579Z GET /favicon.ico 404 0ms
2026-12-03T00:31:45.1872739Z GET / 200 0ms
2026-12-03T00:32:16.7950330Z GET / 200 0ms
2026-12-03T00:32:39.1704162Z GET /health 200 17ms
```

## Screenshot

![Application Output](screenshots/Output1.png)