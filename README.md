# DeployTrack

DeployTrack is a lightweight Flask application for tracking application deployments — build numbers, versions, statuses, and target environments — through a simple web UI and JSON-backed REST API.

## Features

- View deployment history (build, version, status, environment)
- Trigger a new deployment via the API
- Update the status of an existing deployment
- Health and info endpoints for monitoring
- Dockerized for easy local run or deployment

## Tech Stack

- **Backend:** Python (Flask)
- **Data storage:** JSON file (`deployments.json`)
- **Containerization:** Docker

## Getting Started

### Run locally

```bash
pip install -r requirements.txt
python app.py
```

The app will be available at `http://localhost:5000`.

### Run with Docker

```bash
docker build -t deploytrack .
docker run -p 5000:5000 deploytrack
```

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/` | Web UI showing deployment history |
| GET | `/api/health` | Health check for application, API, and server |
| GET | `/api/info` | Application name, version, and environment |
| GET | `/api/deployments` | List all deployments |
| POST | `/api/deploy` | Start a new deployment (auto-increments build/version) |
| PUT | `/api/deployments/<build>/status` | Update the status of a specific deployment |

### Example: Trigger a deployment

```bash
curl -X POST http://localhost:5000/api/deploy
```

### Example: Update deployment status

```bash
curl -X PUT http://localhost:5000/api/deployments/5/status \
  -H "Content-Type: application/json" \
  -d '{"status": "SUCCESS"}'
```

## Project Structure

```
.
├── app.py              # Flask application and API routes
├── deployments.json    # Deployment records (auto-created on first run)
├── requirements.txt    # Python dependencies
├── Dockerfile           # Container build definition
├── templates/           # HTML templates
└── static/              # Static assets (CSS/JS)
```
