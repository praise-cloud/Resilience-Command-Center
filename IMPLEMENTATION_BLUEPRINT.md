# Resilience Command Center (RCC) — Implementation Blueprint

This document is the **build plan** for RCC. It covers everything needed to go from concept to working software. Use it as a roadmap, task list, and technical reference during development.

---

## 1. Overview & Goals

### MVP Definition

The MVP (Minimum Viable Product) of RCC must allow a DevOps engineer to:

1. Create and manage multiple client projects
2. Connect a GitHub/GitLab repository to a project
3. See a visual representation of the CI/CD pipeline
4. View pipeline code side-by-side with the visual representation
5. Get AI-powered analysis when a pipeline fails
6. See basic health metrics for connected projects
7. Receive unified notifications from connected tools

### Success Criteria

| Criterion | Target |
|-----------|--------|
| New project onboarding time | < 15 minutes |
| Pipeline visual loads | < 3 seconds |
| AI analysis returns | < 10 seconds |
| Number of concurrent projects | 10+ without degradation |
| Notification delivery latency | < 30 seconds |

---

## 2. Technology Stack Deep-Dive

### Backend: FastAPI (Python)

```
Why FastAPI?
├── Performance — async support, on par with Node.js/Go for API workloads
├── Automatic OpenAPI docs — every endpoint is documented and testable via /docs
└── Python ecosystem — direct access to boto3 (AWS), PyGithub, GitPython, prometheus-api-client
```

**Key libraries:**
```
fastapi, uvicorn, pydantic, sqlalchemy, alembic
httpx (async HTTP client for connectors)
celery, redis (background tasks + caching)
python-jose, passlib (auth)
boto3 (AWS SDK)
PyGithub (GitHub API)
python-gitlab (GitLab API)
prometheus-api-client, grafana-api-client
openai, anthropic, ollama (AI — pluggable)
```

### Frontend: Next.js + React + TypeScript

```
Why Next.js?
├── SSR (Server-Side Rendering) — initial dashboard load is fast
├── API routes — can serve as BFF (Backend For Frontend) if needed
├── Built-in WebSocket support (via socket.io or native)
└── TypeScript — catches type errors at compile time, not runtime
```

**Key libraries:**
```
react, next.js, typescript
tailwindcss (styling)
react-flow (pipeline visualization, architecture diagrams)
monaco-editor (code editor — same engine as VS Code)
recharts, d3.js (charts, graphs, cost trends)
@microsoft/fetch-event-source (SSE for streaming AI responses)
socket.io-client (real-time updates)
```

### Database: PostgreSQL

**Why not a NoSQL database?** The data model for RCC is highly relational — projects have connections, connections have configs, pipelines have stages, stages have runs, runs have logs. SQL handles this naturally.

**Extensions needed:**
- `pgcrypto` — for encrypting stored credentials
- `uuid-ossp` — for UUID primary keys

### Cache & Real-Time: Redis

Redis serves three purposes in RCC:
1. **Cache** — Store recent metrics, pipeline status, AI responses to avoid redundant processing
2. **Pub/Sub** — Real-time event bus for WebSocket updates (pipeline status change → push to all connected browsers)
3. **Celery Broker** — Queue background tasks (connector data fetching, AI analysis, report generation)

### AI/LLM: Pluggable Architecture

RCC supports multiple LLM providers through a common interface:

```python
class LLMProvider(ABC):
    @abstractmethod
    async def analyze_pipeline_failure(self, logs: str, context: dict) -> AnalysisResult: ...
    @abstractmethod
    async def answer_question(self, question: str, context: dict) -> AnswerResult: ...
    @abstractmethod
    async def suggest_fix(self, code: str, error: str) -> FixSuggestion: ...

class OpenAIProvider(LLMProvider): ...
class AnthropicProvider(LLMProvider): ...
class OllamaProvider(LLMProvider): ...
```

---

## 3. Project Structure

