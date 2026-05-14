# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Custom Docker image based on `nousresearch/hermes-agent:latest`, adding `aiohttp` and `httpx` Python packages and SSH access. Used to run the Hermes agent as a QQ bot gateway.

## Commands

```bash
# Pull latest base image and rebuild
docker pull nousresearch/hermes-agent:latest && docker compose up -d --build

# Build and start the container
docker compose up -d

# Rebuild image (after Dockerfile changes) and restart
docker compose up -d --build

# View logs
docker compose logs -f

# Stop the container
docker compose down

# Enter the running container
docker exec -it hermes bash
```

## Ports

| Port | Purpose |
|------|---------|
| 8642 | Gateway API |
| 9119 | Dashboard (only when `HERMES_DASHBOARD=1`) |

## Volumes & Data

- `~/.hermes` is mounted to `/opt/data` inside the container for persistent data.
