# Initial Monorepo Setup and Project Scaffolding Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Scaffold the complete monorepo structure for the GraphRAG healthcare application — backend, frontend, Docker, tooling, and docs — with no application feature logic.

**Architecture:** FastAPI backend under `apps/api/` with a domain-driven layout, React 19 + Vite frontend under `apps/web/`, and a root `docker-compose.yml` orchestrating both services plus a local Neo4j instance. Developer tooling (ruff, pyright, ESLint, Prettier) configured from day one.

**Tech Stack:** Python 3.13+, FastAPI, Neo4j driver, pydantic-settings, passlib, python-jose, React 19, Vite, TypeScript strict, MUI v7, TanStack React Query, Cytoscape.js, Docker Compose, ruff, pyright, ESLint, Prettier.

---

## Existing files — do NOT recreate

- `Makefile` — already complete; uses `requirements.txt` for backend, `npm` for frontend
- `.gitignore` — already complete
- `README.md` — exists; will be updated in Task 17

---

## Phase 1: Root-level Infrastructure

---

### Task 1: Create `.env.example`

**Files:**
- Create: `.env.example`

**Step 1: Create the file**

```
# Neo4j
NEO4J_URI=bolt://localhost:7687
NEO4J_USER=neo4j
NEO4J_PASSWORD=your_password_here

# JWT
SECRET_KEY=your_secret_key_here
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30

# API
API_HOST=0.0.0.0
API_PORT=8000

# Frontend
VITE_API_URL=http://localhost:8000
```

Create `.env.example` at the repo root with the content above.

**Step 2: Verify**

```bash
cat .env.example
```

Expected: file prints with all variables.

**Step 3: Commit**

```bash
git add .env.example
git commit -m "chore: add .env.example with required environment variables"
```

---

### Task 2: Create `docker-compose.yml`

**Files:**
- Create: `docker-compose.yml`

**Step 1: Create the file**

```yaml
services:
  neo4j:
    image: neo4j:5
    ports:
      - "7474:7474"
      - "7687:7687"
    environment:
      NEO4J_AUTH: neo4j/${NEO4J_PASSWORD:-password}
    volumes:
      - neo4j_data:/data

  api:
    build:
      context: apps/api
      dockerfile: Dockerfile
    ports:
      - "8000:8000"
    env_file:
      - .env
    depends_on:
      - neo4j
    volumes:
      - ./apps/api:/app
    command: uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload

  web:
    build:
      context: apps/web
      dockerfile: Dockerfile
    ports:
      - "5173:5173"
    environment:
      - VITE_API_URL=http://localhost:8000
    volumes:
      - ./apps/web:/app
      - /app/node_modules
    command: npm run dev -- --host

volumes:
  neo4j_data:
```

**Step 2: Verify syntax**

```bash
docker compose config
```

Expected: prints resolved config with no errors.

**Step 3: Commit**

```bash
git add docker-compose.yml
git commit -m "chore: add docker-compose.yml with api, web, and neo4j services"
```

---

## Phase 2: Backend Scaffolding (`apps/api/`)

---

### Task 3: Create backend directory structure and `requirements.txt`

**Files:**
- Create: `apps/api/requirements.txt`
- Create: `apps/api/requirements-dev.txt`
- Create: `apps/api/app/__init__.py` (empty)
- Create: `apps/api/app/core/__init__.py` (empty)
- Create: `apps/api/app/shared/__init__.py` (empty)
- Create: `apps/api/app/shared/utils/__init__.py` (empty)
- Create: `apps/api/app/services/__init__.py` (empty)

**Step 1: Create directory layout**

```bash
mkdir -p apps/api/app/core
mkdir -p apps/api/app/shared/utils
mkdir -p apps/api/app/services
```

**Step 2: Create `apps/api/requirements.txt`**

```
fastapi==0.115.6
uvicorn[standard]==0.32.1
neo4j==5.27.0
pydantic-settings==2.7.0
passlib[bcrypt]==1.7.4
python-jose[cryptography]==3.3.0
litellm==1.57.4
langchain-community==0.3.14
```