```
resilience-command-center/
├── backend/
│   ├── app/
│   │   ├── __init__.py
│   │   ├── main.py                 # FastAPI app entry point
│   │   ├── config.py               # Environment config
│   │   ├── database.py             # SQLAlchemy setup
│   │   ├── models/                  # SQLAlchemy models
│   │   │   ├── __init__.py
│   │   │   ├── project.py
│   │   │   ├── connection.py
│   │   │   ├── pipeline.py
│   │   │   ├── health.py
│   │   │   ├── notification.py
│   │   │   └── audit.py
│   │   ├── schemas/                 # Pydantic schemas
│   │   │   ├── __init__.py
│   │   │   ├── project.py
│   │   │   ├── pipeline.py
│   │   │   └── ...
│   │   ├── api/                     # Route handlers
│   │   │   ├── __init__.py
│   │   │   ├── projects.py
│   │   │   ├── pipelines.py
│   │   │   ├── health.py
│   │   │   ├── notifications.py
│   │   │   ├── security.py
│   │   │   ├── finops.py
│   │   │   ├── editor.py
│   │   │   ├── ai.py
│   │   │   └── auth.py
│   │   ├── connectors/              # Tool integrations
│   │   │   ├── __init__.py
│   │   │   ├── base.py             # Base connector class
│   │   │   ├── github.py
│   │   │   ├── gitlab.py
│   │   │   ├── aws.py
│   │   │   ├── prometheus.py
│   │   │   ├── grafana.py
│   │   │   ├── pagerduty.py
│   │   │   └── slack.py
│   │   ├── services/                # Business logic
│   │   │   ├── __init__.py
│   │   │   ├── project_service.py
│   │   │   ├── discovery_service.py
│   │   │   ├── pipeline_service.py
│   │   │   ├── health_service.py
│   │   │   ├── notification_service.py
│   │   │   ├── editor_service.py
│   │   │   ├── cost_service.py
│   │   │   └── security_service.py
│   │   ├── ai/                      # AI engine
│   │   │   ├── __init__.py
│   │   │   ├── base.py
│   │   │   ├── openai_provider.py
│   │   │   ├── anthropic_provider.py
│   │   │   ├── ollama_provider.py
│   │   │   ├── context_builder.py  # Builds context for AI queries
│   │   │   └── prompts.py          # Prompt templates
│   │   ├── tasks/                   # Celery tasks
│   │   │   ├── __init__.py
│   │   │   ├── connector_tasks.py
│   │   │   ├── ai_tasks.py
│   │   │   └── notification_tasks.py
│   │   ├── websocket/               # Real-time
│   │   │   ├── __init__.py
│   │   │   └── manager.py
│   │   └── utils/
│   │       ├── __init__.py
│   │       ├── encryption.py
│   │       └── webhook_verifier.py
│   ├── alembic/                     # Database migrations
│   ├── requirements.txt
│   ├── Dockerfile
│   └── docker-compose.yml
├── frontend/
│   ├── app/
│   │   ├── layout.tsx
│   │   ├── page.tsx                # Portfolio View
│   │   ├── projects/
│   │   │   ├── [id]/
│   │   │   │   ├── page.tsx        # Project Dashboard
│   │   │   │   ├── pipelines/
│   │   │   │   │   └── page.tsx    # Pipeline View
│   │   │   │   ├── health/
│   │   │   │   │   └── page.tsx    # Health Dashboard
│   │   │   │   ├── security/
│   │   │   │   │   └── page.tsx    # Security Hub
│   │   │   │   ├── finops/
│   │   │   │   │   └── page.tsx    # FinOps Dashboard
│   │   │   │   ├── architecture/
│   │   │   │   │   └── page.tsx    # Architecture Explorer
│   │   │   │   ├── editor/
│   │   │   │   │   └── page.tsx    # Visual + Code Editor
│   │   │   │   └── settings/
│   │   │   │       └── page.tsx    # Project Settings
│   │   │   └── new/
│   │   │       └── page.tsx        # New Project Wizard
│   │   └── notifications/
│   │       └── page.tsx            # Notification Center
│   ├── components/
│   │   ├── pipeline/
│   │   │   ├── PipelineFlow.tsx    # Visual pipeline (React Flow)
│   │   │   ├── PipelineCode.tsx    # Code panel (Monaco)
│   │   │   └── PipelineHistory.tsx
│   │   ├── health/
│   │   │   ├── HealthSummary.tsx
│   │   │   ├── MetricsPanel.tsx
│   │   │   └── UptimeGraph.tsx
│   │   ├── architecture/
│   │   │   ├── ArchitectureGraph.tsx
│   │   │   └── ResourcePanel.tsx
│   │   ├── security/
│   │   │   ├── VulnerabilitySummary.tsx
│   │   │   └── SecurityLayers.tsx
│   │   ├── finops/
│   │   │   ├── CostBreakdown.tsx
│   │   │   └── SavingsOpportunities.tsx
│   │   ├── notifications/
│   │   │   ├── AlertFeed.tsx
│   │   │   └── AlertCard.tsx
│   │   ├── ai/
│   │   │   ├── AIChatPanel.tsx
│   │   │   └── AIAnalysisCard.tsx
│   │   └── shared/
│   │       ├── Sidebar.tsx
│   │       ├── TopBar.tsx
│   │       ├── ResilienceScore.tsx
│   │       └── ProjectCard.tsx
│   ├── lib/
│   │   ├── api.ts                  # API client
│   │   ├── websocket.ts            # WebSocket client
│   │   └── utils.ts
│   ├── package.json
│   ├── Dockerfile
│   └── next.config.js
├── infrastructure/
│   ├── terraform/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   └── docker-compose.yml
└── README.md
```

---

## 4. Database Schema Design

### Core Tables

