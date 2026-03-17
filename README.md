# Monitoring Assignment

## Overview
I implemented a monitoring stack using Prometheus, Grafana, and Node Exporter.

## Steps
- Created Docker Compose setup
- Configured Prometheus targets
- Connected Grafana to Prometheus
- Built dashboard for CPU, memory, and system load
- Configured CPU alert
- Tested alert using stress container

## Result
The system successfully monitored resource usage and triggered alerts when CPU usage exceeded the threshold.

![Dashboard](screenshots\dashboard_grafana.png)
![After_trigger](screenshots\after_trigger.png)