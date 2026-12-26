# Week 5 Observability Runbook

## Overview
This runbook documents the response procedures for the custom Prometheus alerts configured in the Week 5 observability stack.

## Alert: TargetDown
- **Severity:** Critical
- **Meaning:** A monitored service (target) is completely unreachable. Prometheus cannot scrape metrics from it.
- **Response Steps:**
  1. Check the Prometheus UI "Targets" page to see which specific job is down.
  2. Check the Kubernetes pod status for that service using `kubectl get pods -n <namespace>`.
  3. If the pod is crashing, check its logs using `kubectl logs <pod-name>`.
  4. Restart the pod or roll back the last deployment if a bad update caused the crash.

## Alert: HighLatency
- **Severity:** Warning
- **Meaning:** The average response time of a monitored HTTP endpoint has exceeded the acceptable threshold.
- **Response Steps:**
  1. Check the Grafana dashboard to identify which specific endpoint is slow.
  2. Check the CPU and Memory usage of the affected pod. It may be resource-starved.
  3. Check for high error rates or database lock issues that might be slowing down the application.
  4. Scale up the deployment (add more replicas) if traffic volume is the cause.

## Alert: HighErrorRate
- **Severity:** Critical
- **Meaning:** The application is returning HTTP 5xx errors (Internal Server Error, Bad Gateway, etc.).
- **Response Steps:**
  1. Immediately check the application logs for stack traces or fatal errors.
  2. Verify that dependent services (databases, external APIs) are healthy.
  3. If a recent deployment caused the errors, roll back to the previous stable Git SHA using the ArgoCD UI or CLI.

## Honest Limitations (Local Kind Environment)
- **Webhook Delivery:** The Alertmanager notification channel is configured to send alerts to a public webhook (`httpbin.org`). In a local Kind cluster running on WSL2, outbound network requests to public URLs often fail silently or hang due to network isolation. 
- **Proof of Work:** While external delivery may fail, the Alertmanager UI successfully receives and groups the alerts from Prometheus, proving the internal alerting pipeline (Prometheus -> Alertmanager -> Routing) is fully functional.