```sql
-- Projects (each client = one project)
CREATE TABLE projects (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    client_name     VARCHAR(255),
    description     TEXT,
    resilience_score DECIMAL(5,2) DEFAULT 0,
    health_status   VARCHAR(20) DEFAULT 'unknown',  -- green, yellow, red, unknown
    monthly_cost    DECIMAL(12,2) DEFAULT 0,
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW()
);

-- Connected tools / connectors per project
CREATE TABLE connections (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID REFERENCES projects(id) ON DELETE CASCADE,
    tool_type       VARCHAR(50) NOT NULL,  -- github, gitlab, aws, prometheus, etc.
    label           VARCHAR(255),          -- friendly name
    config_encrypted TEXT NOT NULL,         -- encrypted JSON with API keys, tokens
    status          VARCHAR(20) DEFAULT 'disconnected',  -- connected, error, disconnected
    last_sync_at    TIMESTAMPTZ,
    created_at      TIMESTAMPTZ DEFAULT NOW()
);

-- Pipeline definitions (discovered from repos)
CREATE TABLE pipelines (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID REFERENCES projects(id) ON DELETE CASCADE,
    source_connector VARCHAR(50) NOT NULL,  -- github, gitlab, etc.
    filename        VARCHAR(500),           -- relative path in repo
    raw_content     TEXT,                   -- original YAML/JSON
    parsed_stages   JSONB,                  -- parsed stages array
    branch          VARCHAR(255) DEFAULT 'main',
    last_run_status VARCHAR(20),
    last_run_at     TIMESTAMPTZ,
    created_at      TIMESTAMPTZ DEFAULT NOW()
);

-- Pipeline run history
CREATE TABLE pipeline_runs (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    pipeline_id     UUID REFERENCES pipelines(id) ON DELETE CASCADE,
    run_id          VARCHAR(255),           -- external run ID from CI tool
    status          VARCHAR(20),            -- queued, running, passed, failed, cancelled
    trigger         VARCHAR(50),            -- push, pr, manual, schedule
    branch          VARCHAR(255),
    commit_sha      VARCHAR(40),
    duration_seconds INTEGER,
    stages          JSONB,                  -- per-stage status + timing
    logs_url        TEXT,
    raw_logs        TEXT,                   -- truncated logs for AI analysis
    ai_analysis     JSONB,                  -- AI analysis result
    error_summary   TEXT,
    created_at      TIMESTAMPTZ DEFAULT NOW()
);

-- Health metrics snapshots
CREATE TABLE health_snapshots (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID REFERENCES projects(id) ON DELETE CASCADE,
    source          VARCHAR(50),            -- prometheus, cloudwatch, etc.
    service_name    VARCHAR(255),
    metric_type     VARCHAR(50),            -- uptime, latency, error_rate, cpu, memory
    metric_value    DECIMAL(12,4),
    unit            VARCHAR(50),
    recorded_at     TIMESTAMPTZ DEFAULT NOW()
);

-- Alerts / Notifications
CREATE TABLE alerts (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID REFERENCES projects(id) ON DELETE CASCADE,
    source          VARCHAR(50),            -- pagerduty, cloudwatch, prometheus, etc.
    source_alert_id VARCHAR(255),           -- original alert ID from source
    title           VARCHAR(500),
    description     TEXT,
    severity        VARCHAR(10),            -- P0, P1, P2, P3
    status          VARCHAR(20) DEFAULT 'open',  -- open, acknowledged, resolved
    ai_priority     INTEGER,                -- AI-calculated priority score
    ai_context      JSONB,                  -- AI-enriched context
    acknowledged_at TIMESTAMPTZ,
    resolved_at     TIMESTAMPTZ,
    created_at      TIMESTAMPTZ DEFAULT NOW()
);

-- Security findings
CREATE TABLE security_findings (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID REFERENCES projects(id) ON DELETE CASCADE,
    source          VARCHAR(50),            -- trivy, semgrep, aws-security-hub, etc.
    title           VARCHAR(500),
    severity        VARCHAR(20),            -- CRITICAL, HIGH, MEDIUM, LOW
    resource_type   VARCHAR(100),
    resource_id     VARCHAR(500),
    description     TEXT,
    remediation     TEXT,
    status          VARCHAR(20) DEFAULT 'open',
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    resolved_at     TIMESTAMPTZ
);

-- Cost data (aggregated daily)
CREATE TABLE cost_daily (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID REFERENCES projects(id) ON DELETE CASCADE,
    date            DATE NOT NULL,
    service         VARCHAR(100),
    amount          DECIMAL(12,4),
    tags            JSONB,
    UNIQUE(project_id, date, service)
);

-- Audit log
CREATE TABLE audit_logs (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID REFERENCES projects(id) ON DELETE CASCADE,
    user_id         VARCHAR(255),
    action          VARCHAR(50),            -- created, updated, deleted, pushed, rolled_back
    resource_type   VARCHAR(50),
    resource_id     VARCHAR(255),
    details         JSONB,
    ip_address      INET,
    created_at      TIMESTAMPTZ DEFAULT NOW()
);
```

### Indexes

