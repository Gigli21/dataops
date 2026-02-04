# DataOps Local Development Environment

Local development stack for data pipeline development. Runs entirely on your laptop using Docker.


## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    Your Laptop (Docker)                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   ┌─────────────┐      ┌─────────────┐      ┌─────────────┐    │
│   │   Airflow   │      │   MLflow    │      │   Jupyter   │    │
│   │   :8080     │─────▶│   :5001     │      │   :8888     │    │
│   │ Orchestrate │      │   Track     │      │  Prototype  │    │
│   └──────┬──────┘      └──────┬──────┘      └─────────────┘    │
│          │                    │                                 │
│          ▼                    ▼                                 │
│   ┌─────────────────────────────────────────────────────┐      │
│   │              PostgreSQL :5432                        │      │
│   │         (Airflow metadata + MLflow backend)          │      │
│   └─────────────────────────────────────────────────────┘      │
│                              │                                  │
│                              ▼                                  │
│   ┌─────────────────────────────────────────────────────┐      │
│   │                MinIO :9000/:9001                     │      │
│   │    (S3-compatible: artifacts, logs, data buckets)    │      │
│   └─────────────────────────────────────────────────────┘      │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## Stack

| Service | Port | Purpose |
|---------|------|---------|
| Airflow 2.9 | [localhost:8080](http://localhost:8080) | Pipeline orchestration |
| MLflow 1.27 | [localhost:5001](http://localhost:5001) | Experiment tracking |
| MinIO | [localhost:9001](http://localhost:9001) | S3-compatible storage |
| Jupyter | [localhost:8888](http://localhost:8888) | Interactive development |
| PostgreSQL | localhost:5432 | Metadata database |

## Prerequisites

- Docker Desktop installed and running
- Minimum 8GB RAM allocated to Docker (16GB recommended)

## Quick Start

```bash
# First time setup
./setup-local-dataops.sh

# Daily usage
./commands.sh start    # Start services
./commands.sh stop     # Stop services
./commands.sh status   # Check health
./commands.sh logs     # View logs
```

## Credentials

| Service | Username | Password |
|---------|----------|----------|
| Airflow | admin | admin |
| MinIO | minioadmin | minioadmin |
| Jupyter | (none) | (none) |

## Project Structure

```
.
├── dags/           # Airflow DAGs (pipelines go here)
├── notebooks/      # Jupyter notebooks
├── data/           # Local data files
│   ├── raw/
│   ├── curated/
│   ├── processed/
│   └── models/
├── logs/           # Airflow logs
├── plugins/        # Airflow plugins
└── config/         # Configuration files
```

## Workflow

1. **Write DAGs** in `./dags/` - Airflow auto-detects new files
2. **Trigger pipelines** via Airflow UI (localhost:8080)
3. **Track experiments** - metrics logged to MLflow automatically
4. **View results** in MLflow UI (localhost:5001)
5. **Prototype** in Jupyter (localhost:8888) before writing DAGs

## Commands Reference

```bash
./commands.sh start              # Start all services
./commands.sh stop               # Stop all services (data preserved)
./commands.sh restart            # Restart all services
./commands.sh status             # Show service health
./commands.sh logs               # View all logs
./commands.sh logs airflow-webserver  # View specific service logs
./commands.sh clean              # Remove all data (destructive - requires confirmation)
./commands.sh shell              # Open shell in Airflow container
./commands.sh airflow dags list  # Run Airflow CLI commands
```

## Data Persistence

Your data is **preserved** when stopping and starting the stack.

| Location | Persisted? | Contents |
|----------|------------|----------|
| `./dags/` | Always | Your pipeline code |
| `./notebooks/` | Always | Jupyter notebooks |
| `./data/` | Always | Local data files |
| Docker volumes | Until `clean` | PostgreSQL data, MinIO buckets |

**Safe operations:**
- `./commands.sh stop` - Data preserved
- `./commands.sh start` - Resumes with all previous data
- Restarting Docker Desktop - Data preserved

**Destructive operation:**
- `./commands.sh clean` - Deletes Docker volumes (requires typing "yes")

## MinIO Buckets

| Bucket | Purpose |
|--------|---------|
| raw-data | Incoming data |
| curated-data | Processed/validated data |
| mlflow | MLflow artifacts |
| airflow-logs | Airflow remote logs |
| dvc | DVC data versioning |

## Troubleshooting

**Services not starting:**
```bash
./commands.sh status   # Check what's running
./commands.sh logs     # Check for errors
```

**Database issues:**
```bash
docker compose down -v      # Remove volumes (deletes all data)
./setup-local-dataops.sh    # Reinitialize
```

**Port conflicts:**
Check if ports 8080, 5001, 9000, 9001, 8888, 5432 are free.

**MLflow not connecting:**
Ensure PostgreSQL is healthy before MLflow starts:
```bash
./commands.sh status
```

## Sample DAG

A sample pipeline is included at `dags/sample_acoustic_pipeline.py`. It demonstrates:
- 7-stage processing pipeline
- MLflow experiment tracking
- Task dependencies

Trigger it from Airflow UI to see metrics appear in MLflow.
