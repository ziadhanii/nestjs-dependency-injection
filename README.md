# NestJS Dependency Injection

A small NestJS project whose only job is to show how modules wire services together with `providers`, `exports`, `imports` and constructor injection. It models a computer built from four modules and exposes one endpoint.

## Stack

- NestJS 11 on Express
- TypeScript
- No database, no auth, no persistence

## Structure

```text
src/
  main.ts                     bootstraps ComputerModule
  power/                      PowerService (supplyPower(watts))
  cpu/                        CpuService (compute(a, b)), imports PowerModule
  disk/                       DiskService (getData()), imports PowerModule
  computer/                   ComputerModule + ComputerController (GET /computer)
```

## Design notes

- `PowerModule` provides and exports `PowerService`. It is the only place that service is provided, so both consumers get the same dependency through its module rather than each declaring their own provider.
- `CpuModule` and `DiskModule` import `PowerModule`, inject `PowerService` into their own services, and export `CpuService` / `DiskService`.
- `ComputerModule` imports both feature modules and injects the two exported services into `ComputerController`. Nest resolves the whole graph from the root module; nothing is instantiated by hand.
- `GET /computer` returns `[3, "data!"]`: `cpuService.compute(1, 2)` adds 1 and 2, and `diskService.getData()` returns a fixed string. Each service logs the watts it draws from `PowerService`, so the dependency chain is visible in the console.

## Status

Complete as a dependency-injection demo: one endpoint, no database, no auth.

The only test is the default scaffold `test/app.e2e-spec.ts`, and it imports `src/app.module`, which does not exist here, so `npm run test:e2e` fails. There are no unit tests.

## Run it

```bash
npm install
npm run start:dev        # or: npm run start
curl http://localhost:3000/computer
```

Expected response:

```json
[3, "data!"]
```

The server listens on `http://localhost:3000` (or `PORT`).
