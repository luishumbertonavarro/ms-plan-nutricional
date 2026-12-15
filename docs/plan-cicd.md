# Plan — CI/CD completo de ms-plan-nutricional

> Plan pendiente de ejecutar. Estado del repo al escribirlo: `main` = `8a466d0`, `origin/develop` con 2 commits
> extra (`ruff format` en lint-staged y `pytest tests/unit` en el hook).

## Enunciado de la tarea

Se pide realizar la implementación del ciclo de CI/CD de cada uno de los microservicios. Mínimamente:

- **Antes del commit**
  - Hooks pre-commit que realicen el formateo del código.
  - Hooks pre-commit que ejecuten los unit tests.
- **Después del commit**, un flujo de CI con:
  - Compilación del código fuente.
  - Análisis de código mediante SonarCloud.
  - Reporte de code coverage en SonarCloud.
- **Cuando se decida hacer el release**:
  - Ciclo con 2 jobs: compilación y release.
  - El job de compilación ejecuta compilación y tests.
  - El job de release ejecuta los comandos para hacer el release en una VM en internet (DigitalOcean u otra),
    p. ej. por SSH + Docker.
  - Luego del release, monitoreo del servidor de producción con alguna herramienta (aunque sea solo logs).
- **Repositorio**
  - Ramas principales (`main` y `develop`) bloqueadas para commit directo.
  - El action de **Build** solo se ejecuta al abrir un pull request o cuando se solicita un review.
  - El action de **Release** solo se ejecuta en push a `master`/`main`.
- Video de presentación corto, claro y conciso de todo lo anterior y de cómo se ejecuta.

## Context

Hoy existe casi todo, pero no encaja con el enunciado:

- `ci.yml` dispara en `master`, pero la rama por defecto del remoto es **`main`** → el CI no corre en `main`.
- Build y deploy están en un solo workflow con 3 jobs (`build`, `docker`, `deploy`) y corre también en push.
- El hook (en `main`) solo hace `ruff check --fix`; `origin/develop` ya tiene 2 commits que añaden
  `ruff format` a lint-staged y `pytest tests/unit` al hook → se parte de ahí.
- No hay monitoreo. Elegido: **Prometheus + Grafana**.
- Formateo: **un commit masivo** `ruff format` (83 archivos) y luego el CI lo verifica.
- La EC2 está apagada: el código se prepara sin ella; se enciende para la prueba final.

## Flujo de ramas

Rama `feature/cicd` desde `origin/develop` → PR a `develop` (dispara Build) → PR `develop → main` (Build) →
merge = push a `main` (dispara Release). Así queda demostrado todo el ciclo en el video.

## Cambios

### 1. Hooks pre-commit (`.husky/pre-commit`, `package.json`)
- Tomar lo de `develop`: lint-staged con `["uv run ruff format", "uv run ruff check --fix"]` (re-indentar el
  JSON a 2 espacios) y `uv run pytest tests/unit -q -x` tras `npx lint-staged`.
- Commit aparte `style: aplica ruff format a todo el repositorio` (sin cambios de lógica; verificar con la suite).
- Añadir `.git-blame-ignore-revs` con el SHA de ese commit.

### 2. Workflow Build — `.github/workflows/build.yml` (reemplaza `ci.yml`)
```yaml
on:
  pull_request:
    branches: [main, develop]
    types: [opened, synchronize, reopened, review_requested]
```
Un job: checkout (fetch-depth 0) → setup-uv → `uv sync --locked` → **compilación**
(`uv run python -m compileall -q src` + `uv build`) → `ruff format --check` + `ruff check` →
`pytest tests/unit --cov --cov-report=xml:coverage.xml` → SonarCloud (importa `coverage.xml`, ya configurado
en `sonar-project.properties`). Se borra `ci.yml` y se actualiza el badge del README.

### 3. Workflow Release — `.github/workflows/release.yml`
`on: push: branches: [main]` (+ `workflow_dispatch`). **Dos jobs:**
- `build` — "Compilación y tests": uv sync → compileall → ruff → pytest unit + cobertura → `docker build`
  y push a Docker Hub (`:latest`, `:<sha>`). La imagen es el artefacto compilado.
- `release` — `needs: build`: configurar clave SSH → `scp` de `deploy/` (compose, deploy.sh, `monitoring/`)
  y `bd-ms-plan-nutricional.sql` → `ssh … deploy/deploy.sh <sha> <imagen>`. Reutilizar el bloque SSH del job
  `deploy` actual de `ci.yml`. `concurrency: deploy-produccion`.