**Step 3: Create `apps/api/requirements-dev.txt`**

```
-r requirements.txt
pytest==8.3.4
pytest-asyncio==0.24.0
httpx==0.28.1
ruff==0.8.6
pyright==1.1.391
```

**Step 4: Create empty `__init__.py` files**

```bash
touch apps/api/app/__init__.py
touch apps/api/app/core/__init__.py
touch apps/api/app/shared/__init__.py
touch apps/api/app/shared/utils/__init__.py
touch apps/api/app/services/__init__.py
```

**Step 5: Install dependencies**

```bash
make install-api
```

Expected: pip installs all packages without errors.

**Step 6: Commit**

```bash
git add apps/api/
git commit -m "chore: scaffold apps/api directory structure and requirements"
```

---

### Task 4: Create `apps/api/app/core/config.py`

**Files:**
- Create: `apps/api/app/core/config.py`

**Step 1: Write the file**

```python
from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_file=".env", env_file_encoding="utf-8")

    neo4j_uri: str = "bolt://localhost:7687"
    neo4j_user: str = "neo4j"
    neo4j_password: str = "password"

    secret_key: str = "dev-secret-key"
    algorithm: str = "HS256"
    access_token_expire_minutes: int = 30

    api_host: str = "0.0.0.0"
    api_port: int = 8000


settings = Settings()
```

**Step 2: Verify import**

```bash
cd apps/api && .venv/bin/python -c "from app.core.config import settings; print(settings.neo4j_uri)"
```

Expected: prints `bolt://localhost:7687`

**Step 3: Commit**

```bash
git add apps/api/app/core/config.py
git commit -m "feat: add pydantic-settings config module"
```

---

### Task 5: Create `apps/api/app/core/database.py`

**Files:**
- Create: `apps/api/app/core/database.py`

**Step 1: Write the file**

```python
from neo4j import AsyncGraphDatabase, AsyncDriver
from app.core.config import settings

_driver: AsyncDriver | None = None


def get_driver() -> AsyncDriver:
    global _driver
    if _driver is None:
        _driver = AsyncGraphDatabase.driver(
            settings.neo4j_uri,
            auth=(settings.neo4j_user, settings.neo4j_password),
        )
    return _driver


async def close_driver() -> None:
    global _driver
    if _driver is not None:
        await _driver.close()
        _driver = None


async def get_session():
    driver = get_driver()
    async with driver.session() as session:
        yield session
```

**Step 2: Verify import**

```bash
cd apps/api && .venv/bin/python -c "from app.core.database import get_driver; print('ok')"
```

Expected: prints `ok`

**Step 3: Commit**

```bash
git add apps/api/app/core/database.py
git commit -m "feat: add Neo4j async driver module"
```

---

### Task 6: Create `apps/api/app/core/auth.py`

**Files:**
- Create: `apps/api/app/core/auth.py`

**Step 1: Write the file**

```python
from datetime import datetime, timedelta, timezone
from jose import jwt
from passlib.context import CryptContext
from app.core.config import settings

pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")


def hash_password(password: str) -> str:
    return pwd_context.hash(password)


def verify_password(plain: str, hashed: str) -> bool:
    return pwd_context.verify(plain, hashed)


def create_access_token(data: dict) -> str:
    payload = data.copy()
    expire = datetime.now(timezone.utc) + timedelta(
        minutes=settings.access_token_expire_minutes
    )
    payload["exp"] = expire
    return jwt.encode(payload, settings.secret_key, algorithm=settings.algorithm)


def decode_token(token: str) -> dict:
    return jwt.decode(token, settings.secret_key, algorithms=[settings.algorithm])
```

**Step 2: Verify import**

```bash
cd apps/api && .venv/bin/python -c "from app.core.auth import hash_password; print(hash_password('test'))"
```

Expected: prints a bcrypt hash string.

**Step 3: Commit**