```sql
CREATE INDEX idx_connections_project ON connections(project_id);
CREATE INDEX idx_pipelines_project ON pipelines(project_id);
CREATE INDEX idx_pipeline_runs_pipeline ON pipeline_runs(pipeline_id);
CREATE INDEX idx_pipeline_runs_status ON pipeline_runs(status);
CREATE INDEX idx_pipeline_runs_created ON pipeline_runs(created_at DESC);
CREATE INDEX idx_health_snapshots_project ON health_snapshots(project_id);
CREATE INDEX idx_health_snapshots_time ON health_snapshots(recorded_at DESC);
CREATE INDEX idx_alerts_project ON alerts(project_id);
CREATE INDEX idx_alerts_severity ON alerts(severity);
CREATE INDEX idx_alerts_status ON alerts(status);
CREATE INDEX idx_alerts_created ON alerts(created_at DESC);
CREATE INDEX idx_security_project ON security_findings(project_id);
CREATE INDEX idx_security_severity ON security_findings(severity);
CREATE INDEX idx_cost_project_date ON cost_daily(project_id, date);
CREATE INDEX idx_audit_project ON audit_logs(project_id);
CREATE INDEX idx_audit_created ON audit_logs(created_at DESC);
```

---

## 5. API Design

### REST Endpoints

#### Projects

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/v1/projects` | List all projects |
| `POST` | `/api/v1/projects` | Create a new project |
| `GET` | `/api/v1/projects/{id}` | Get project details |
| `PATCH` | `/api/v1/projects/{id}` | Update project |
| `DELETE` | `/api/v1/projects/{id}` | Delete project |

#### Connections

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/v1/projects/{id}/connections` | List connections for project |
| `POST` | `/api/v1/projects/{id}/connections` | Add a connection |
| `PATCH` | `/api/v1/projects/{id}/connections/{conn_id}` | Update connection config |
| `DELETE` | `/api/v1/projects/{id}/connections/{conn_id}` | Remove connection |
| `POST` | `/api/v1/projects/{id}/connections/{conn_id}/test` | Test connection |
| `GET` | `/api/v1/projects/{id}/discovery` | Run auto-discovery scan |

#### Pipelines

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/v1/projects/{id}/pipelines` | List pipelines |
| `GET` | `/api/v1/projects/{id}/pipelines/{p_id}` | Get pipeline details + visual data |
| `GET` | `/api/v1/projects/{id}/pipelines/{p_id}/runs` | List pipeline runs |
| `GET` | `/api/v1/projects/{id}/pipelines/{p_id}/runs/{r_id}` | Get run details + logs |
| `POST` | `/api/v1/projects/{id}/pipelines/{p_id}/runs/{r_id}/analyze` | Trigger AI analysis |

#### Health

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/v1/projects/{id}/health` | Get current health summary |
| `GET` | `/api/v1/projects/{id}/health/metrics` | Get time-series metrics |
| `GET` | `/api/v1/projects/{id}/health/services` | List monitored services |

#### Security

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/v1/projects/{id}/security` | Get security summary |
| `GET` | `/api/v1/projects/{id}/security/findings` | List security findings |
| `PATCH` | `/api/v1/projects/{id}/security/findings/{f_id}` | Update finding status |

#### FinOps

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/v1/projects/{id}/costs` | Get cost summary |
| `GET` | `/api/v1/projects/{id}/costs/breakdown` | Cost by service/date |
| `GET` | `/api/v1/projects/{id}/costs/savings` | Savings opportunities |

#### Notifications

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/v1/projects/{id}/alerts` | List alerts (filtered, paginated) |
| `PATCH` | `/api/v1/alerts/{id}` | Acknowledge/resolve alert |
| `POST` | `/api/v1/projects/{id}/alert-rules` | Create alert routing rule |

#### Editor

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/v1/projects/{id}/editor/tree` | Get repo file tree |
| `GET` | `/api/v1/projects/{id}/editor/file` | Get file content |
| `PUT` | `/api/v1/projects/{id}/editor/file` | Save file (commit + push) |
| `POST` | `/api/v1/projects/{id}/editor/preview` | Dry-run (Terraform plan, etc.) |

#### AI

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/api/v1/projects/{id}/ai/query` | Ask AI a question (returns streamed response via SSE) |
| `POST` | `/api/v1/ai/analyze-pipeline` | Analyze specific pipeline failure |
| `POST` | `/api/v1/ai/analyze-costs` | Analyze cost anomaly |
| `POST` | `/api/v1/ai/suggest-fix` | Suggest fix for code/error |

#### Webhooks (from external tools)

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/api/v1/webhooks/github` | GitHub webhook receiver |
| `POST` | `/api/v1/webhooks/gitlab` | GitLab webhook receiver |
| `POST` | `/api/v1/webhooks/prometheus` | Prometheus Alertmanager webhook |
| `POST` | `/api/v1/webhooks/pagerduty` | PagerDuty webhook |

### Real-Time (WebSocket)

```
ws://rcc.local/ws/projects/{id}

Events from server:
├── pipeline.status_changed    — Pipeline run status update
├── health.alert              — New health alert
├── notification.new          — New notification
├── security.finding          — New security finding
├── cost.anomaly              — Cost anomaly detected
└── ai.analysis_ready          — Async AI analysis completed
```

---

## 6. Phase 1 — Core & Pipelines

### Goal
A working dashboard where you can create projects, connect GitHub repos, view pipelines visually + in code.

### Build Tasks

#### Backend

