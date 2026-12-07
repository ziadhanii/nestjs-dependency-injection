# NestJS Dependency Injection

A NestJS and TypeScript example project demonstrating modular dependency injection (`@Module`, `@Injectable`, `imports`, `providers`, `exports`, and constructor injection) across decoupled feature modules.

## Overview

The application models a simple computer composed of independent NestJS modules:

- **`PowerModule` / `PowerService`** — Provides and exports `PowerService` (`supplyPower(watts: number)`).
- **`CpuModule` / `CpuService`** — Imports `PowerModule`, injects `PowerService`, and exports `CpuService` (`compute(a, b)` draws 10W and returns `a + b`).
- **`DiskModule` / `DiskService`** — Imports `PowerModule`, injects `PowerService`, and exports `DiskService` (`getData()` draws 20W and returns `'data!'`).
- **`ComputerModule` / `ComputerController`** — Root module bootstrapped in `src/main.ts`. Imports `CpuModule` and `DiskModule`, injects `CpuService` and `DiskService`, and exposes `GET /computer` returning `[3, "data!"]`.

## Technologies Used

- **NestJS 11** (`@nestjs/core`, `@nestjs/common`, `@nestjs/cli`)
- **TypeScript 5** (`typescript`, `ts-node`, `tsconfig-paths`)
- **Express** (`@nestjs/platform-express`)
- **RxJS** & **reflect-metadata**
- **Jest** & **Supertest** (test setup)
- **ESLint** & **Prettier** (linting and formatting)

## Project Structure

```text
src/
├── main.ts                         # Application entry point (bootstraps ComputerModule)
├── computer/
│   ├── computer.module.ts          # Root module importing CpuModule and DiskModule
│   └── computer.controller.ts      # GET /computer endpoint
├── cpu/
│   ├── cpu.module.ts               # Imports PowerModule, exports CpuService
│   └── cpu.service.ts              # Uses PowerService to compute a + b
├── disk/
│   ├── disk.module.ts              # Imports PowerModule, exports DiskService
│   └── disk.service.ts             # Uses PowerService to return data
└── power/
    ├── power.module.ts             # Provides and exports PowerService
    └── power.service.ts            # Supplies power in watts
```

## Getting Started

1. **Install dependencies**

   ```bash
   npm install
   ```

2. **Run the application**

   ```bash
   # Development
   npm run start

   # Watch mode
   npm run start:dev

   # Production build & run
   npm run build
   npm run start:prod
   ```

   By default, the server listens on `http://localhost:3000` (or `process.env.PORT`).

3. **Try the endpoint**

   ```bash
   curl http://localhost:3000/computer
   ```

   Response:

   ```json
   [3, "data!"]
   ```

4. **Lint & Format**

   ```bash
   npm run lint
   npm run format
   ```
