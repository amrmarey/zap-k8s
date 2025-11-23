# OWASP ZAP Kubernetes Deployment

This project contains the Kubernetes configuration for deploying **OWASP ZAP (Zed Attack Proxy)** in API/Daemon mode.

## 📋 Project Overview

The goal is to provide a production-ready, best-practice deployment for OWASP ZAP on Kubernetes. This setup allows ZAP to run as a long-lived service, accessible via its API for automated security testing.

## 🚀 Getting Started

### Prerequisites
*   A running Kubernetes cluster.
*   `kubectl` command-line tool configured.

### Installation

1.  **Deploy to Kubernetes**:
    ```bash
    kubectl apply -f deploy.yaml
    ```

2.  **Verify Deployment**:
    ```bash
    kubectl get pods -l app=owasp-zap
    ```

3.  **Access the API**:
    Forward the port to access the API locally:
    ```bash
    kubectl port-forward svc/owasp-zap 8080:80
    ```
    Open your browser to `http://localhost:8080`.

## 🛠 Configuration Details

The deployment (`deploy.yaml`) includes:

*   **Image**: `zaproxy/zap-stable:latest`
*   **Mode**: Daemon (`-daemon`), listening on all interfaces (`-host 0.0.0.0`).
*   **API Security**: API key is currently **disabled** (`api.disablekey=true`) for internal ease of use.
    > ⚠️ **Warning**: If exposing this service publicly, enable the API key or configure an Ingress with authentication.
*   **Resources**:
    *   Requests: 1Gi RAM, 0.5 CPU
    *   Limits: 2Gi RAM, 1 CPU
*   **Storage**: Ephemeral `emptyDir` volume for ZAP home directory.

## 📝 Task & Implementation Plan

### Completed Tasks
- [x] **Analyze Requirements**: Identified need for OWASP ZAP in API mode.
- [x] **Generate Configuration**: Created `deploy.yaml` with Deployment and Service resources.
- [x] **Best Practices**:
    - [x] Defined Resource Requests and Limits.
    - [x] Configured Liveness and Readiness Probes.
    - [x] Set non-root Security Context (User 1000).

### Future / To-Do
- [ ] **Ingress Configuration**: Add Ingress resource for external access (SSL/TLS).
- [ ] **Persistent Storage**: Add PVC if session persistence is required across restarts.
- [ ] **Network Policies**: Restrict access to the ZAP API to specific namespaces or pods.
- [ ] **Authentication**: Re-enable API key or integrate with an auth proxy for secure access.