| Task | Files | Details |
|------|-------|---------|
| **1.1. Project CRUD** | `models/project.py`, `api/projects.py`, `services/project_service.py` | Create, list, update, delete projects |
| **1.2. Database setup** | `database.py`, `alembic/` | SQLAlchemy setup, initial migration |
| **1.3. GitHub connector (read)** | `connectors/github.py`, `connectors/base.py` | Authenticate, list repos, fetch workflow files |
| **1.4. Pipeline parser** | `services/pipeline_service.py` | Parse GitHub Actions YAML into structured stages |
| **1.5. Pipeline API** | `api/pipelines.py` | Endpoints for pipeline list, detail, runs |
| **1.6. Webhook handler (GitHub)** | `api/webhooks.py` | Receive GitHub push/workflow webhooks |
| **1.7. Auth (basic)** | `api/auth.py`, `models/user.py` | JWT-based auth, API key support |

#### Frontend

| Task | Files | Details |
|------|-------|---------|
| **1.8. Project scaffold** | `layout.tsx`, `app/page.tsx` | Next.js setup, sidebar navigation, portfolio view |
| **1.9. New Project wizard** | `app/projects/new/page.tsx` | Step-by-step: name → repo URL → connect |
| **1.10. Project Dashboard** | `app/projects/[id]/page.tsx` | Health summary cards, recent runs, active alerts |
| **1.11. Pipeline Flow (visual)** | `components/pipeline/PipelineFlow.tsx` | React Flow rendering of pipeline stages |
| **1.12. Pipeline Code panel** | `components/pipeline/PipelineCode.tsx` | Monaco Editor showing pipeline YAML |
| **1.13. Pipeline View page** | `app/projects/[id]/pipelines/page.tsx` | Side-by-side visual + code layout |

### Integration Points

```
GitHub Webhook → Backend receives → Updates pipeline_runs → WebSocket push → Frontend updates live
```

### Testing Phase 1

| Test | What to Verify |
|------|----------------|
| Create project via API | Project appears in database and frontend |
| Connect GitHub repo | Workflow files are discovered and parsed |
| Pipeline visual renders | Stages are displayed as connected nodes |
| Pipeline code matches YAML | Monaco shows the exact file content |
| Webhook triggers update | Pipeline status updates in real-time |
| Multiple projects | No data leakage between projects |

---

## 7. Phase 2 — Cloud & Monitoring

### Goal
Add AWS, Prometheus, and Grafana connectors to surface health metrics, architecture, and cost data.

### Build Tasks

#### Backend

| Task | Files | Details |
|------|-------|---------|
| **2.1. AWS connector** | `connectors/aws.py` | AWS SDK integration — discover resources, CloudWatch metrics, cost data |
| **2.2. Prometheus connector** | `connectors/prometheus.py` | Query Prometheus API for metrics |
| **2.3. Grafana connector** | `connectors/grafana.py` | Embed Grafana panels or pull data |
| **2.4. Health service** | `services/health_service.py` | Normalize metrics from different sources |
| **2.5. Cost service** | `services/cost_service.py` | Aggregate cost data, detect anomalies |
| **2.6. Celery tasks** | `tasks/connector_tasks.py` | Background sync for connectors |
| **2.7. Architecture mapping** | `services/discovery_service.py` | Map AWS resources into topology graph |

#### Frontend

| Task | Files | Details |
|------|-------|---------|
| **2.8. Health Dashboard** | `app/projects/[id]/health/page.tsx`, `components/health/` | Live metrics panels, uptime graphs, service status |
| **2.9. Architecture Explorer** | `app/projects/[id]/architecture/page.tsx` | Interactive topology graph with drill-down |
| **2.10. FinOps Dashboard** | `app/projects/[id]/finops/page.tsx` | Cost breakdown, trends, savings opportunities |
| **2.11. Connection manager UI** | `app/projects/[id]/settings/page.tsx` | Manage connections, test, configure |

### Connector Specification (AWS Example)

```python
class AWSConnector(BaseConnector):
    tool_type = "aws"

    async def authenticate(self, credentials: dict) -> bool:
        """Test AWS credentials by calling STS GetCallerIdentity"""
        session = boto3.Session(
            aws_access_key_id=credentials["access_key_id"],
            aws_secret_access_key=credentials["secret_access_key"],
            region_name=credentials.get("region", "us-east-1")
        )
        sts = session.client("sts")
        try:
            sts.get_caller_identity()
            return True
        except Exception:
            return False

    async def discover_resources(self, project_id: str) -> list[dict]:
        """Discover all AWS resources across regions"""
        resources = []
        session = self._get_session()
        regions = self._get_regions(session)

        for region in regions:
            ec2 = session.client("ec2", region_name=region)
            # VPCs
            vpcs = ec2.describe_vpcs()
            for vpc in vpcs["Vpcs"]:
                resources.append({
                    "type": "vpc",
                    "id": vpc["VpcId"],
                    "region": region,
                    "properties": vpc
                })
            # and so on for subnets, instances, RDS, ELB, etc.

        return resources

    async def fetch_health(self, project_id: str) -> list[HealthMetric]:
        """Pull CloudWatch metrics"""
        # CPU, memory, disk for EC2
        # Connections, latency for RDS
        # Request count, 5xx for ALB
        pass

    async def fetch_costs(self, project_id: str) -> list[CostData]:
        """Pull cost from Cost Explorer API"""
        pass
```