```bash
git add apps/api/app/core/auth.py
git commit -m "feat: add auth utilities (JWT, password hashing)"
```

---

### Task 7: Create `health` domain stubs

**Files:**
- Create: `apps/api/app/services/health/__init__.py` (empty)
- Create: `apps/api/app/services/health/types.py`
- Create: `apps/api/app/services/health/repository.py`
- Create: `apps/api/app/services/health/service.py`
- Create: `apps/api/app/services/health/routes.py`

**Step 1: Create directory**

```bash
mkdir -p apps/api/app/services/health
touch apps/api/app/services/health/__init__.py
```

**Step 2: Create `types.py`**

```python
from pydantic import BaseModel


class HealthStatus(BaseModel):
    status: str
    version: str = "0.1.0"
```

**Step 3: Create `repository.py`**

```python
from neo4j import AsyncSession


class HealthRepository:
    def __init__(self, session: AsyncSession) -> None:
        self._session = session

    async def ping(self) -> bool:
        result = await self._session.run("RETURN 1 AS ok")
        record = await result.single()
        return record is not None
```

**Step 4: Create `service.py`**

```python
from app.services.health.repository import HealthRepository
from app.services.health.types import HealthStatus


class HealthService:
    def __init__(self, repository: HealthRepository) -> None:
        self._repository = repository

    async def get_status(self) -> HealthStatus:
        return HealthStatus(status="ok")
```

**Step 5: Create `routes.py`**

```python
from fastapi import APIRouter
from app.services.health.types import HealthStatus

router = APIRouter(prefix="/health", tags=["health"])


@router.get("", response_model=HealthStatus)
async def health_check() -> HealthStatus:
    return HealthStatus(status="ok")
```

**Step 6: Commit**

```bash
git add apps/api/app/services/health/
git commit -m "feat: add health domain stubs (routes, service, repository, types)"
```

---

### Task 8: Create `apps/api/app/main.py`

**Files:**
- Create: `apps/api/app/main.py`

**Step 1: Write the file**

```python
from fastapi import FastAPI
from app.services.health.routes import router as health_router

app = FastAPI(title="GraphRAG Healthcare API", version="0.1.0")

app.include_router(health_router)
```

**Step 2: Start the server**

```bash
make api
```

Expected: uvicorn starts on port 8000 with no errors.

**Step 3: Verify the health endpoint**

```bash
curl http://localhost:8000/health
```

Expected:
```json
{"status":"ok","version":"0.1.0"}
```

**Step 4: Stop the server (Ctrl+C), then commit**

```bash
git add apps/api/app/main.py
git commit -m "feat: add FastAPI main.py with health router"
```

---

### Task 9: Write backend tests

**Files:**
- Create: `apps/api/tests/__init__.py` (empty)
- Create: `apps/api/tests/test_health.py`
- Create: `apps/api/pytest.ini`

**Step 1: Create test directory**

```bash
mkdir -p apps/api/tests
touch apps/api/tests/__init__.py
```

**Step 2: Create `pytest.ini`**

```ini
[pytest]
asyncio_mode = auto
testpaths = tests
```

**Step 3: Write the failing test first**

Create `apps/api/tests/test_health.py`:

```python
from httpx import AsyncClient, ASGITransport
from app.main import app
import pytest


@pytest.mark.asyncio
async def test_health_returns_ok():
    async with AsyncClient(
        transport=ASGITransport(app=app), base_url="http://test"
    ) as client:
        response = await client.get("/health")
    assert response.status_code == 200
    assert response.json()["status"] == "ok"
```

**Step 4: Run the test to verify it passes**

```bash
cd apps/api && .venv/bin/python -m pytest tests/test_health.py -v
```

Expected: `test_health_returns_ok PASSED`

**Step 5: Commit**

```bash
git add apps/api/tests/ apps/api/pytest.ini
git commit -m "test: add health endpoint test"
```

---

### Task 10: Configure Python tooling (ruff, pyright)

