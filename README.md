# DrainWatch

![From drain images to actionable inspections. An inspector photographs a drain, and an overlay highlights water and waste for review.](docs/assets/drainwatch-overview.png)

[Run locally](#quick-start---run-locally) · [See the workflow](#drainwatch-at-a-glance) · [Explore the architecture](#system-architecture) · [Review model results](#evaluation-results-and-limitations)

AI-powered urban drainage monitoring system. DrainWatch accepts manually submitted drain images, runs transformer-based semantic segmentation to classify water versus solid waste occlusion, computes a per-drain Choke Index, and surfaces critical blockages in a municipal operations dashboard. A Choke Index of 70% or above is classified as critical; operators verify the inspection, create an incident, and assign a field crew. Continuous camera-source ingestion (CCTV and drone feeds on a schedule) is planned but not yet implemented.

This repository contains the full stack: the Python inference backend, the React operations dashboard, the composite training pipeline, and the AWS ECS Fargate deployment configuration. The trained SegFormer checkpoint is not included in the repository (it is 15 MB); see [Model Checkpoint Setup](#model-checkpoint-setup) for how to obtain it.

*The three illustrations in this README are AI-generated concept visuals, not application screenshots or measured model outputs.*

## DrainWatch at a Glance

| 1. Submit | 2. Understand | 3. Respond |
|-----------|---------------|------------|
| Upload a drain image and associate it with a monitored asset. | Inspect the water/waste overlay, Choke Index, and severity band. | Verify the evidence, open an incident, and assign a crew. |

<details>
<summary><strong>Walk through one inspection in 30 seconds</strong></summary>

1. An operator uploads a drain frame through **Analyze Frame**.
2. SegFormer labels the image; DrainWatch saves an inspection with the source image and segmentation overlay.
3. Suppose the visible channel contains **7,500 waste pixels** and **2,500 water pixels**. Its Choke Index is **75%**, placing it in the **Critical** band. These numbers are illustrative.
4. The operator reviews the evidence in **Inspections**, verifies the detection, and creates an incident.
5. In **Dispatch**, the operator selects an available crew and tracks its work order.
6. The crew's completion is recorded; incident closure requires a separate verification of the mitigation.

</details>

---

## Table of Contents

- [DrainWatch at a Glance](#drainwatch-at-a-glance)
- [Quick Start - Run Locally](#quick-start---run-locally)
- [Problem Statement](#problem-statement)
- [System Architecture](#system-architecture)
- [Technology Stack](#technology-stack)
- [AWS Infrastructure](#aws-infrastructure)
- [Machine Learning Pipeline](#machine-learning-pipeline)
- [Backend API](#backend-api)
- [Frontend Dashboard](#frontend-dashboard)
- [Repository Structure](#repository-structure)
- [Local Development](#local-development)
- [Deployment](#deployment)
- [Environment Variables](#environment-variables)
- [API Reference](#api-reference)
- [Initial Account Setup](#initial-account-setup)
- [Model Checkpoint Setup](#model-checkpoint-setup)
- [Security Considerations](#security-considerations)
- [Evaluation Results and Limitations](#evaluation-results-and-limitations)
- [Known Limitations](#known-limitations)

---

## Quick Start - Run Locally

The fastest way to get DrainWatch running on your machine:

**macOS / Linux** - double-click `run.sh` or:

```bash
git clone https://github.com/Rishabh1925/drainwatch.git
cd drainwatch
bash run.sh
```

**Windows** - double-click `run.bat` or:

```cmd
git clone https://github.com/Rishabh1925/drainwatch.git
cd drainwatch
run.bat
```

The script will:
1. Create a Python virtual environment and install dependencies
2. Build the React frontend (requires Node.js)
3. Start the FastAPI server at **http://localhost:8000**

> **Note:** For full inference, place a trained SegFormer checkpoint in `checkpoints/best/`. Without it, the dashboard loads but image analysis returns 503. See [Model Checkpoint Setup](#model-checkpoint-setup).

---

## Problem Statement

Urban municipalities manage thousands of open-drain networks that are monitored entirely reactively. Crews are dispatched only after a drain overflows and damages surrounding zones. There is no automated telemetry capable of detecting solid waste accumulation before a blockage becomes catastrophic.

DrainWatch addresses this by treating each submitted drain image as an inspection. Each uploaded frame is passed through a segmentation model that labels every pixel as either clear water channel, debris occlusion, or surrounding surface. The resulting pixel ratios are converted into a Choke Index score and persisted to a database, giving operations teams a quantitative, searchable record of drain health over time.

---

## System Architecture

```mermaid
flowchart TD
    operator["Operator submits a drain image"] --> dashboard

    dashboard["React dashboard · static bundle"] <-->|"REST API + session cookie"| api["FastAPI · serves UI and API"]
    api --> model["SegFormer-b0 · CPU inference"]
    model --> score["Choke Index + segmentation overlay"]
    score --> persist["Persist evidence and records"]
    persist --> media[("S3 · image evidence")]
    persist --> ops[("Supabase · operational entities")]
    persist -->|"Legacy endpoint"| readings[("DynamoDB · readings")]
    persist -.->|"Local fallback"| local[("Files + JSON / JSONL")]

    classDef primary fill:#eff4ff,stroke:#175cd3,color:#101828
    classDef storage fill:#f8fafc,stroke:#667085,color:#101828
    class dashboard,api,model,score,persist primary
    class media,readings,ops,local storage
```

The entire backend and frontend are packaged into a single Docker image and run as one container on AWS ECS Fargate. The frontend is compiled to a static bundle at build time and served directly by the FastAPI process via `StaticFiles`. There is no separate frontend server.

The diagram follows a manual upload through analysis and storage. Operational entities (including inspections, incidents, users, and sessions) use Supabase when configured, with DynamoDB or local JSONL as alternatives. Legacy readings use a separate time-series store. Scheduled CCTV and drone ingestion is planned and is not part of the active pipeline.

<details>
<summary><strong>Follow the code behind the diagram</strong></summary>

| Stage | Implementation |
|-------|----------------|
| Validate a manual upload | [`analysis.py`](src/drainwatch/api/routers/analysis.py) |
| Load and run SegFormer | [`segformer.py`](src/drainwatch/model/segformer.py) |
| Compute the Choke Index | [`index.py`](src/drainwatch/choke/index.py) |
| Render image evidence | [`overlay.py`](src/drainwatch/choke/overlay.py) |
| Store images and legacy readings | [`storage.py`](src/drainwatch/api/storage.py) |
| Persist operational entities | [`store.py`](src/drainwatch/ops/store.py) |
| Verify inspections and manage dispatch | [`domain.py`](src/drainwatch/ops/domain.py) |

</details>

---

## Technology Stack

**Backend**

| Component | Technology |
|-----------|-----------|
| API framework | FastAPI 0.115+ |
| ML model | SegFormer-b0 (HuggingFace Transformers) |
| Deep learning | PyTorch 2.6 (CPU) |
| Image processing | Pillow |
| Segmentation scoring | Custom Choke Index algorithm |
| Authentication | PBKDF2-HMAC-SHA256 + session cookies (stored in Supabase PostgreSQL) |
| Package management | uv / pyproject.toml |
| Python version | 3.12 |

**Frontend**

| Component | Technology |
|-----------|-----------|
| Framework | React 18 + TypeScript |
| Build tool | Vite |
| Styling | Vanilla CSS (design tokens, no framework) |
| Mapping | Leaflet |
| Icons | Lucide React |
| Fonts | Inter (Google Fonts) |

**Infrastructure**

| Component | Service |
|-----------|---------|
| Container runtime | AWS ECS Fargate |
| Container registry | Amazon ECR |
| Image storage | Amazon S3 |
| Telemetry database | Amazon DynamoDB |
| User management | Supabase (PostgreSQL data store) |
| Logging | Amazon CloudWatch Logs |
| IAM | Custom task execution and task roles |

---

## AWS Infrastructure

DrainWatch is deployed to the `ap-southeast-2` (Sydney) region. The full infrastructure consists of:

**Amazon ECR**

The Docker image is stored in a private ECR repository (`drainwatch`). The image is approximately 1.5 GB and is built for the `linux/amd64` platform to run on ECS Fargate.

**Amazon ECS Fargate**

The container runs as a Fargate task with 1 vCPU and 3 GB of memory. ECS manages availability, restarts, and rolling deploys. The service maintains one running task at all times.

**Amazon S3**

All visual output from the ML pipeline is stored in the `drainwatch-media-prod` bucket. For each analysis, two objects are written: the original source frame uploaded by the operator, and the AI-generated segmentation overlay. When `DRAINWATCH_MEDIA_BASE` is not set, objects are served via presigned URLs (private bucket). When set, the dashboard renders images directly from the configured base URL.

**Amazon DynamoDB**

The `drainwatch-readings` table stores one record per analysis. The partition key is `drain_id` and the sort key is `timestamp`, which allows efficient time-series queries per drain. The table uses on-demand billing so there are no capacity planning requirements.

**IAM Roles**

Two IAM roles are used:

- `ecsTaskExecutionRole` allows ECS to pull the image from ECR and write logs to CloudWatch.
- `drainwatchTaskRole` is the role assumed by the running container. It has scoped permissions to read and write S3 objects under the `drainwatch-*` prefix and to query and write DynamoDB tables under the `drainwatch*` prefix.

**Security Group**

Port 8080 is open to `0.0.0.0/0` so the dashboard is reachable over the public internet. The Fargate task receives a public IP address directly, without a load balancer.

**CloudWatch Logs**

All container stdout and stderr is streamed to the `/ecs/drainwatch` log group.

---

## Machine Learning Pipeline

![Illustrative drain image beside a matching segmentation concept: blue marks water, magenta marks waste, and concrete structure remains untinted.](docs/assets/segmentation-explained.png)

*Concept illustration: the overlay explains the class colours; it is not a prediction from the trained checkpoint.*

**Model**

DrainWatch uses [SegFormer-b0](https://huggingface.co/nvidia/segformer-b0-finetuned-ade-512-512), a transformer-based semantic segmentation model pre-trained on ADE20K. The ADE20K pre-training is intentional: the encoder already represents water, road, earth, and vegetation, which covers the visual vocabulary of urban drainage environments. The classification head is fine-tuned on a composite dataset built from:

- ADE20K water and channel classes
- COCO segmentation masks for debris-related categories
- Custom drain images from the Delhi pilot area (DTU main gate, Bawana Industrial, Narela)

**Choke Index**

After segmentation, each pixel is classified into one of three semantic groups:

1. Clear water channel (passable flow)
2. Solid waste or debris (occlusion)
3. Background surface (drain walls, road)

The Choke Index is computed as the ratio of debris pixels to total drain channel pixels (debris + clear water). A score of 0 means the drain is fully clear. A score of 100 means the visible channel is completely occluded.

```text
                     waste pixels
Choke Index (%) = ─────────────────────── × 100
                  waste + water pixels
```

Background pixels do not enter the denominator. This measures visible channel occlusion, not water flow rate.

Three alert bands are defined:

| Band | Threshold | Meaning |
|------|-----------|---------|
| Clear | Below 40% | No action required |
| Watch | 40% to below 70% | Schedule inspection |
| Critical | 70% or above | Dispatch crew immediately |

**Segmentation Overlay**

For each analysis, a colour-coded overlay image is generated and stored alongside the source frame. Blue pixels represent identified water channel. Magenta pixels represent debris occlusion; surrounding structure remains untinted. This overlay is displayed in the Inspections page of the dashboard.

**CPU Compatibility**

The model runs on CPU in the ECS container. A compatibility patch in `segformer.py` handles a known issue in PyTorch 2.6 where `torch.accelerator.current_accelerator()` raises a `RuntimeError` in CPU-only environments when called by the Transformers library at import time.

---

## Backend API

The FastAPI application exposes the following route groups:

**Analysis** (`/api/analyze`)

Accepts a multipart image upload and an optional drain ID. Runs the segmentation model, computes the Choke Index, generates the overlay, writes both images to S3, and persists the record to DynamoDB. Returns the Choke Index, risk band, image URLs, and class-level pixel breakdown.

**Operations** (`/api/operations`)

Returns aggregated drain health data for the dashboard. Includes all readings, per-drain history, and grouped summaries.

**Auth** (`/api/auth`)

Login, logout, current user, and user management endpoints. Sessions are maintained via HTTP-only cookies. Passwords are hashed with PBKDF2-HMAC-SHA256 with per-user random salts. User records are stored in Supabase PostgreSQL.

**Admin** (`/api/admin`)

User creation, role assignment, and monitoring source registration. Restricted to users with the ADMIN role. Authorization is enforced server-side, not just in the UI.

**Health** (`/health`)

Returns a JSON object indicating whether the model loaded successfully, whether it is from a trained checkpoint, which device it is running on, and which storage backend is active. Used by ECS health checks. The `model_trained` field distinguishes a properly loaded trained checkpoint from other states.

---

## Frontend Dashboard

![Conceptual operator workflow: review segmentation evidence, select a field crew, and record drain-cleaning completion.](docs/assets/field-response.png)

*Concept illustration of the human-operated response workflow; the actual screens are implemented in [`frontend/src/pages`](frontend/src/pages).*

The dashboard is a single-page application served from the same container as the API. After the Vite build, the compiled output is placed at `frontend/dist/` and mounted at the root path by FastAPI.

<details>
<summary><strong>Explore the inspection-to-resolution flowchart</strong></summary>

```mermaid
flowchart TD
    upload["Upload frame"] --> inspection["Inspection · awaiting review"]
    inspection --> review{"Operator reviews evidence"}
    review -->|"False detection"| rejected["Record rejection + reason"]
    review -->|"Verified"| verified["Verified inspection"]
    verified -->|"Operator creates incident"| incident["Incident"]
    incident --> assign["Select crew + dispatch work order"]
    assign --> work["Track field work"]
    work --> completed["Record work-order completion"]
    completed --> mitigation["Verify mitigation separately"]
    mitigation --> closed["Close incident"]

    classDef human fill:#eff4ff,stroke:#175cd3,color:#101828
    classDef done fill:#ecfdf3,stroke:#15803d,color:#14532d
    classDef rejected fill:#fff1f2,stroke:#d92d20,color:#881337
    class review,verified,assign,mitigation human
    class completed,closed done
    class rejected rejected
```

**Reading the workflow:** a critical score indicates priority; verification, incident creation, and crew assignment are operator actions. Completing a work order does not automatically close its incident.

</details>

**Pages**

- **Landing** - Public marketing page describing the system. Accessible without login.
- **Login** - Authentication form. On success, a session cookie is set.
- **Overview** - Fleet-level summary. Shows total drains monitored, number in each alert band, and a recent activity feed.
- **Inspections** - Per-drain inspection list. Each inspection shows the source frame, the segmentation overlay, the Choke Index score, the alert band, and the timestamp.
- **Incidents** - Incidents created from verified inspections, with severity and response state.
- **Dispatch** - Crew assignment interface. Operators can assign field crews to incidents and mark work orders as in progress or resolved.
- **Operational Map** - Leaflet-based map with drain asset markers colour-coded by alert band.
- **Administration** - User management and monitoring source registration. Admin-only.
- **Profile** - User account settings including timezone and notification preferences.
- **History** - Full time-series history for a selected drain.

---

## Repository Structure

```
drainwatch/
|
+-- src/drainwatch/              Python package (backend)
|   +-- api/
|   |   +-- main.py              FastAPI application, lifespan, static file mount
|   |   +-- storage.py           Storage abstraction (S3 + DynamoDB or local)
|   |   +-- scoring.py           Choke Index computation and band classification
|   |   +-- schemas.py           Pydantic request and response models
|   |   +-- routers/
|   |       +-- analysis.py      Image upload and inference endpoint
|   |       +-- auth.py          Login, logout, session management
|   |       +-- operations.py    Dashboard data endpoints
|   |       +-- admin.py         User and source management
|   +-- model/
|   |   +-- segformer.py         SegFormer loading, inference, CPU compatibility patch
|   |   +-- train.py             Fine-tuning script
|   |   +-- evaluate.py          Evaluation metrics
|   |   +-- metrics.py           IoU and accuracy helpers
|   +-- choke/
|   |   +-- index.py             Choke Index algorithm
|   |   +-- overlay.py           Segmentation overlay image generation
|   +-- data/                    Dataset loaders and preprocessing
|   +-- ops/                     Domain models, serialisation, security helpers
|   +-- config.py                Centralised constants and path definitions
|   +-- cli.py                   Command-line tools for training and seeding
|
+-- frontend/                    React + TypeScript (dashboard)
|   +-- src/
|   |   +-- pages/               One file per dashboard page
|   |   +-- components/          AppShell, Sidebar, Map, AnalyzeFrame, UI primitives
|   |   +-- api/                 Typed fetch wrappers for each backend route group
|   |   +-- lib/format.ts        Date, time, and Choke Index formatting utilities
|   +-- index.html
|   +-- vite.config.ts
|   +-- package.json
|
+-- docker/
|   +-- Dockerfile               Multi-stage build: Node (frontend) then Python (runtime)
|   +-- ecs-task-definition.json ECS Fargate task definition (1 vCPU, 3 GB)
|   +-- deploy.sh                One-command build, push, and redeploy script
|
+-- checkpoints/
|   +-- best/                    Trained SegFormer checkpoint (model.safetensors + config.json)
|   +-- training_report.json     Per-epoch training history and best metrics
|
+-- data/
|   +-- local_store/             Local filesystem fallback for images and readings
|
+-- pyproject.toml               Python project metadata and dependencies
+-- .env.example                 Template for required environment variables
```

---

## Local Development

**Prerequisites**

- Python 3.12
- Node.js 20
- uv (Python package manager) or pip

**Backend**

```bash
# Create and activate virtual environment
python -m venv .venv
source .venv/bin/activate

# Install the package and its dependencies
pip install -e .

# Copy the environment variable template and fill in your values
cp .env.example .env

# Start the API server
PYTHONPATH=src uvicorn drainwatch.api.main:app --host 0.0.0.0 --port 8000 --reload
```

The API will be available at `http://localhost:8000`. The health endpoint at `/health` confirms whether the model and storage backends loaded correctly.

**Frontend**

```bash
cd frontend
npm install
npm run dev
```

The development server runs at `http://localhost:5173` and proxies API requests to the backend at port 8000.

**Seeding Local Data**

The CLI includes a seed command that writes synthetic readings with segmentation images to the local store, so the dashboard has data to display without running real analyses:

```bash
PYTHONPATH=src python -m drainwatch.cli seed
```

---

## Deployment

The `docker/deploy.sh` script handles the full build and deploy cycle. It logs into ECR, builds the Docker image, pushes it, registers a new task definition revision, and forces a rolling redeploy of the ECS service.

```bash
bash docker/deploy.sh
```

To deploy manually:

```bash
REGION="ap-southeast-2"
ACCOUNT_ID="328996809086"
ECR_URI="${ACCOUNT_ID}.dkr.ecr.${REGION}.amazonaws.com/drainwatch"

# Authenticate to ECR
aws ecr get-login-password --region $REGION \
  | docker login --username AWS --password-stdin \
    "${ACCOUNT_ID}.dkr.ecr.${REGION}.amazonaws.com"

# Build for linux/amd64 (required for Fargate)
docker build --platform linux/amd64 -f docker/Dockerfile -t ${ECR_URI}:latest .

# Push
docker push ${ECR_URI}:latest

# Force rolling deploy
aws ecs update-service \
  --cluster drainwatch-cluster \
  --service drainwatch-service \
  --task-definition drainwatch \
  --force-new-deployment \
  --region $REGION
```

**Stopping the service to save cost**

When not in active use, scale the service to zero tasks. You pay nothing for Fargate compute while the service is at zero. S3 and DynamoDB continue to persist all data.

```bash
# Stop (free)
aws ecs update-service --cluster drainwatch-cluster \
  --service drainwatch-service --desired-count 0 --region ap-southeast-2

# Resume
aws ecs update-service --cluster drainwatch-cluster \
  --service drainwatch-service --desired-count 1 --region ap-southeast-2
```

---

## Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `SUPABASE_URL` | Yes | Supabase project URL for authentication |
| `SUPABASE_KEY` | Yes | Supabase service role key |
| `DRAINWATCH_BUCKET` | No | S3 bucket name for image storage. If unset, images are stored locally under `data/local_store/` |
| `DRAINWATCH_TABLE` | No | DynamoDB table name for readings. If unset, readings are stored in a local JSON file |
| `DRAINWATCH_MEDIA_BASE` | No | Base URL for publicly accessible S3 images (e.g. `https://bucket.s3.region.amazonaws.com`) |
| `AWS_REGION` | No | AWS region for S3 and DynamoDB clients. Defaults to `ap-south-1` |
| `DRAINWATCH_CHECKPOINT` | No | Path to the trained SegFormer checkpoint directory. Defaults to `checkpoints/best/` |
| `DRAINWATCH_DEVICE` | No | PyTorch device string (`cpu` or `cuda`). Auto-detected if not set |
| `PORT` | No | Port the server listens on. Defaults to `8080` in the container |

The storage backend selection is automatic. If `DRAINWATCH_BUCKET` and `DRAINWATCH_TABLE` are both set, AWS storage is used. Otherwise the system falls back to the local filesystem, which is suitable for development and testing without any cloud credentials.

---

## API Reference

**POST /api/analyze**

Accepts a multipart form with an image file (`image`), `source_id`, `asset_id`, and optional `captured_at`. Requires authentication. Returns the inspection record with blockage analysis.

The Choke Index is computed as `waste_px / (waste_px + water_px)` and reported as `blockage_percentage` (0-100 scale). Severity bands:

| Band | Choke Index | Action |
|------|-------------|--------|
| `normal` | Below 0.40 (40%) | No action |
| `warning` | 0.40 to below 0.70 | Schedule inspection |
| `critical` | 0.70 or above (70%) | Dispatch crew immediately |

**POST /analyze** (legacy)

Accepts a multipart form with one image file and optional `lat`, `lon`, `captured_at`. Returns:

```json
{
  "reading": {
    "reading_id": "a1b2c3d4e5f6",
    "drain_id": "d_28.7604_77.1035",
    "choke_index": 0.50,
    "severity": "watch",
    "waste_px": 5000,
    "water_px": 5000,
    "channel_px": 10000,
    "total_px": 20000,
    "confidence": 0.90,
    "image_url": "/media/readings/.../source.jpg",
    "overlay_url": "/media/readings/.../overlay.png"
  },
  "drain": {
    "drain_id": "d_28.7604_77.1035",
    "latest": { "..." : "..." },
    "reading_count": 1,
    "trend": null,
    "history": [0.50]
  }
}
```

**POST /api/auth/login**

```json
{ "email": "your-email@example.com", "password": "your-password" }
```

Sets an HTTP-only session cookie (`dw_session`) on success. Returns the user object (never includes password material).

**GET /health**

```json
{
  "status": "ok",
  "model_loaded": true,
  "model_trained": true,
  "checkpoint": "checkpoints/best",
  "device": "cpu",
  "storage": "aws",
  "thresholds": {
    "watch": 0.4,
    "critical": 0.7,
    "min_channel_frac": 0.005,
    "min_channel_px_floor": 512,
    "min_confidence": 0.55
  }
}
```

---

## Initial Account Setup

The system does not ship with default credentials. To create the initial administrator account:

1. Run the seed script, which prompts for credentials:
   ```bash
   PYTHONPATH=src python scripts/seed_ops.py
   ```

2. Or create an account via the signup endpoint and then promote it to ADMIN in your Supabase database.

The ADMIN role grants access to user creation, role assignment, and monitoring source registration. Admin authorization is enforced server-side. The frontend hides admin UI from non-admin users as a convenience, but the API refuses unauthorized requests regardless.

---

## Model Checkpoint Setup

The trained SegFormer checkpoint is not included in the Git repository (it is 15 MB and `.gitignore`'d). You must obtain it before inference will work.

**Option A: Copy from a trained environment**

```bash
mkdir -p checkpoints/best
# Copy model.safetensors and config.json into checkpoints/best/
```

**Option B: Train from the composite dataset**

```bash
PYTHONPATH=src python -m drainwatch.cli train
```

The checkpoint directory must contain `config.json` and `model.safetensors`. The application validates the checkpoint at startup and refuses to serve predictions from an untrained or incompatible model.

---

## Security Considerations

- **Secrets**: Environment variables (`SUPABASE_KEY`, AWS credentials) must never be committed to the repository. Use `.env` locally (which is `.gitignore`'d) and AWS Secrets Manager for ECS deployments.
- **Passwords**: Hashed with PBKDF2-HMAC-SHA256 (240,000 iterations, per-user random salt). Password material is never returned in API responses.
- **Sessions**: Token stored as SHA-256 hash server-side. HTTP-only, SameSite=Lax cookies. The `DRAINWATCH_COOKIE_SECURE` variable adds the `Secure` flag, which tells browsers to only send the cookie over HTTPS. **Do not enable it without HTTPS termination** or login will silently break (the browser will refuse to send the session cookie over plain HTTP).
- **HTTPS**: The application serves plain HTTP. TLS must be terminated by a load balancer (ALB) or reverse proxy in front of the container. Once HTTPS is in place, set `DRAINWATCH_COOKIE_SECURE=1` in the ECS task definition. Without HTTPS, do not set this variable.
- **Image storage**: Use private S3 buckets with presigned URLs for sensitive imagery. The `DRAINWATCH_MEDIA_BASE` environment variable controls whether images are served via presigned URLs (omit the variable) or direct public URLs (set the variable).
- **CORS**: Restricted to specific development origins. No wildcard origins.

---

## Evaluation Results and Limitations

The model was trained for 12 epochs on a composite dataset of 3,323 training samples and 586 validation samples.

```mermaid
---
config:
    themeVariables:
        xyChart:
            plotColorPalette: "#175cd3"
---
xychart-beta
    title "Validation checkpoint-selection score by epoch"
    x-axis "Epoch" [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12]
    y-axis "Mean water + waste IoU" 0 --> 1
    line [0.5472, 0.5858, 0.6286, 0.6090, 0.5799, 0.6492, 0.6481, 0.6544, 0.6513, 0.6727, 0.6788, 0.6930]
```

*Source: [`checkpoints/training_report.json`](checkpoints/training_report.json). The curve shows validation performance used to select the checkpoint, not independent test-set performance.*

| Metric | Value | Note |
|--------|-------|------|
| Best epoch | 12 | |
| Selection score (mean water+waste IoU) | 0.693 | Used for checkpoint selection |
| Validation mIoU | 0.770 | Includes easy structure class |
| Structure IoU | 0.925 | |
| Water IoU | 0.715 | |
| Waste IoU | 0.671 | |

**Limitations:**

- These are **validation set metrics**, not independent test-set results. No held-out test set has been evaluated.
- The composite dataset combines ADE20K water classes, COCO debris masks, and custom Delhi drain images. Cross-domain generalization to unseen camera types, lighting conditions, or geographies has not been measured.
- Multiple frames from the same recording location may appear in both training and validation splits. Frame-level leakage has not been formally audited.
- The Choke Index is a pixel-ratio metric and does not measure volumetric flow.

---

## Known Limitations

- **No continuous CCTV ingestion**: The system currently accepts manually submitted frames. A camera-source ingestion service that captures frames on a schedule is planned but not yet implemented.
- **No independent test-set evaluation**: Reported metrics are from the validation split used during training.
- **Single-container deployment**: The current architecture runs the API, model, and frontend in one container. This is suitable for the current scale but would need separation for high availability.
- **No HTTPS termination**: TLS must be provided by an external load balancer.
- **No email transport**: Password reset and access requests are recorded but not emailed.
