# BridgeTestServer

A lightweight ASP.NET Core server used to test bridge/relay communication between clients and backend services.

## Tech
- .NET / ASP.NET Core
- C#

## Run
```bash
dotnet run
```
Requests can be exercised via the included `BridgeTestServer.http` file.

## Configuration
Settings live in `appsettings.json`. Secrets are **not** committed — use [.NET User Secrets](https://learn.microsoft.com/aspnet/core/security/app-secrets) or environment variables.
