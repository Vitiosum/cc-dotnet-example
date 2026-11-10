# The Switchboard — Blazor Server and SignalR on Clever Cloud

> Open the page and you plug a line into a 1950s telephone switchboard: "2 navigateurs en ligne.", your lamp lit and your braided cord in jack #2, the pendulum of the exchange clock swinging on every server tick, and a red call key that rings the bells of every open browser. Blazor calls each browser's connection a circuit, as the operators did. A .NET 10 (LTS) Blazor Server app on the **native .NET runtime** of Clever Cloud, without a Dockerfile, an add-on or a NuGet package: the switchboard lives in the server's memory, each browser is a **SignalR** circuit over a WebSocket, and every change goes out as a small DOM diff. No business JavaScript.

![The switchboard run locally: one browser is plugged in, a second browser opens the page and its lamp and cord appear at once (2 navigateurs en ligne), it sends a signal and every lamp flashes red while both bells ring, then it leaves and its line is unplugged, all pushed by Blazor Server over SignalR](docs/tour.gif)

![The switchboard on desktop, run on Clever Cloud with two browsers connected: "2 navigateurs en ligne.", lines #1 (you) and #2 plugged in with braided cords, every lamp flashing red and both bells ringing after #2 sent a signal, the production plate in red enamel, the shelf reading the instance and .NET 10.0, the drum counters, and the operator's register: #2 envoie un signal à tous](docs/screenshot-desktop.png)

<img src="docs/screenshot-phone.png" alt="The switchboard on a phone, run on Clever Cloud with three browsers connected: Live on Clever Cloud, three lamps lit, three cords plugged into jacks #1 to #3, the clock pendulum and the traffic recorder with two signals in red" width="300">

**Run it yourself.** The hosted demo was taken down after the presales review (November 2026). The steps in [Deploy on Clever Cloud](#deploy-on-clever-cloud) recreate it from scratch in about 5 minutes.

**Get certified.** This demo runs on Clever Cloud. To deploy your own apps the same way, get certified at the [Clever Cloud Academy](https://academy.clever.cloud/).

## What Blazor Server and SignalR do here

| Where | Feature | What you see |
|---|---|---|
| Opening the page | Prerendered HTML, then `blazor.web.js` opens the SignalR WebSocket; a `CircuitHandler` (`Live/VisitorCircuit.cs`) sees the circuit come up | "N navigateurs en ligne.", a lamp lights up and a braided cord plugs into jack #N, "#N s'est connecté" handwritten in the operator's register of every open tab |
| Closing a tab | `OnConnectionDownAsync`: the WebSocket drop is seen at once, without waiting for the circuit to expire | "#N s'est déconnecté", the cord comes out and the lamp goes dark |
| Server heartbeat | A `BackgroundService` (`Live/PulseService.cs`) ticks every `PULSE_MS`; each tick re-renders every subscribed component, one SignalR message per browser | The clock pendulum swings to the other side, a spark runs up every cord, the traffic recorder prints one ink line, the drum counters roll ("mises à jour poussées", "battements"), the UTC clock moves |
| "Envoyer un signal à tous" | The click travels over the WebSocket, the server updates the room (one signal every 400 ms per browser at most) and every browser receives a diff | Both bells ring, all twelve lamps flash red, the sender's lamp throws a ring, a red line on the recorder, a red entry in every register |
| The switchboard | `Live/LiveRoom.cs`, a singleton in the process memory; `Components/Shared/Switchboard.razor` draws it as server-rendered SVG | The same switchboard in every tab, twelve jacks ("+N lignes" beyond); each browser keeps the jack of its number (#1 → 01); empty again after each restart |
| `/counter` | An `InteractiveServer` component | A drum counter whose clicks are handled on the server |

**One instance, one switchboard.** The circuits and the room live in the process memory: two instances would make two separate switchboards, and there is no SignalR backplane. The app runs on exactly one instance.

To show it live: open the page in two tabs or on a phone (the title goes to 2 in both, a second cord plugs in), click "Envoyer un signal à tous" (bells and lamps in every tab), close a tab ("s'est déconnecté" at once), then change the demo variables and restart:

```bash
clever env set ROOM_NAME "Video shoot"
clever env set PULSE_MS 300                 # faster pendulum and sparks
clever env set ANNOUNCEMENT "Maintenance tonight"
clever env set APP_ENV production           # the right-hand brass plate turns to red enamel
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
clever env set CC_DOTNET_VERSION 10.0
clever env set CC_HEALTH_CHECK_PATH /health
clever env set ASPNETCORE_FORWARDEDHEADERS_ENABLED true
clever env set CC_CACHE_DEPENDENCIES true
clever env set APP_ENV production

# 3. Deploy
clever deploy
clever open
```

Tested on 2026-11-05 with .NET 10: `clever deploy` took 63 s end to end (build 19 s on the M build instance, deployment 11 s), the app starts in 0.9 s on nano (0.5 s after `clever restart`) and the switchboard works with two and three browsers over the WebSocket. The domain answered `503` for up to a minute after the deploy ended, while routing caught up. No add-on, no secret, no setup script. Clever Cloud detects the single `.csproj`, builds with `dotnet publish --framework net10.0 --runtime exherbo-x64 --configuration Release cc-dotnet-demo.csproj` (SDK 10.0.114) and starts the app on port 8080. TLS and the WebSocket are handled by the reverse proxy, so `Program.cs` has neither `UseHttpsRedirection()` nor `UseHsts()`.

**.NET 10 (LTS), supported until November 2028.** The demo moved from .NET 8 (end of support on 10 November 2026) on 2026-11-05: `<TargetFramework>net10.0</TargetFramework>` and `CC_DOTNET_VERSION=10.0`, which the Clever Cloud docs accept as `10.0 (LTS)` (the default is still 8). No NuGet package to update and no breaking change in the code: the `.NET 10` label of the top bar now reads the version of the running runtime.

## Variables

| Variable | Set by | Role |
|---|---|---|
| `CC_DOTNET_VERSION` | you | `10.0`: the .NET SDK and runtime of the build and of the instance ("Using .NET version 10.0" in the build logs). The Clever Cloud default is `8` |
| `CC_HEALTH_CHECK_PATH` | you | `/health`, which answers `200 ok`. "If these paths don't return a 2xx response code, the deployment fails." |
| `ASPNETCORE_FORWARDEDHEADERS_ENABLED` | you | `true`. An ASP.NET Core variable, not a Clever one: `Request.IsHttps` and the client IP come from the proxy's `X-Forwarded-*` headers |
| `CC_CACHE_DEPENDENCIES` | you | `true`: "Enable caching of your build dependencies to speed up following builds." Small gain here: no NuGet package |
| `APP_ENV` | you | `production`: right-hand brass plate on the switchboard, in Clever red enamel when `production`. Default `local` |
| `ANNOUNCEMENT` | you, optional | Service notice taped under the header of every page; empty = no notice |
| `ROOM_NAME` | you, optional | Brass plate "Salle : …" above the title, 60 characters max. Default `Salle de démo` |
| `PULSE_MS` | you, optional | Heartbeat period: one pendulum swing, one spark per cord and one recorder line per tick. Default `1000`; outside 250–10,000 or not a number → `1000` |
| `CC_DOTNET_PROJ` | optional, not needed | `cc-dotnet-demo`, only "If multiple project files are present in your repository"; the single `.csproj` is detected |
| `ASPNETCORE_URLS` | not set | Absent from the environment of the app process on the instance (checked on 2026-11-05), although the docs say each .NET app is created with `http://0.0.0.0:8080`. Kestrel binds `0.0.0.0:8080` through `Urls` in `appsettings.json`: keep that line, without it Kestrel listens on `localhost:5000` |

The demo variables are read once at startup (`Live/DemoSettings.cs`): `clever restart`, then reload the page.

Not needed: `CC_DOTNET_TFM` (one target framework), `CC_DOTNET_PROFILE` (default `Release`). No ReadyToRun and no trimming: ReadyToRun needs a RuntimeIdentifier and packs downloaded at build time, for an app that already starts in under a second, and trimming is not supported by Blazor Server.

The brass maker's plate "Running on Clever Cloud" shows `CC_APP_NAME`, `APP_ID`, `INSTANCE_NUMBER` with `CC_PRETTY_INSTANCE_NAME`, `INSTANCE_TYPE`, `CC_COMMIT_ID` (7 characters) and `CC_DEPLOYMENT_ID`, and nothing else. Locally it reads "Local" with dashes; `APP_ID` also turns the top pill into "Live on Clever Cloud".

## Routes

| Route | What it does |
|---|---|
| `GET /` | The switchboard (first screen, `InteractiveServer`), the framed Clever Cloud Academy certificate, the maker's plate, "Un clic, un aller-retour SignalR" |
| `GET /counter` | Interactive server-side drum counter |
| `GET /health` | `200 ok` |
| `/_blazor` | SignalR hub of the Blazor circuits (WebSocket) |
| `/Error` | Error page (outside the Development environment) |

## Code tour

```
Program.cs                             HTTP pipeline, security headers, /health, the room's services
Live/DemoSettings.cs                   demo variables and Clever Cloud variables, read at startup
Live/LiveRoom.cs                       shared state in memory: browsers, log, heartbeat, signals
Live/VisitorCircuit.cs                 CircuitHandler: connection and WebSocket drop of each browser
Live/PulseService.cs                   BackgroundService, PeriodicTimer(PULSE_MS)
Components/Shared/LiveBoard.razor      the first screen (InteractiveServer): prerendered, then subscribed in OnAfterRender
Components/Shared/Switchboard.razor    the switchboard as SVG: jacks, lamps, cords, pendulum, bells (@key replays the animations)
Components/Shared/Drum.razor           drum counter: each digit is a wheel turned by one CSS variable
Components/Shared/PlatformPanel.razor  maker's plate (Clever Cloud variables) and demo variables
Components/Shared/CleverCert.razor     Clever Cloud Academy certificate
Components/Pages/                      Home, Counter, Error
wwwroot/cc-brand.css                   Clever Brand Kit (copy, do not edit)
wwwroot/app.css                        the switchboard's styles (prefix sb-)
```

.NET 10.0 (LTS), Blazor Server (Interactive Server Components), no NuGet dependency, no database.

## Run locally

With a .NET 10 SDK:

```bash
dotnet run -- --urls http://localhost:8103
# with the demo variables
APP_ENV=production ROOM_NAME="Video shoot" PULSE_MS=600 ANNOUNCEMENT="Maintenance tonight" dotnet run -- --urls http://localhost:8103
```

Open the page in two tabs: each tab plugs a line into the other's switchboard.

## Security

Security headers and a strict CSP (`script-src 'self'`, `connect-src 'self'` for the SignalR WebSocket) are set by a middleware in `Program.cs`; Kestrel's `Server` header is disabled (`AddServerHeader = false`). Since .NET 9, Blazor also sends `Content-Security-Policy: frame-ancestors 'self'` on interactive pages; browsers apply both policies, so `frame-ancestors 'none'` still wins. Blazor Server only loads `_framework/blazor.web.js`: do not add inline scripts, the CSP would block them.

MIT License.
