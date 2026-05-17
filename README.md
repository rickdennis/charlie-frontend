# charlie-frontend

Frontend UI for team charlie

## Quick Start

```bash
cp .env.example .env.local
npm install
npm run dev
```

Open http://localhost:5173

## Configuration

Copy `.env.example` to `.env.local` and set:

```
VITE_API_URL=http://localhost:8000   # URL of your python-api instance
```

## Development

```bash
npm test            # run tests (watch mode)
npm test -- --run   # run tests once
npm run build       # production build
npm run lint        # type check
```

## Connecting to python-api

`src/api/client.ts` reads `VITE_API_URL` from the environment and provides typed helpers:

```typescript
import { get, post } from "./api/client";

interface HealthResponse { status: string; service: string; version: string; }
const health = await get<HealthResponse>("/health");
```
