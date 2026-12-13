# Complete Prometheus and Grafana Practical Training

**Level:** Beginner to Advanced  
**Focus:** SRE / DevOps / Production Monitoring  
**Environment:** macOS + Docker Desktop + Ubuntu Multipass + Kind Kubernetes  
**Approach:** 100% Practical Hands-on

---

# 1. Project Overview

This project provides complete hands-on training on Prometheus and Grafana, from installation to advanced production monitoring.

## Learning Objectives

- Understand Prometheus architecture.
- Install and configure Prometheus.
- Monitor Linux servers using Node Exporter.
- Monitor Docker containers using cAdvisor.
- Learn PromQL.
- Build Grafana dashboards.
- Configure Alertmanager.
- Monitor application health and APIs.
- Monitor Kubernetes clusters.
- Implement SRE monitoring practices.
- Troubleshoot production monitoring issues.

# 2. Monitoring Architecture

```text
                   Linux Server
                       |
                  Node Exporter
                       |
                       |
Docker Containers -- cAdvisor
                       |
                       |
                 Application
                  Metrics
                       |
                       v
                +-------------+
                | Prometheus  |
                |             |
                | Time Series |
                | Database    |
                +-------------+
                       |
              PromQL Queries
                       |
                       v
                +-------------+
                |   Grafana   |
                |             |
                | Dashboards  |
                +-------------+
                       |
                       v
                SRE Engineer

                Alert Rules
                     |
                     v
                Alertmanager
                     |
              Email Notifications
```

## Components

| Component | Purpose |
|---|---|
| Prometheus | Metrics collection and storage |
| Grafana | Monitoring dashboards and visualization |
| Node Exporter | Linux server metrics |
| cAdvisor | Docker container metrics |
| Alertmanager | Alert management and notifications |
| PromQL | Prometheus query language |

# 3. Prerequisites

Verify the following tools on your MacBook.

```bash
docker --version
docker compose version
kubectl version --client
multipass version
git --version
```

Check Docker:

```bash
docker ps
```

Check available resources:

```bash
docker system df
```

# 4. Create Project Structure

Navigate to your Main-Project directory.

```bash
cd ~/Documents/Main-Project
```

Create the project:

```bash
mkdir -p Prometheus-Grafana
cd Prometheus-Grafana
```

Create directories:

```bash
mkdir -p prometheus
mkdir -p grafana
mkdir -p alertmanager
mkdir -p prometheus/rules
mkdir -p dashboards
mkdir -p node-exporter
```

Expected structure:

```text
Prometheus-Grafana/
│
├── docker-compose.yml
│
├── prometheus/
│   ├── prometheus.yml
│   └── rules/
│
├── grafana/
│
├── alertmanager/
│
├── dashboards/
│
├── node-exporter/
│
└── README.md
```

# 5. Day 1 – Prometheus Installation

## Step 1: Create Prometheus configuration

```bash
nano prometheus/prometheus.yml
```

Add:

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['prometheus:9090']

  - job_name: 'node-exporter'
    static_configs:
      - targets: ['node-exporter:9100']

  - job_name: 'cadvisor'
    static_configs:
      - targets: ['cadvisor:8080']

