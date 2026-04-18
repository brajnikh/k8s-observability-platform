# Kubernetes Observability with Helm

This project provides a Helm-based observability stack for Kubernetes clusters, including monitoring, logging, visualization, and alerting.

## Table of Contents
- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Components](#components)
- [Dashboards](#dashboards)
- [Alerts](#alerts)
- [Configuration](#configuration)
- [Contributing](#contributing)
- [License](#license)

## Overview
This Helm chart deploys a full observability stack for Kubernetes, including:

- **Prometheus**: Metrics collection
- **Grafana**: Dashboard visualization
- **Alertmanager**: Alert management
- **Custom dashboards**: Cluster and pod-level metrics
- **ConfigMaps and Services**: Preconfigured resources for observability

The setup leverages Helm templates for flexible and repeatable deployments.

## Prerequisites
- Kubernetes cluster (v1.24+ recommended)
- Helm 3.x
- kubectl configured for your cluster
- Sufficient resources for monitoring components

## Installation

1. Clone this repository:

```bash
git clone <repository-url>
cd k8s-observability-helm

2.Install the Helm chart:
helm install observability ./charts/observability

3.Verify the deployment:
kubectl get pods -n default

Components
Component	Description	Notes
Prometheus	Metrics collection	Deployment via Helm
Grafana	Visualization dashboards	Admin credentials via values.yaml
Alertmanager	Alerts handling	Uses alert rules from alerts/
ConfigMaps	Configurations for dashboards & alerts	Located in templates/configmaps.yaml
Services	Expose components	Defined in templates/services.

Dashboards:

Two preconfigured dashboards are included:
cluster-dashboard.json: Cluster-level metrics
pod-metrics-dashboard.json: Per-pod resource metrics
To load dashboards in Grafana, mount them or import via Grafana UI.

Alerts:

Alert rules are defined in alerts/node-alerts.yaml. These can be customized for CPU, memory, and node health monitoring.

Configuration
The values.yaml file allows you to customize:
grafana:
  adminUser: admin
  adminPassword: password

prometheus:
  scrapeInterval: 15s

Upgrade or apply changes:
helm upgrade --install observability ./charts/observability -f charts/observability/values.yaml

Contributing
1.Fork the repository
2.Create a new branch (git checkout -b feature/your-feature)
3.Commit your changes (git commit -m 'Add new feature')
4.Push to the branch (git push origin feature/your-feature)
5.Open a pull request

License:
This project is licensed under the MIT License.
