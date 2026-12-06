# Observability

Shared local observability infrastructure for agentic projects using OpenTelemetry.
See the [observability-hooks repo](https://github.com/bbenedict/observability-hooks) for how to integrate this infrastructure into your Claude Code projects.

The project runs entirely in Docker and provides:

- **OpenTelemetry Collector** — receives agentic telemetry from projects
- **Prometheus** — stores and queries metrics
- **Tempo** — stores and queries traces
- **Grafana** — visualizes metrics and traces

This project is licensed under the MIT License with the Commons Clause v1.0. You are free to use, modify, and share this software, subject to restrictions on commercial resale and monetization as defined in the LICENSE file.

## Prerequisite

The only prerequisite is **Docker** with Docker Compose support.

### Docker for macOS

1. Download [Docker Desktop for Mac](https://docs.docker.com/desktop/setup/install/mac-install/).
2. Choose the correct version for **Apple silicon** or **Intel**.
3. Open the downloaded `.dmg` and drag Docker into **Applications**.
4. Launch **Docker Desktop** and complete the setup.
5. Verify:

    ```bash
    docker --version
    docker compose version
    ```

### Docker Windows

1. Download [Docker Desktop for Windows](https://docs.docker.com/desktop/setup/install/windows-install/).
2. Run the installer.
3. Use the **WSL 2** backend when prompted.
4. Restart Windows if requested, then launch **Docker Desktop**.
5. Verify in PowerShell:

    ```powershell
    docker --version
    docker compose version
    ```

## First-Time Setup

From the project directory, create and start all containers:

```bash
docker compose up -d
```

Check that the services are running:

```bash
docker compose ps
```

Once started, the following services are available locally:

| Service | Address |
| --- | --- |
| Grafana | http://localhost:3000 |
| Prometheus | http://localhost:9090 |
| Tempo | http://localhost:3200 |
| OTLP/gRPC | localhost:4317 |
| OTLP/HTTP | localhost:4318 |

Grafana is automatically configured with Prometheus and Tempo as data sources.

Login to Grafana with the default username and password. You'll be asked to change on first login:

```
username: admin
password: admin
```

### Collector Metrics Settings

The collector config (`otel-collector/config.yaml`) has two settings the [observability-hooks](https://github.com/bbenedict/observability-hooks) scripts depend on:

- **`deltatocumulative` processor:** each hook runs as a short-lived process and sends its metrics as deltas. This processor keeps the running total for each series, so Prometheus sees a counter that adds up instead of one that resets on every run.
- **90-day staleness (`max_stale` and `metric_expiration`, both `2160h`):** some series update rarely (a manual rating, a governance finding in one area). The defaults drop a series after 5 minutes without updates, which would lose its running total.

The running totals live in the collector's memory, so restarting the collector starts each series over. Prometheus treats that as a counter reset, which `increase()` and `rate()` handle.

### Persistent Data

Prometheus, Tempo, and Grafana store their data in Docker named volumes:

- `prometheus-data`
- `tempo-data`
- `grafana-data`

These volumes are created automatically during setup. They preserve metrics, traces, Grafana dashboards, and other Grafana data when the containers are stopped or recreated.

## Normal Usage

After the initial setup, use `start` and `stop` for normal operation.

### Start

```bash
docker compose start
```

### Stop

```bash
docker compose stop
```

Stopping the services this way preserves the containers and all persistent data.


## Rebuilding the Containers

If `docker-compose.yml` changes or you need to recreate the containers:

```bash
docker compose down
docker compose up -d
```

`docker compose down` removes the containers and Docker network, but **does not remove the persistent data volumes**. Your Prometheus, Tempo, and Grafana data will remain intact.
