# The Live Room — Blazor Server and SignalR on Clever Cloud

> Open the page and you join a shared room: "2 navigateurs en direct.", your browser in orbit around the Clever Cloud instance, a server heartbeat that pushes the room to every browser each second, and a button that sends a signal to everyone. A .NET 8 Blazor Server app on the **native .NET runtime** of Clever Cloud, without a Dockerfile, an add-on or a NuGet package: the room lives in the server's memory, each browser is a **SignalR** circuit over a WebSocket, and every change goes out as a small DOM diff. No business JavaScript.

![The room on desktop, run locally with two browsers connected: "2 navigateurs en direct.", visitors #1 and #2 (you) in orbit around the local instance, the heartbeat bars with a signal spike, and the log: #1 connected, #2 connected, #1 sends a signal to everyone](docs/screenshot-desktop.png)

<img src="docs/screenshot-phone.png" alt="The room on a phone, run locally with two browsers connected: title, counters, heartbeat bars and log" width="300">

**Run it yourself.** The hosted demo was taken down after the presales review (November 2026). The steps in [Deploy on Clever Cloud](#deploy-on-clever-cloud) recreate it from scratch in about 5 minutes.

## What Blazor Server and SignalR do here

| Where | Feature | What you see |
|---|---|---|
| Opening the page | Prerendered HTML, then `blazor.web.js` opens the SignalR WebSocket; a `CircuitHandler` (`Live/VisitorCircuit.cs`) sees the circuit come up | "N navigateurs en direct.", a new node "#N vous" in orbit, "#N s'est connecté" in the log of every open tab |
| Closing a tab | `OnConnectionDownAsync`: the WebSocket drop is seen at once, without waiting for the circuit to expire | "#N s'est déconnecté", the node leaves the orbit |
| Server heartbeat | A `BackgroundService` (`Live/PulseService.cs`) ticks every `PULSE_MS`; each tick re-renders every subscribed component, one SignalR message per browser | One bar per tick (updates pushed), a glowing dot from the instance to each browser, the UTC clock, the "mises à jour poussées" counter |
| "Envoyer un signal à tous" | The click travels over the WebSocket, the server updates the room (one signal every 400 ms per browser at most) and every browser receives a diff | A wave from the instance, a red spike in the bars, a line in the log of every tab |
| The room | `Live/LiveRoom.cs`, a singleton in the process memory | The same room in every tab, up to 12 nodes in orbit ("+N" beyond); empty again after each restart |
| `/counter` | An `InteractiveServer` component | A counter whose clicks are handled on the server |

**One instance, one room.** The circuits and the room live in the process memory: two instances would make two separate rooms, and there is no SignalR backplane. The app runs on exactly one instance.

To show it live: open the page in two tabs or on a phone (the title goes to 2 in both), click "Envoyer un signal à tous", close a tab ("s'est déconnecté" at once), then change the demo variables and restart:

```bash
clever env set ROOM_NAME "Video shoot"
clever env set PULSE_MS 300                 # faster heartbeat
clever env set ANNOUNCEMENT "Maintenance tonight"
clever restart                              # circuits are lost: Blazor offers to reload, as expected
```

## Deploy on Clever Cloud

You need [clever-tools](https://www.clever.cloud/developers/doc/cli/) (`clever login` done) and the ID of the organisation that will own the resources (`orga_…`, shown in the Console). Run the commands from the repo root: `clever create` links the folder to the new app.

```bash
# 1. The app and its size: exactly one instance, the room lives in memory
clever create --type dotnet demo-dotnet-blazor --org <org_id> --region par
clever scale --min-flavor nano --max-flavor XS --min-instances 1 --max-instances 1
clever scale --build-flavor M

# 2. Variables
clever env set CC_HEALTH_CHECK_PATH /health
clever env set ASPNETCORE_FORWARDEDHEADERS_ENABLED true
clever env set CC_CACHE_DEPENDENCIES true
clever env set APP_ENV production

# 3. Deploy
clever deploy
clever open
```

No add-on, no secret, no setup script. Clever Cloud detects the single `.csproj`, builds with `dotnet publish --framework net8.0 --configuration Release` and starts the app on port 8080. TLS and the WebSocket are handled by the reverse proxy, so `Program.cs` has neither `UseHttpsRedirection()` nor `UseHsts()`.

**.NET 8 reaches end of support on 10 November 2026.** The Clever Cloud docs accept `10.0 (LTS)` through `CC_DOTNET_VERSION`. The migration is `<TargetFramework>net10.0</TargetFramework>` plus `clever env set CC_DOTNET_VERSION 10.0`, to be tested with a local .NET 10 SDK first.

## Variables

| Variable | Set by | Role |
|---|---|---|
| `CC_HEALTH_CHECK_PATH` | you | `/health`, which answers `200 ok`. "If these paths don't return a 2xx response code, the deployment fails." |
| `ASPNETCORE_FORWARDEDHEADERS_ENABLED` | you | `true`. An ASP.NET Core variable, not a Clever one: `Request.IsHttps` and the client IP come from the proxy's `X-Forwarded-*` headers |
| `CC_CACHE_DEPENDENCIES` | you | `true`: "Enable caching of your build dependencies to speed up following builds." Small gain here: no NuGet package |
| `APP_ENV` | you | `production`: environment chip on the instance bar, with the Clever gradient when `production`. Default `local` |
| `ANNOUNCEMENT` | you, optional | Banner at the top of every page; empty = no banner |
| `ROOM_NAME` | you, optional | "Salle : …" above the title, 60 characters max. Default `Salle de démo` |
| `PULSE_MS` | you, optional | Heartbeat period: speed of the bars, the glowing dots and the clock. Default `1000`; outside 250–10,000 or not a number → `1000` |
| `CC_DOTNET_PROJ` | optional, not needed | `cc-dotnet-demo`, only "If multiple project files are present in your repository"; the single `.csproj` is detected |
| `ASPNETCORE_URLS` | Clever Cloud | `http://0.0.0.0:8080`, the same as `Urls` in `appsettings.json` |

The demo variables are read once at startup (`Live/DemoSettings.cs`): `clever restart`, then reload the page.

Not needed: `CC_DOTNET_TFM` (one target framework), `CC_DOTNET_PROFILE` (default `Release`). No ReadyToRun and no trimming: ReadyToRun needs a RuntimeIdentifier and packs downloaded at build time, for an app that already starts in under a second, and trimming is not supported by Blazor Server.

The instance panel also shows `CC_APP_NAME`, `INSTANCE_NUMBER` with `CC_PRETTY_INSTANCE_NAME`, `INSTANCE_TYPE`, `CC_COMMIT_ID` and `CC_DEPLOYMENT_ID`; `APP_ID` turns the top pill into "Live on Clever Cloud". Locally they read "injecté au déploiement".

## Routes

| Route | What it does |
|---|---|
| `GET /` | The room (first screen, `InteractiveServer`), the Clever Cloud Academy block, "Un clic, un aller-retour SignalR" |
| `GET /counter` | Interactive server-side counter |
| `GET /health` | `200 ok` |
| `/_blazor` | SignalR hub of the Blazor circuits (WebSocket) |
| `/Error` | Error page (outside the Development environment) |

## Code tour

```
Program.cs                            HTTP pipeline, security headers, /health, the room's services
Live/DemoSettings.cs                  demo variables and Clever Cloud variables, read at startup
Live/LiveRoom.cs                      shared state in memory: browsers, log, heartbeat, signals
Live/VisitorCircuit.cs                CircuitHandler: connection and WebSocket drop of each browser
Live/PulseService.cs                  BackgroundService, PeriodicTimer(PULSE_MS)
Components/Shared/LiveBoard.razor     the first screen (InteractiveServer): prerendered, then subscribed in OnAfterRender
Components/Shared/PlatformPanel.razor demo variables and Clever Cloud variables
Components/Shared/CleverCert.razor    Clever Cloud Academy block
Components/Pages/                     Home, Counter, Error
wwwroot/cc-brand.css                  Clever Brand Kit (copy, do not edit)
wwwroot/app.css                       demo styles
```

.NET 8.0, Blazor Server (Interactive Server Components), no NuGet dependency, no database.

## Run locally

```bash
dotnet run -- --urls http://localhost:8103
# with the demo variables
APP_ENV=production ROOM_NAME="Video shoot" PULSE_MS=600 ANNOUNCEMENT="Maintenance tonight" dotnet run -- --urls http://localhost:8103
```

Open the page in two tabs: each tab appears in the other's room.

## Security

Security headers and a strict CSP (`script-src 'self'`, `connect-src 'self'` for the SignalR WebSocket) are set by a middleware in `Program.cs`; Kestrel's `Server` header is disabled (`AddServerHeader = false`). Blazor Server only loads `_framework/blazor.web.js`: do not add inline scripts, the CSP would block them.

MIT License.