---

## 8. Phase 3 — AI Engine

### Goal
An AI-powered analysis engine that can explain pipeline failures, answer natural language questions, and suggest fixes.

### Build Tasks

#### Backend

| Task | Files | Details |
|------|-------|---------|
| **3.1. LLM provider interface** | `ai/base.py` | Abstract base class for LLM providers |
| **3.2. OpenAI provider** | `ai/openai_provider.py` | OpenAI API integration |
| **3.3. Anthropic provider** | `ai/anthropic_provider.py` | Anthropic Claude integration |
| **3.4. Ollama provider** | `ai/ollama_provider.py` | Local Ollama support |
| **3.5. Context builder** | `ai/context_builder.py` | Builds context from logs, metrics, state |
| **3.6. Prompt templates** | `ai/prompts.py` | Structured prompts per use case |
| **3.7. Pipeline analysis endpoint** | `api/ai.py` | Analyze pipeline failure endpoint |
| **3.8. Chat query endpoint** | `api/ai.py` | Natural language query with SSE streaming |
| **3.9. Celery AI tasks** | `tasks/ai_tasks.py` | Background AI analysis |

### Prompt Engineering

#### Pipeline Failure Analysis Prompt

```
You are a senior DevOps engineer analyzing a pipeline failure.

CONTEXT:
Project: {project_name}
Pipeline: {pipeline_name}
Branch: {branch}
Commit: {commit_sha}
Trigger: {trigger_type}

FAILED STAGE: {stage_name}
ERROR LOGS:
{logs}

RECENT CHANGES (files modified in this commit):
{changed_files}

CURRENT INFRASTRUCTURE STATE (relevant resources):
{infra_context}

ANALYZE THE FAILURE:
1. What went wrong? (explain in plain English)
2. Which specific line/step caused it?
3. What is the root cause?
4. How would you fix it? (with specific commands/code)
5. Is there anything unusual about this failure compared to past runs?

Be specific. Reference exact file names, line numbers, and error messages from the logs.
```

#### Natural Language Query Context Builder

```python
class ContextBuilder:
    """Builds context for AI queries by gathering data from multiple sources."""

    async def build_context(self, project_id: str, question: str) -> dict:
        """Analyze the question and gather relevant context."""
        context = {
            "project": await self._get_project_summary(project_id),
            "resources": [],
            "recent_events": [],
        }

        # Determine what context is needed based on the question
        if any(word in question.lower() for word in ["cost", "spend", "money", "bill"]):
            context["cost_data"] = await self._get_cost_data(project_id)

        if any(word in question.lower() for word in ["pipeline", "deploy", "build", "ci"]):
            context["recent_pipelines"] = await self._get_recent_pipelines(project_id)

        if any(word in question.lower() for word in ["security", "vulnerability", "cve"]):
            context["security_findings"] = await self._get_security_findings(project_id)

        if any(word in question.lower() for word in ["fail", "error", "down", "outage"]):
            context["recent_alerts"] = await self._get_recent_alerts(project_id)
            context["health_status"] = await self._get_health_status(project_id)

        return context
```

### Streaming Responses

AI chat responses should stream to the frontend using Server-Sent Events (SSE):

```
Event: token
Data: {"token": "The", "done": false}

Event: token
Data: {"token": " pipeline", "done": false}

Event: token
Data: {"token": " failed", "done": false}

Event: token
Data: {"token": " because", "done": false}

...

Event: done
Data: {"token": "", "done": true, "sources": ["pipeline_run_123", "commit_abc"]}
```

The frontend renders tokens as they arrive, creating a typing effect. The user sees the answer being built in real-time.

---

## 9. Phase 4 — Editor & Push

### Goal
Enable editing pipeline code, Terraform files, and Kubernetes manifests directly in RCC, with validation and one-click push.

### Build Tasks

#### Backend

| Task | Files | Details |
|------|-------|---------|
| **4.1. Editor service** | `services/editor_service.py` | File read/write, commit, push via Git |
| **4.2. File tree API** | `api/editor.py` | List repo files, read file, write file |
| **4.3. Diff/preview API** | `api/editor.py` | Generate diff, run Terraform plan |
| **4.4. Commit + push** | `services/editor_service.py` | Create commit, push to branch or create PR |
| **4.5. Validation service** | `services/editor_service.py` | Syntax check YAML, HCL, JSON before commit |
| **4.6. Version history** | `models/editor.py` | Track RCC-originated changes for rollback |

#### Frontend