```

Save the file.

### Configuration Explanation

| Parameter | Description |
|---|---|
| scrape_interval | Frequency of metrics collection |
| evaluation_interval | Frequency of rule evaluation |
| job_name | Monitoring job name |
| targets | Endpoints to scrape |

## Step 2: Create Docker Compose

```bash
nano docker-compose.yml
```

Add:

```yaml
services:

  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus/prometheus.yml:/etc/prometheus/prometheus.yml:ro
    command:
      - "--config.file=/etc/prometheus/prometheus.yml"
    restart: unless-stopped

  grafana:
    image: grafana/grafana:latest
    container_name: grafana
    ports:
      - "3000:3000"
    environment:
      - GF_SECURITY_ADMIN_USER=admin
      - GF_SECURITY_ADMIN_PASSWORD=admin123
    volumes:
      - grafana-data:/var/lib/grafana
    restart: unless-stopped

  cadvisor:
    image: gcr.io/cadvisor/cadvisor:latest
    container_name: cadvisor
    ports:
      - "8083:8083"
    volumes:
      - /:/rootfs:ro
      - /var/run:/var/run:ro
      - /sys:/sys:ro
      - /var/lib/docker/:/var/lib/docker:ro
      - /dev/disk/:/dev/disk:ro
    privileged: true
    devices:
      - /dev/kmsg
    restart: unless-stopped

  node-exporter:
    image: prom/node-exporter:latest
    container_name: node-exporter
    ports:
      - "9100:9100"
    volumes:
      - /proc:/host/proc:ro
      - /sys:/host/sys:ro
      - /:/rootfs:ro
    command:
      - "--path.procfs=/host/proc"
      - "--path.sysfs=/host/sys"
      - "--path.rootfs=/rootfs"
    restart: unless-stopped

volumes:
  grafana-data:
```

Note: cAdvisor provides container metrics through Docker Desktop's Linux VM. Some host metrics may not represent macOS directly.

## Step 3: Start services

```bash
docker compose up -d
```

Check containers:

```bash
docker ps
```

Expected services:

| Service | Port |
|---|---|
| Prometheus | 9090 |
| Grafana | 3000 |
| cAdvisor | 8080 |

## Step 4: Check logs

```bash
docker compose logs -f prometheus
```

```bash
docker compose logs -f grafana
```

```bash
docker compose logs -f cadvisor
```

Stop log viewing using:

```text
CTRL + C
```

This does not stop the containers.

# 6. Access Monitoring Services

## Prometheus

URL:

```text
http://localhost:9090
```

## Grafana

URL:

```text
http://localhost:3000
```

Credentials:

```text
Username: admin
Password: admin123
```

## cAdvisor

URL:

```text
http://localhost:8080
```

These are lab credentials only. Change the password before exposing Grafana beyond your local machine.

# 7. Verify Prometheus Targets

Open:

```text
http://localhost:9090/targets
```

Expected targets:

```text
prometheus:9090
cadvisor:8080
```

Both should show:

```text
UP
```

If a target shows DOWN, check:

```bash
docker ps
docker compose logs prometheus
docker compose logs cadvisor
```

# 8. Day 2 – Prometheus Fundamentals

Understand the following concepts.

## Prometheus Architecture

Study:

- Prometheus Server
- Retrieval
- Time Series Database (TSDB)
- HTTP Server
- Service Discovery
- Exporters
- Alertmanager
- Pushgateway

## Monitoring Concepts

Understand:

- Pull-based monitoring
- Push-based monitoring
- Metrics
- Labels
- Targets
- Scrape intervals
- Time-series data
- Metric cardinality

## Four Metric Types

| Metric | Purpose | Example |
|---|---|---|
| Counter | Continuously increasing value | HTTP requests |
| Gauge | Value that increases or decreases | Memory usage |
| Histogram | Distribution of observations | API latency |
| Summary | Quantiles of observations | Request duration |

# 9. Day 3 – Node Exporter Installation

Objective: Monitor a real Linux server.

We will use an Ubuntu Multipass VM.

## Step 1: Check Multipass instances

```bash
multipass list
```

If you don't have an Ubuntu VM:

```bash
multipass launch 24.04 \
  --name monitoring-server \
  --cpus 2 \
  --memory 2G \
  --disk 10G
```

## Step 2: Get the VM IP

```bash
multipass info monitoring-server
```

## Step 3: Access Ubuntu

```bash
multipass shell monitoring-server
```

## Step 4: Install Node Exporter

```bash
sudo apt update

sudo apt install -y prometheus-node-exporter
```

Check service:

```bash
sudo systemctl status prometheus-node-exporter
```

Enable service:

```bash
sudo systemctl
