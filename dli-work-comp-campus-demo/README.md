# DLI Work Comp Campus Demo

DISCLAIMER/PREFACE: Code incomplete. For full source code email me at akinjack123@gmail.com.

Interview-ready **ASP.NET Core 8 + Angular 18** full-stack demo for the Minnesota IT Services / Department of Labor and Industry Full Stack Developer role supporting the **Work Comp Campus** system.

This is a simplified workers' compensation case-management portal. It is not an official State of Minnesota or DLI application.

## What this demonstrates

- ASP.NET Core Web API with REST/JSON endpoints
- C# records, enums, services, repositories, and dependency injection
- Async/await service methods
- Angular 18 standalone components
- Angular routing, forms, typed API service, and proxy configuration
- Claim dashboard, claim detail, internal note entry, and serverless-style intake endpoint
- Interview talking points for DLI Work Comp Campus maintenance/enhancement work

## Project structure

```text
src/Dli.WorkCompCampus.Api/          ASP.NET Core 8 Web API
client/dli-workcomp-campus-ui/       Angular 18 UI
.azure-pipelines/                    Azure DevOps CI example
```

## Prerequisites

Install these first:

- .NET 8 SDK
- Node.js 20 or newer
- Angular CLI 18

```powershell
npm install -g @angular/cli@18.2.14
```

Check versions:

```powershell
dotnet --version
node -v
npm -v
ng version
```

## Run the API

Open **PowerShell Terminal 1** from the project root:

```powershell
cd src/Dli.WorkCompCampus.Api
dotnet restore
dotnet run
```

Expected API URLs:

```text
http://localhost:5111
https://localhost:7111
OR https://localhost:7111/swagger/index.html
```

Test the API in a browser:

```text
http://localhost:5111/swagger
http://localhost:5111/health
http://localhost:5111/api/claims
```

Leave this terminal running.

## Run Angular

Open **PowerShell Terminal 2** from the project root:

```powershell
cd client/dli-workcomp-campus-ui
npm install --legacy-peer-deps
npm start
```

Open:

```text
http://localhost:4200
```

The Angular app proxies `/api` calls to the ASP.NET Core API at `http://localhost:5111` using `proxy.conf.json`.

## Important: run both terminals

The application needs both servers running:

```text
Terminal 1: ASP.NET Core API  -> https://localhost:7111
Terminal 2: Angular UI        -> http://localhost:4200
```

If Angular shows a blank page or API error, confirm the API terminal is still running and that `http://localhost:5111/swagger` loads.

## Features to demo in an interview

1. Dashboard loads workers' compensation claims from `/api/claims`.
2. Status filter calls the API with a query string.
3. Claim detail route calls `/api/claims/{id}`.
4. Internal note form posts to `/api/claims/{id}/notes`.
5. Intake form posts to `/api/claims/intake`, simulating a serverless/batch-style claim intake path.
6. Swagger shows REST endpoints and DTO schemas.

## Interview explanation

> I built this as a simplified Work Comp Campus-style case dashboard. The backend uses ASP.NET Core 8, dependency injection, async service/repository methods, RESTful JSON endpoints, validation, and Swagger. The frontend uses Angular 18 standalone components, routing, forms, a typed API service, and a proxy configuration. The domain models simulate workers' compensation claims, risk levels, statuses, notes, and intake processing. The structure is intentionally easy to extend into EF Core, SQL Server, Application Insights, Azure Functions, and Azure DevOps pipelines.

## Troubleshooting

### PowerShell blocks npm

Run:

```powershell
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
```

Or use:

```powershell
npm.cmd install
```

### Angular package mismatch

This project pins Angular to version `18.2.14`. Do not install the latest `@angular-devkit/build-angular` without a version, because that may install Angular 21 tooling. Use:

```powershell
npm install --save-dev @angular-devkit/build-angular@18.2.14 --legacy-peer-deps
```

### API not loading

Run:

```powershell
cd src/Dli.WorkCompCampus.Api
dotnet run
```

Then check:

```text
http://localhost:5111/swagger
```

### Angular not loading

Run:

```powershell
cd client/dli-workcomp-campus-ui
npm install --legacy-peer-deps
npm start
```

Then check:

```text
http://localhost:4200
```
