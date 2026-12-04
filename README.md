# DevOps + Docker: Flask API with a full CI/CD pipeline

A small Flask API used to practice a complete DevOps workflow: containerization, automated tests,
image security scanning and continuous deployment.

## Endpoints

| Method | Path      | Response                                   |
|--------|-----------|--------------------------------------------|
| GET    | `/`       | greeting message                           |
| GET    | `/health` | `{"status": "ok"}`, used by the health check |

## Stack

Python 3.12 · Flask · Gunicorn · Docker (multi-stage, Alpine) · Docker Compose · GitHub Actions ·
pytest · hadolint · Trivy · Docker Hub

## Docker image

- **Multi-stage build:** dependencies are installed in a builder stage and only the result is
  copied into the final image, which keeps it small.
- **Non-root user** at runtime.
- Served by **Gunicorn** (2 workers, 4 threads) on port 8080.

## CI/CD pipeline

`.github/workflows/ci-cd.yml` runs on every push to `main`:

1. **CI:** installs dependencies, runs the unit tests with pytest and lints the Dockerfile with
   hadolint.
2. **Build and push:** builds the image with Docker Buildx (with registry cache), tags it with the
   version and `latest`, pushes it to Docker Hub and scans it for vulnerabilities with Trivy.
3. **Deploy:** connects to the server over SSH and starts the new version with Docker Compose,
   including a container health check.

The pipeline reads its credentials from repository secrets (`DOCKERHUB_USERNAME`,
`DOCKERHUB_TOKEN`, `SSH_KEY`, `SSH_USER`, `SSH_HOST`, `APP_PORT`); none are stored in the code.

## Tests

```bash
pip install -r app/requirements.txt pytest
pytest -q tests/
```
