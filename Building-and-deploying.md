# Building and deploying Tagger

This page describes how to install, build, run, test, and deploy the Tagger application.

## Architecture

The system is made of FastAPI as the backend, sqlite as the database and Vue as the frontend framework. The backend uses SQLAlchemy, which creates the database if needed.

- 'src/' - backend source code
- 'tests/' - backend tests
- 'frontend-src/' - frontend source code
- 'bruno/' - API endpoint tests with Bruno

The frontend is built with Vite and stored in `frontend-src/dist`. The backend serves that directory when it exists, so a normal deployment uses the same HTTPS origin for the page, API, and authentication cookies.

## Prerequisites

For local development you need:

- python 3.13 or newer
- uv 0.13 or newer
- node 22.18 or newer
- npm
- git

The Python dependencies are defined in `pyproject.toml`.
The frontend dependencies are defined in `frontend-src/package.json`.

## Local setup

Clone the repository and enter its root directory:

```sh
git clone https://github.com/DomantasKTU/Tagger.git
cd Tagger
```

### 1. Configure environment variables

Copy the example configuration:

```sh
cp .env.example .env
```

Set at least these values in `.env`:

```dotenv
DATABASE_URL=sqlite:///./<db_name.db>
JWT_SECRET_KEY=<a-random-secret-at-least-32-characters-long>
JWT_ACCESS_TOKEN_EXPIRE_MINUTES=30
JWT_REFRESH_TOKEN_EXPIRE_DAYS=30
JWT_REFRESH_COOKIE_SECURE=true
IMAGE_STORAGE_DIR=<path_to_dir>
```

Generate a suitable secret with:

```sh
openssl rand -hex 32
```

### 2. Create the Python environment

```sh
uv sync
```

### 3. Install and build the frontend

```sh
cd frontend-src
npm ci
npm run build
cd ..
```

The build output is written to `frontend-src/dist`.

### 4. Start the application

Start the FastAPI server after the frontend has been built:

```sh
source .venv/bin/activate
bash startup.sh
```

The application will be available at `http://localhost:8000`.

## Tests

Activate the virtual environment, return to the repository root, and run:

```sh
source .venv/bin/activate
pytest
```

## Azure App Service deployment

The project has a workflow for Azure deployment for web app services using the Python 3.13 runtime.

Configure the following in **Configuration > General settings**:

- Startup command: `bash startup.sh`
- HTTPS Only: enabled

### 2. Configure Github secrets

Add these repository secrets in **GitHub > Settings > Secrets and variables > Actions**:

- `AZURE_WEBAPP_NAME` — the App Service name.
- `AZURE_WEBAPP_PUBLISH_PROFILE` — the XML publish profile downloaded from the App Service overview page.

Pushing to `main` starts deployment automatically. It can also be started manually from **Actions > Deploy to Azure App Service > Run workflow**.

Azure App Service installs the dependencies from `requirements.txt` during deployment.