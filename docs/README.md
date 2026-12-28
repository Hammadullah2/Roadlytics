# Roadlytics documentation

Reference material for the Roadlytics platform. Start with the [project README](../README.md) for an overview and setup; dive in here for architecture, API and ML details.

## Architecture
| Document | What it covers |
|---|---|
| [system-overview.md](architecture/system-overview.md) | End-to-end system, layers and auth flow |
| [data-flow.md](architecture/data-flow.md) | How a GeoJSON upload moves through the system |
| [database-erd.md](architecture/database-erd.md) | Entity-relationship model |
| [geojson-contract.md](architecture/geojson-contract.md) | GeoJSON input/output contract |
| [goroutine-flow.md](architecture/goroutine-flow.md) | Backend orchestrator goroutines |
| [inference-integration.md](architecture/inference-integration.md) | How the backend talks to the inference server |

## API
| Document | What it covers |
|---|---|
| [endpoints.md](api/endpoints.md) | REST + WebSocket endpoint reference |

## ML pipeline
| Document | What it covers |
|---|---|
| [ML_PIPELINE_REFERENCE.md](ml-pipeline/ML_PIPELINE_REFERENCE.md) | Segmentation, classification and post-processing reference |
| [inference-server.md](inference-server.md) | Inference server package, stages (P1–P6) and outputs |

## Deployment
| Document | What it covers |
|---|---|
| [first-run.md](deployment/first-run.md) | First local Docker run |
| [docker-guide.md](deployment/docker-guide.md) | Docker Compose in depth |
| [production.md](deployment/production.md) | VPS / AWS EC2 deployment behind Nginx + HTTPS |

## Planning
| Document | What it covers |
|---|---|
| [implementation-plan.md](implementation-plan.md) | Original implementation plan and milestones |