### 4. Monitoreo: Prometheus + Grafana
- **App**: `uv add prometheus-fastapi-instrumentator` y en `src/plan_nutricional/presentation/api/main.py`
  `Instrumentator().instrument(app).expose(app, include_in_schema=False)` → `/metrics` (fuera del OpenAPI y sin
  `proteger`, como `/health`). Revisar `tests/unit/presentation/test_composicion_de_la_app.py` (filtra
  `APIRoute`, no debería romperse) y añadir un test unitario de que `/metrics` está registrada
  (skill `testing-plan-nutricional`).
- **`deploy/docker-compose.prod.yml`**: servicios `prometheus` (retención 7d, `mem_limit`), `node_exporter`
  (CPU/RAM/disco del host) y `grafana` (puerto `3000`, password desde `GRAFANA_ADMIN_PASSWORD` del `.env`).
  Prometheus sin puerto público.
- **`deploy/monitoring/`**: `prometheus.yml` (scrape `plan_nutricional_api:8000/metrics` y
  `node_exporter:9100`), `grafana/provisioning/datasources/prometheus.yml` y
  `grafana/provisioning/dashboards/` con un dashboard JSON (req/s, latencia p95, 5xx por ruta, CPU/RAM, `up`).
- **Logs**: `deploy/logs.sh` (`docker compose logs -f --tail=200 <servicio>`) + driver `json-file` con rotación
  (`max-size: 10m`) en todos los servicios.
- `setup-server.sh`: añadir `GRAFANA_ADMIN_PASSWORD` aleatoria al `.env` (idempotente) e imprimirla.
- `deploy.sh`: tras el health check de la API, comprobar que Prometheus responde `/-/ready`.
- t3.micro (1 GB + 1 GB swap): poner `mem_limit` a Prometheus/Grafana.

### 5. Protección de ramas (`main`, `develop`) — manual en GitHub
Settings → Rules → Ruleset sobre `main` y `develop`: *Require a pull request*, *Require status checks*
(job del Build), *Block force pushes*, *Restrict deletions*. Documentarlo en el README.

### 6. Documentación
- README: sección CI/CD (flujo hook → Build → Release → monitoreo, secrets, Grafana `http://<IP>:3000`,
  protección de ramas) y badges de Build/Release.
- `CLAUDE.md` y skill `ci-quality-plan-nutricional`: actualizar (formateador, workflows separados, rama `main`,
  monitoreo). Quitar "No hay formateador".
- Guion del video (≈5 min) en `docs/guion-video-cicd.md`: commit con hook fallando/pasando → PR → Build +
  SonarCloud → merge a main → Release (2 jobs) → app en EC2 → Grafana/logs → push directo a main rechazado.

### 7. Preparación de la EC2
- Encender la instancia. Sin **Elastic IP** la IP pública cambia → actualizar el secret `SSH_HOST`.
- Abrir el puerto `3000` (Grafana) en el Security Group además del de la API.
- Re-ejecutar `setup-server.sh` una vez (añade `GRAFANA_ADMIN_PASSWORD`).
- Secrets necesarios: `SONAR_TOKEN`, `DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN`, `SSH_HOST`, `SSH_USER`,
  `SSH_PRIVATE_KEY`.

## Archivos críticos
`.husky/pre-commit`, `package.json`, `.github/workflows/build.yml` (nuevo), `.github/workflows/release.yml`
(nuevo), `.github/workflows/ci.yml` (borrar), `deploy/docker-compose.prod.yml`, `deploy/deploy.sh`,
`deploy/setup-server.sh`, `deploy/monitoring/**` (nuevo), `src/plan_nutricional/presentation/api/main.py`,
`pyproject.toml`/`uv.lock`, `README.md`, `CLAUDE.md`, `.claude/skills/ci-quality-plan-nutricional/`.

## Verificación
1. Local: `uv run ruff format --check .`, `uv run ruff check .`, `uv run pytest tests/unit --cov` (≥ 80 %).
2. Hook: stagear un `.py` mal formateado → el commit lo formatea; romper un test → el commit se aborta.
3. `/metrics`: `uv run fastapi dev main.py` y `curl localhost:8000/metrics`.
4. Monitoreo local: `docker compose -f deploy/docker-compose.prod.yml config` valida; levantar con un `.env` de
   prueba y ver targets `UP` en Prometheus y el dashboard en Grafana.
5. GitHub: PR a `develop` → corre solo **Build** + Sonar con cobertura; merge a `main` → corre solo **Release**
   con 2 jobs; con la EC2 encendida, `curl http://<IP>:8000/health` y Grafana en `:3000`.
6. `git push origin main` directo → rechazado por el ruleset.