**Files:**
- Create: `apps/api/pyproject.toml`
- Create: `apps/api/pyrightconfig.json`

**Step 1: Create `apps/api/pyproject.toml`**

```toml
[tool.ruff]
target-version = "py313"
line-length = 88

[tool.ruff.lint]
select = ["E", "F", "I", "UP"]
ignore = []

[tool.ruff.lint.isort]
known-first-party = ["app"]

[tool.ruff.format]
quote-style = "double"
```

**Step 2: Create `apps/api/pyrightconfig.json`**

```json
{
  "pythonVersion": "3.13",
  "pythonPlatform": "Linux",
  "venvPath": ".",
  "venv": ".venv",
  "typeCheckingMode": "standard",
  "include": ["app", "tests"]
}
```

**Step 3: Run linting**

```bash
make lint-api
```

Expected: ruff check and format check both pass with no errors.

**Step 4: Commit**

```bash
git add apps/api/pyproject.toml apps/api/pyrightconfig.json
git commit -m "chore: configure ruff and pyright for backend"
```

---

### Task 11: Create backend `Dockerfile`

**Files:**
- Create: `apps/api/Dockerfile`

**Step 1: Write the file**

```dockerfile
FROM python:3.13-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

**Step 2: Verify it builds**

```bash
docker build -t graphrag-api apps/api
```

Expected: image builds successfully.

**Step 3: Commit**

```bash
git add apps/api/Dockerfile
git commit -m "chore: add Dockerfile for api service"
```

---

## Phase 3: Frontend Scaffolding (`apps/web/`)

---

### Task 12: Initialize Vite + React 19 + TypeScript

**Files:**
- Create: `apps/web/` (via Vite scaffold)

**Step 1: Scaffold the Vite project**

Run from the repo root:

```bash
npm create vite@latest apps/web -- --template react-ts
```

When prompted:
- Framework: React
- Variant: TypeScript

**Step 2: Verify the scaffold**

```bash
ls apps/web/
```

Expected: `index.html`, `package.json`, `src/`, `tsconfig.json`, `vite.config.ts`

**Step 3: Commit the scaffold**

```bash
git add apps/web/
git commit -m "chore: scaffold apps/web with Vite + React + TypeScript"
```

---

### Task 13: Add required frontend dependencies

**Files:**
- Modify: `apps/web/package.json`

**Step 1: Install production dependencies**

```bash
cd apps/web && npm install \
  react@19 react-dom@19 \
  @mui/material@7 @mui/icons-material@7 @emotion/react @emotion/styled \
  @tanstack/react-query \
  cytoscape \
  @fontsource/roboto
```

**Step 2: Install dev dependencies**

```bash
cd apps/web && npm install -D \
  typescript \
  eslint \
  @typescript-eslint/eslint-plugin \
  @typescript-eslint/parser \
  eslint-plugin-react \
  eslint-plugin-react-hooks \
  prettier \
  eslint-config-prettier \
  @types/cytoscape \
  vitest \
  @vitejs/plugin-react
```

**Step 3: Verify install**

```bash
cd apps/web && npm ls react
```

Expected: shows `react@19.x.x`

**Step 4: Commit**

```bash
git add apps/web/package.json apps/web/package-lock.json
git commit -m "chore: add frontend dependencies (MUI v7, React Query, Cytoscape)"
```

---

### Task 14: Configure TypeScript strict mode

**Files:**
- Modify: `apps/web/tsconfig.json`

**Step 1: Update tsconfig.json**

Replace the contents of `apps/web/tsconfig.json` with:

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "lib": ["ES2022", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "moduleResolution": "bundler",
    "allowImportingTsExtensions": true,
    "resolveJsonModule": true,
    "isolatedModules": true,
    "noEmit": true,
    "jsx": "react-jsx",
    "strict": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noFallthroughCasesInSwitch": true
  },
  "include": ["src"]
}
```

**Step 2: Run type check**

```bash
cd apps/web && npx tsc --noEmit
```