| Task | Files | Details |
|------|-------|---------|
| **4.7. File browser** | `components/shared/FileTree.tsx` | Tree view of repo files |
| **4.8. Editor page** | `app/projects/[id]/editor/page.tsx` | Monaco editor with file tree sidebar |
| **4.9. Diff viewer** | `components/shared/DiffView.tsx` | Side-by-side diff of changes |
| **4.10. Push workflow** | `components/shared/PushDialog.tsx` | Commit message, branch, PR options |
| **4.11. Visual sync** | `components/pipeline/PipelineFlow.tsx` | Update visual when code changes (and vice versa) |

### Git Operations Flow

```
User edits file in Monaco
        │
        v
Frontend sends PUT /editor/file with new content
        │
        v
Backend validates (YAML syntax, HCL lint, etc.)
  ┌─────┴─────┐
  │ Valid      │ Invalid → Return errors to user
  │            │
  v            v
Generate diff ←────────────────┘
        │
        v
Return diff to frontend for preview
        │
        v
User confirms → sends POST with commit message
        │
        v
Backend creates git commit on branch
        │
        v
Option A: Push directly to branch
Option B: Create pull request
        │
        v
Return commit URL / PR URL
        │
        v
Pipeline auto-triggers (via webhook)
        │
        v
RCC shows pipeline running in real-time
```

---

## 10. Phase 5 — Advanced Features

### Goal
Enterprise-grade features: chaos engineering, mobile support, incident management, automated reporting, benchmarking.

### Chaos Engineering Interface

Integrate with Chaos Mesh or AWS Fault Injection Simulator. From the RCC dashboard, you can:
- Schedule chaos experiments (kill pods, inject latency, terminate instances)
- Define experiment templates (e.g., "kill 1 pod every 5 minutes for 1 hour")
- View experiment results and recovery metrics
- Get AI analysis: "The system recovered in 30 seconds. Consider reducing HPA scale-down cooldown to improve recovery time."

### Mobile / PWA

- Progressive Web App with offline capabilities
- Push notifications for P0/P1 alerts
- Quick actions: acknowledge alert, restart deployment, view pipeline status
- Native push via Firebase Cloud Messaging (FCM) or AWS SNS

### Incident Management

