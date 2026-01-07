# Ping Service

[![Go Version](https://img.shields.io/badge/go-1.22.0-blue.svg)](https://golang.org/)
[![Docker Build](https://img.shields.io/badge/docker-build-blue.svg)](https://hub.docker.com/r/priyanshuai902/ping-service)
[![Kubernetes Deploy](https://img.shields.io/badge/kubernetes-deploy-blue.svg)](ping-service.yaml)

This is a simple Go application that continuously pings a list of URLs to check their availability. The application is designed to be run as a lightweight, containerized service.

## Features

- Continuously pings a configurable list of URLs.
- Logs the results of each ping attempt.
- Graceful shutdown on `SIGINT` or `SIGTERM` signals.
- Dockerized for easy deployment.
- Includes a Kubernetes Deployment manifest for cluster-based deployment.

## Getting Started

These instructions will get you a copy of the project up and running on your local machine for development and testing purposes.

### Prerequisites

- [Go](https://golang.org/doc/install) (version 1.22.0 or later)

### Running Locally

1. **Clone the repository:**

   ```bash
   git clone https://github.com/Priyanshu-ai902/ping-service.git
   cd ping-service
   ```

2. **Set the `PING_URLS` environment variable:**

   This variable should contain a comma-separated list of URLs to ping.

   ```bash
   export PING_URLS="https://google.com,https://github.com"
   ```

3. **Run the application:**

   ```bash
   go run main.go
   ```

## Docker

The project includes a `Dockerfile` for building a minimal Docker image.

### Building the Docker Image

```bash
docker build -t priyanshu-ai902/ping-service .
```

### Running the Docker Container

```bash
docker run -e PING_URLS="https://google.com,https://github.com" priyanshu-ai902/ping-service
```

## Kubernetes

The `ping-service.yaml` file contains a Kubernetes Deployment manifest for deploying the service to a cluster.

### Deployment

1. **Apply the manifest:**

   ```bash
   kubectl apply -f ping-service.yaml
   ```

   This will create a Deployment named `ping-service` with one replica. The `PING_URLS` environment variable is set to `"https://google.com"` by default. You can modify the `ping-service.yaml` file to change this value.

2. **Verify the deployment:**

   ```bash
   kubectl get deployments
   kubectl get pods
   ```

3. **View the logs:**

   ```bash
   kubectl logs -f <pod-name>
   ```

   Replace `<pod-name>` with the name of the pod created by the deployment.

## Configuration

The application is configured using the following environment variable:

- `PING_URLS`: A comma-separated list of URLs to ping.

   Example: `PING_URLS="https://google.com,https://github.com,https://example.com"`