📊 Kubernetes Observability Stack (Prometheus + Grafana)

A production-style Kubernetes monitoring system built using the Prometheus Operator.
This project provides end-to-end observability for Kubernetes clusters including metrics collection, alerting, and visualization.

🚀 Overview

This project sets up a complete observability stack on Kubernetes to monitor cluster health, detect anomalies, and visualize system performance in real time.

It is based on the kube-prometheus ecosystem and follows cloud-native best practices.

🧠 Key Components
Prometheus Operator – Manages Prometheus and Alertmanager lifecycle in Kubernetes
Prometheus – Collects and stores time-series metrics
Alertmanager – Handles alert routing and notifications
Node Exporter – Collects system-level metrics from nodes
kube-state-metrics – Exposes Kubernetes object metrics (pods, deployments, etc.)
Blackbox Exporter – Probes endpoints for availability monitoring
Prometheus Adapter – Enables custom metrics for Kubernetes autoscaling
Grafana – Visualizes metrics through dashboards
⚙️ Features
Real-time Kubernetes cluster monitoring
Alerting for CPU, memory, pod failures, and node health
Prebuilt Grafana dashboards for visualization
Support for Horizontal Pod Autoscaling (HPA) via custom metrics
High availability monitoring setup
Production-grade observability architecture
🏗️ Architecture
Kubernetes cluster runs all monitoring components as pods
Prometheus scrapes metrics from nodes and services
Alertmanager processes alert rules and triggers notifications
Grafana fetches data from Prometheus for visualization
Exporters expose system and application-level metrics