- Incident timeline: auto-correlate alerts, pipeline failures, and metric anomalies
- Status page generator (public page for client's end users)
- Post-mortem template with AI-generated timeline
- On-call scheduling integration (PagerDuty, Opsgenie)

### Automated Reporting

- Weekly executive summary per client:
  - Uptime this week vs. last week
  - Deployments: count, success rate
  - Security findings: new, resolved, open
  - Cost: spend, savings identified, anomalies
- Export as PDF (branded for your agency)
- Email delivery on schedule (Monday 9 AM)

### Cross-Project Benchmarking

- Compare Resilience Scores across clients
- Identify common patterns (e.g., "60% of clients have databases without Multi-AZ")
- Generate anonymous benchmarks: "Your Resilience Score of 72 is above the average of 65 for SaaS companies of your size"

---

## 11. Security Considerations

### Credential Storage

```python
# All connector credentials are encrypted at rest using AES-256-GCM
# The encryption key is stored in environment variables (not in the database)

from cryptography.fernet import Fernet
import json

class CredentialStore:
    def __init__(self, key: str):
        self.cipher = Fernet(key)

    def encrypt(self, credentials: dict) -> str:
        """Encrypt credentials for database storage"""
        data = json.dumps(credentials).encode()
        return self.cipher.encrypt(data).decode()

    def decrypt(self, encrypted: str) -> dict:
        """Decrypt credentials from database"""
        data = self.cipher.decrypt(encrypted.encode())
        return json.loads(data.decode())
```

### Authentication & Authorization

| Feature | Implementation |
|---------|---------------|
| **Auth** | JWT tokens with refresh rotation |
| **Password storage** | bcrypt with cost factor 12 |
| **API keys** | Generate scoped API keys for automation |
| **RBAC** | Roles: admin → owner → editor → viewer |
| **Project isolation** | All queries scoped by `project_id` |
| **Rate limiting** | 100 req/min per user, 1000 req/min per API key |

### Audit Logging

Every action that changes state is logged in the `audit_logs` table:
```json
{
  "action": "pipeline.analysis_requested",
  "user_id": "user_abc",
  "resource_type": "pipeline_run",
  "resource_id": "run_123",
  "details": {
    "pipeline_name": "deploy.yml",
    "run_id": "run_123",
    "analysis_type": "failure_analysis"
  },
  "ip_address": "203.0.113.42"
}
```

---

## 12. Deployment (RCC Itself)

### Local Development

```yaml
# docker-compose.yml (backend)
version: "3.9"
services:
  api:
    build: ./backend
    ports:
      - "8000:8000"
    environment:
      - DATABASE_URL=postgresql://rcc:rcc@db:5432/rcc
      - REDIS_URL=redis://redis:6379/0
      - ENCRYPTION_KEY=${ENCRYPTION_KEY}
    depends_on:
      - db
      - redis

  worker:
    build: ./backend
    command: celery -A app.tasks worker --loglevel=info
    environment:
      - DATABASE_URL=postgresql://rcc:rcc@db:5432/rcc
      - REDIS_URL=redis://redis:6379/0
    depends_on:
      - db
      - redis

  db:
    image: postgres:16
    environment:
      POSTGRES_DB: rcc
      POSTGRES_USER: rcc
      POSTGRES_PASSWORD: rcc
    volumes:
      - pgdata:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
```

### Production (Kubernetes)

RCC should be deployed on Kubernetes (eat your own dog food). Use the same Terraform + EKS + GitOps patterns from Project 2.

**Minimal production setup:**
- 2 API replicas (for redundancy)
- 2 Celery worker replicas
- Managed PostgreSQL (RDS)
- Managed Redis (ElastiCache)
- 1 Next.js build (served via CDN or container)

---

## 13. Testing Strategy

### Unit Tests
- Test every connector in isolation (mock external APIs)
- Test schemas and validation
- Test AI context builder with sample data

```python
# Example: Test GitHub connector
@pytest.mark.asyncio
async def test_github_connector_discovers_workflows():
    connector = GitHubConnector()
    # Mock PyGithub response
    with patch("github.Github") as mock_github:
        mock_repo = MagicMock()
        mock_repo.get_contents.return_value = [
            MagicMock(name="deploy.yml", path=".github/workflows/deploy.yml"),
            MagicMock(name="test.yml", path=".github/workflows/test.yml"),
        ]
        mock_github.return_value.get_repo.return_value = mock_repo

        workflows = await connector.discover_pipelines("test_project")

        assert len(workflows) == 2
        assert workflows[0]["filename"] == ".github/workflows/deploy.yml"
```

### Integration Tests
- Test connector with real (test) API endpoints
- Test webhook receiver by sending sample payloads
- Test database operations end-to-end

### End-to-End Tests
- Playwright or Cypress tests for main user flows:
  - Create project → connect repo → see pipelines
  - View pipeline → AI analysis returns
  - Edit file → commit → see update

### Load Tests
- 50 concurrent pipeline view requests
- 10 concurrent AI analysis requests
- WebSocket with 100 connected clients

---

## 14. Development Setup Guide

### Prerequisites

```
- Python 3.11+
- Node.js 18+
- Docker + Docker Compose
- Git
```

### Step 1: Clone and Setup

```bash
git clone <rcc-repo>
cd resilience-command-center

# Backend setup
cd backend
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env
# Edit .env with your settings

# Database setup
docker compose up -d db redis
alembic upgrade head

# Frontend setup
cd ../frontend
npm install
cp .env.local.example .env.local
# Edit .env.local with API URL
```

### Step 2: Run Development Servers

```bash
# Terminal 1: Backend
cd backend
uvicorn app.main:app --reload --port 8000

# Terminal 2: Celery worker
cd backend
celery -A app.tasks worker --loglevel=info

# Terminal 3: Frontend
cd frontend
npm run dev
```

### Step 3: Verify

```
Open http://localhost:3000 → Portfolio View
Open http://localhost:8000/docs → API documentation
```

---

## Appendix: Real-World Cost Example

### Building RCC: Development Effort Estimate

| Phase | Backend (days) | Frontend (days) | Total (days) |
|-------|---------------|-----------------|--------------|
| **Phase 1: Core & Pipelines** | 10 | 10 | 20 |
| **Phase 2: Cloud & Monitoring** | 15 | 10 | 25 |
| **Phase 3: AI Engine** | 10 | 5 | 15 |
| **Phase 4: Editor & Push** | 8 | 8 | 16 |
| **Phase 5: Advanced** | 10 | 10 | 20 |
| **Polishing + Testing** | 10 | 10 | 20 |
| **Total** | **63** | **53** | **~116 days (~6 months)** |

This is solo-dev timeline. With 2 engineers, it could be 3-4 months to a solid MVP.

### Revenue Impact

| Scenario | Monthly Revenue | Annual Revenue |
|----------|----------------|----------------|
| 3 clients at £5k/month retainer | £15,000 | £180,000 |
| 5 clients at £8k/month retainer | £40,000 | £480,000 |
| 10 clients at £5k/month retainer | £50,000 | £600,000 |

RCC development cost (6 months solo): ~£60k-80k (opportunity cost)
Break-even: 2-4 months after launch with 3-5 clients.

---

## Appendix: Glossary

| Term | Definition |
|------|------------|
| **Connector** | A plugin that integrates RCC with an external tool (GitHub, AWS, Prometheus, etc.) |
| **Project** | A client workspace with its own tools, settings, and team members |
| **Resilience Score** | A proprietary 0-100 score measuring overall infrastructure health, security, cost efficiency, and reliability |
| **Pipeline Run** | A single execution of a CI/CD pipeline |
| **Health Snapshot** | A point-in-time record of metrics (uptime, latency, error rate) |
| **Quality Gate** | A checkpoint that blocks pipeline progression if security or quality checks fail |
| **SSE (Server-Sent Events)** | A technology for streaming real-time data from server to client over HTTP |
| **WebSocket** | A full-duplex communication protocol for real-time updates |
| **Playbook** | A pre-defined automated remediation workflow |
| **Showback/Chargeback** | The practice of attributing cloud costs to specific teams or projects |
