# Quant Agent (HomeServer)

Sistema experimental que analiza partidos de fútbol con un LLM local y registra predicciones, con API en ASP.NET Core, tareas programadas y un panel en Next.js.

## Qué hace

**API (`QuantAgent.API`, .NET 8)**

- **Ingesta de partidos** desde API-Football v3, programada con Hangfire todos los días a las 08:00 UTC o lanzada a demanda (`POST /api/quant/ingest`). Las claves de la API se rotan desde una tabla `ApiKeys`, y una tarea diaria revisa las que alcanzaron el límite.
- **Contexto para el modelo**: cuotas de TheOddsAPI comparadas entre fuentes, estadísticas de equipos obtenidas por scraping (HtmlAgilityPack) y titulares de prensa deportiva extraídos con Playwright, cuyo sentimiento evalúa el modelo.
- **Inferencia local** con Ollama: el modelo decide si una apuesta tiene valor y la predicción se guarda en PostgreSQL.
- **Gestión de stake** con criterio de Kelly fraccional (1/4 de Kelly).
- **Verificación posterior**: un job programado tras cada partido marca la predicción como ganada o perdida; por cada pérdida, el modelo genera una "regla aprendida" que se reutiliza como contexto en predicciones futuras.
- **Válvula de seguridad**: si las pérdidas del día superan el 5 % del bankroll o hay 5 o más pérdidas seguidas, el sistema se detiene y deja de emitir predicciones hasta que se reanuda con `/resume` desde Telegram.
- **Notificaciones por Telegram** y telemetría en tiempo real por SignalR (`/hubs/logging`).
- Endpoints de lectura para el panel: `api/predictions/active`, `api/predictions/history`, `api/analytics/kpis`, `api/stats/dashboard`, `api/stats/safety`, más `GET /health`.

**Panel (`quant-dashboard`, Next.js 16)**

- KPIs, estadísticas, tabla de predicciones y estado de la válvula de seguridad.
- Acción para pedir al modelo el análisis de una predicción perdida (`POST /api/quant/analyze-failure/{id}`).
- Terminal con los registros del backend recibidos por SignalR.
- Botón para lanzar una ingesta manual.

## Stack

- C# / ASP.NET Core 8, Entity Framework Core 8 con Npgsql, PostgreSQL 16
- Hangfire (almacenamiento en PostgreSQL), SignalR, Telegram.Bot, MathNet.Numerics, HtmlAgilityPack, Microsoft.Playwright
- Ollama como servidor de LLM local
- Next.js 16, React 19, TypeScript, Tailwind CSS 4, `@microsoft/signalr`
- Docker y Docker Compose

## Ejecutar localmente

Requisitos: .NET 8 SDK, Node.js 22, PostgreSQL 16 (o Docker) y Ollama en ejecución.

### API

La configuración se lee de `appsettings.json` y puede sobrescribirse con variables de entorno (por ejemplo `ConnectionStrings__DefaultConnection`, `TelegramBot__Token`, `TelegramBot__ChatIdAdministrador`, `OddsApi__ApiKey`, `Ollama__Endpoint`, `Bankroll__Total`).

```bash
cd QuantAgent.API
dotnet tool install --global dotnet-ef   # si no está instalado
dotnet ef database update                # las migraciones no se aplican al iniciar
dotnet run
```

En entorno `Development` se habilita Swagger en `/swagger`. El panel de Hangfire queda en `/hangfire`.

### Panel

```bash
cd quant-dashboard
npm ci
NEXT_PUBLIC_API_URL=http://localhost:5259/api API_URL=http://localhost:5259/api npm run dev
```

`NEXT_PUBLIC_API_URL` lo usa el navegador y `API_URL` el renderizado en servidor. El puerto del API depende de `Properties/launchSettings.json` o de `ASPNETCORE_URLS`.

### Docker Compose

`docker-compose.yml` levanta PostgreSQL, el API y el panel. Antes de usarlo hay que revisar las variables de entorno, las IP fijas de la red privada y los puertos publicados. `COOLIFY_DEPLOY_GUIDE.md` describe el despliegue en Coolify.

## Estructura

```
├── QuantAgent.API/
│   ├── Controllers/     # endpoints REST
│   ├── Data/            # DbContext de EF Core
│   ├── Hubs/            # hub de SignalR
│   ├── Jobs/            # ingesta, detección, verificación, reflexión, salud de claves
│   ├── Migrations/      # migraciones de EF Core
│   ├── Models/          # entidades y enums
│   └── Services/        # APIs externas, inferencia, scraping, Telegram, bankroll, válvula de seguridad
├── quant-dashboard/     # panel en Next.js
├── docker-compose.yml
└── COOLIFY_DEPLOY_GUIDE.md
```

## Estado

Proyecto personal experimental, en desarrollo. No es asesoramiento de apuestas.

- No hay pruebas automatizadas.
- Los endpoints del API no tienen autenticación; el sistema está pensado para una red privada.
- CORS y `docker-compose.yml` contienen direcciones IP fijas de la red privada del autor.
- Las migraciones se aplican manualmente con `dotnet ef database update`.

## Licencia

Código bajo licencia MIT: ver [`LICENSE`](./LICENSE).
