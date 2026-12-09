# AI Deployment Engineering Labs

[![Labs](https://github.com/Usamaniaz219/ai_deployment_engineering/actions/workflows/labs.yml/badge.svg)](https://github.com/Usamaniaz219/ai_deployment_engineering/actions/workflows/labs.yml)
![Python](https://img.shields.io/badge/python-3.11%20%7C%203.12-blue)
![Docker](https://img.shields.io/badge/docker-ready-2496ED)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

Hands-on labs on the problems that show up when an AI app moves from a laptop into a container: missing system libraries, secrets that don't arrive, model files left out of the image, network binding, containers that exit on start, and picking the right concurrency model for a model server.

| Lab | What it practices | Verified in CI |
|---|---|---|
| [01 · Works locally, breaks in Docker](01-works-locally-breaks-in-docker) | A FastAPI + OpenCV + scikit-learn image classifier with four stacked Docker-only bugs, each diagnosed and fixed | Fixed image builds, runs, and answers `/health` and `/predict`; the original version is rebuilt and still crashes with the `libGL` error |
| [02 · Container startup failure](02-container-startup-failure) | Debugging a container that starts and immediately exits: `docker ps -a`, logs, exit codes, `docker inspect`, PID 1 | Resolved image builds and serves `/` |
| [03 · Waiting vs. computing](03-waiting-vs-computing) | Benchmarks of threads, asyncio and process pools on I/O-bound vs CPU-bound work | Notebook committed with outputs |

## Lab 01 at a glance

| Symptom in Docker | Root cause | Fix |
|---|---|---|
| `ImportError: libGL.so.1` | GUI system libraries missing from the slim image | `opencv-python-headless` |
| `KeyError: 'APP_SECRET_KEY'` | `.env` excluded from the image | `--env-file` at run time |
| `FileNotFoundError` for the model | `*.pkl` excluded by `.dockerignore` | Train the model during the build |
| Unreachable from the host | Bound to `127.0.0.1` | Bind to `0.0.0.0` |

## Requirements

Docker, and Python 3.11+ to run anything outside a container. Each lab's README has its own commands.

## License

[MIT](LICENSE)