Expected: no errors.

**Step 3: Commit**

```bash
git add apps/web/tsconfig.json
git commit -m "chore: enable TypeScript strict mode"
```

---

### Task 15: Configure ESLint and Prettier

**Files:**
- Create: `apps/web/eslint.config.js`
- Create: `apps/web/.prettierrc`
- Modify: `apps/web/package.json` (add lint/format scripts)

**Step 1: Create `apps/web/eslint.config.js`**

```js
import js from "@eslint/js";
import tseslint from "@typescript-eslint/eslint-plugin";
import tsparser from "@typescript-eslint/parser";
import reactPlugin from "eslint-plugin-react";
import reactHooks from "eslint-plugin-react-hooks";

export default [
  js.configs.recommended,
  {
    files: ["**/*.{ts,tsx}"],
    languageOptions: {
      parser: tsparser,
      parserOptions: { ecmaVersion: "latest", sourceType: "module" },
    },
    plugins: {
      "@typescript-eslint": tseslint,
      react: reactPlugin,
      "react-hooks": reactHooks,
    },
    rules: {
      ...tseslint.configs.recommended.rules,
      ...reactHooks.configs.recommended.rules,
      "react/react-in-jsx-scope": "off",
    },
  },
];
```

**Step 2: Create `apps/web/.prettierrc`**

```json
{
  "semi": true,
  "singleQuote": false,
  "tabWidth": 2,
  "trailingComma": "es5",
  "printWidth": 100
}
```

**Step 3: Add scripts to `apps/web/package.json`**

Ensure the `scripts` section includes:

```json
{
  "scripts": {
    "dev": "vite",
    "build": "tsc && vite build",
    "preview": "vite preview",
    "lint": "eslint src",
    "format": "prettier --write src",
    "test": "vitest run"
  }
}
```

**Step 4: Run lint**

```bash
make lint-web
```

Expected: ESLint passes, tsc passes.

**Step 5: Commit**

```bash
git add apps/web/eslint.config.js apps/web/.prettierrc apps/web/package.json
git commit -m "chore: configure ESLint and Prettier for frontend"
```

---

### Task 16: Create minimal Hello World `App.tsx`

**Files:**
- Modify: `apps/web/src/App.tsx`
- Modify: `apps/web/src/main.tsx`

**Step 1: Update `apps/web/src/main.tsx`**

```tsx
import "@fontsource/roboto/300.css";
import "@fontsource/roboto/400.css";
import "@fontsource/roboto/500.css";
import "@fontsource/roboto/700.css";
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import App from "./App";

const queryClient = new QueryClient();

createRoot(document.getElementById("root")!).render(
  <StrictMode>
    <QueryClientProvider client={queryClient}>
      <App />
    </QueryClientProvider>
  </StrictMode>
);
```

**Step 2: Update `apps/web/src/App.tsx`**

```tsx
import { Box, Typography } from "@mui/material";

export default function App() {
  return (
    <Box sx={{ p: 4 }}>
      <Typography variant="h4">NexusHealthcare AI</Typography>
      <Typography variant="body1" sx={{ mt: 1 }}>
        GraphRAG healthcare application — coming soon.
      </Typography>
    </Box>
  );
}
```

**Step 3: Run the dev server**

```bash
make web
```

Expected: Vite starts on port 5173; opening http://localhost:5173 shows "NexusHealthcare AI".

**Step 4: Stop the server (Ctrl+C), run type check**

```bash
make lint-web
```

Expected: no errors.

**Step 5: Commit**

```bash
git add apps/web/src/
git commit -m "feat: add minimal React app with MUI and React Query"
```

---

### Task 17: Create frontend `Dockerfile`

**Files:**
- Create: `apps/web/Dockerfile`

**Step 1: Write the file**

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .

EXPOSE 5173
CMD ["npm", "run", "dev", "--", "--host"]
```

**Step 2: Verify it builds**

```bash
docker build -t graphrag-web apps/web
```

Expected: image builds successfully.

**Step 3: Commit**

```bash
git add apps/web/Dockerfile
git commit -m "chore: add Dockerfile for web service"
```

---

## Phase 4: Documentation

---

### Task 18: Update `README.md`

**Files:**
- Modify: `README.md`

**Step 1: Update the README**

Replace the contents of `README.md` with:

```markdown
# NexusHealthcare AI

NexusHealthcare AI is a GraphRAG-powered healthcare knowledge graph application that enables users to explore connected healthcare data through interactive graph visualizations and natural language queries.

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/) and Docker Compose
- [Node.js 22+](https://nodejs.org/)
- [Python 3.13+](https://www.python.org/)
- [Make](https://www.gnu.org/software/make/)

## Quick Start

### 1. Clone the repository

```bash
git clone <repo-url>
cd graphrag
```

### 2. Configure environment

```bash
cp .env.example .env
# Edit .env with your values (especially NEO4J_PASSWORD and SECRET_KEY)
```

### 3. Install dependencies

```bash
make install
```

### 4. Run the application

**Option A — Local (without Docker):**

```bash
make dev
```

This starts the FastAPI backend (port 8000) and the Vite dev server (port 5173) concurrently. You will need Neo4j running separately or via Docker.

**Option B — Docker Compose:**

```bash
make docker-up
```

This starts all three services (api, web, neo4j) in containers.

### 5. Verify

- Frontend: http://localhost:5173
- API health check: http://localhost:8000/health
- Neo4j browser: http://localhost:7474 (user: neo4j, password: from .env)

## Common Commands

| Command | Description |
|---|---|
| `make dev` | Run API and web concurrently |
| `make api` | Run FastAPI backend only |
| `make web` | Run Vite frontend only |
| `make install` | Install all dependencies |
| `make test` | Run all tests |
| `make lint` | Run all linters |
| `make docker-up` | Start all services via Docker Compose |
| `make docker-down` | Stop Docker Compose services |
| `make clean` | Remove caches and build artifacts |
```

**Step 2: Verify**

```bash
cat README.md
```

Expected: new content with all sections.

**Step 3: Commit**

```bash
git add README.md
git commit -m "docs: update README with setup and run instructions"
```

---

## Phase 5: Integration Smoke Test

---

### Task 19: Full smoke test

**Step 1: Run all linters**

```bash
make lint
```

Expected: both `lint-api` and `lint-web` pass with no errors.

**Step 2: Run all tests**

```bash
make test
```

Expected: backend health test passes; frontend vitest runs with 0 failures.

**Step 3: Start via Docker Compose**

```bash
cp .env.example .env
# Set NEO4J_PASSWORD=password in .env
make docker-up
```

Wait ~30 seconds for Neo4j to initialize.

**Step 4: Verify all services**

```bash
curl http://localhost:8000/health
```

Expected: `{"status":"ok","version":"0.1.0"}`

Open http://localhost:5173 in a browser.
Expected: "NexusHealthcare AI" page loads.

Open http://localhost:7474 in a browser.
Expected: Neo4j browser loads.

**Step 5: Stop services**

```bash
make docker-down
```

**Step 6: Final commit if any cleanup needed**

```bash
git add -A
git commit -m "chore: verify full smoke test passes"
```

---

## Summary

| Phase | Tasks | Key Deliverables |
|---|---|---|
| 1 — Root infra | 1–2 | `.env.example`, `docker-compose.yml` |
| 2 — Backend | 3–11 | FastAPI app, health domain, tests, tooling, Dockerfile |
| 3 — Frontend | 12–17 | React 19 + Vite app, MUI, tooling, Dockerfile |
| 4 — Docs | 18 | Updated README |
| 5 — Integration | 19 | Full smoke test |

**Definition of Done:**
- `make lint` passes
- `make test` passes
- `make docker-up` starts all three services
- `curl http://localhost:8000/health` returns `{"status":"ok"}`
- http://localhost:5173 renders the app
