# 🚀 InfraPilot

> A modern DevOps automation CLI written in Go.

![Go](https://img.shields.io/badge/Go-1.24+-00ADD8?logo=go)
![License](https://img.shields.io/badge/License-MIT-green)
![Status](https://img.shields.io/badge/Status-In%20Development-orange)

InfraPilot is a command-line utility designed to simplify common DevOps and infrastructure management tasks.

The project is built as a learning journey into Go programming while producing a production-quality tool that demonstrates modern Go development practices.

Rather than building small tutorial applications, InfraPilot evolves into a practical DevOps toolkit capable of managing infrastructure, interacting with Kubernetes, automating cloud tasks, exposing Prometheus metrics, and much more.

---

## 🎯 Project Goals

- Learn Go through real-world DevOps projects
- Write clean, idiomatic Go code
- Build production-ready CLI applications
- Learn concurrent programming with Goroutines
- Work with Kubernetes using client-go
- Interact with cloud providers using Go SDKs
- Build and release software using GitHub Actions
- Produce a portfolio-quality project

---

# Planned Features

## Core CLI

- [ ] Version command
- [ ] Help command
- [ ] Configuration management
- [ ] Logging
- [ ] YAML configuration support

---

## Server Management

- [ ] List configured servers
- [ ] Ping servers
- [ ] HTTP health checks
- [ ] TCP port checks
- [ ] SSH command execution

---

## Kubernetes

- [ ] List Nodes
- [ ] List Pods
- [ ] List Namespaces
- [ ] List Deployments
- [ ] Watch Events
- [ ] Pod Logs

---

## Docker

- [ ] List Containers
- [ ] List Images
- [ ] Container Logs
- [ ] Container Stats

---

## AWS

- [ ] EC2 Inventory
- [ ] S3 Inventory
- [ ] EBS Information
- [ ] IAM Information

---

## Monitoring

- [ ] Prometheus Metrics
- [ ] Health Dashboard
- [ ] Metrics Exporter

---

## REST API

- [ ] Health Endpoint
- [ ] Server Endpoint
- [ ] Metrics Endpoint

---

## CI/CD

- [ ] GitHub Actions
- [ ] Automated Tests
- [ ] Cross-platform Builds
- [ ] Docker Image Publishing
- [ ] Release Automation

---

# Project Structure

```
infrapilot/
│
├── cmd/
├── internal/
├── pkg/
├── configs/
├── docs/
├── examples/
├── scripts/
├── test/
├── .github/
├── Makefile
├── Dockerfile
├── go.mod
└── README.md
```

---

# Learning Roadmap

| Level | Topic | Status |
|--------|-------|--------|
| 1 | CLI Fundamentals | ⏳ |
| 2 | Configuration Files | ⏳ |
| 3 | Server Health Checks | ⏳ |
| 4 | SSH Automation | ⏳ |
| 5 | Concurrency | ⏳ |
| 6 | Kubernetes Client | ⏳ |
| 7 | Docker SDK | ⏳ |
| 8 | AWS SDK | ⏳ |
| 9 | Prometheus | ⏳ |
| 10 | REST API | ⏳ |
| 11 | GitHub Actions | ⏳ |
| 12 | Docker Packaging | ⏳ |
| 13 | Production Improvements | ⏳ |

---

# Getting Started

## Clone the repository

```bash
git clone https://github.com/<your-username>/infrapilot.git

cd infrapilot
```

## Install dependencies

```bash
go mod tidy
```

## Build

```bash
go build -o infrapilot ./cmd/infrapilot
```

## Run

```bash
./infrapilot
```

---

# Development Principles

This project follows standard Go project conventions.

- Keep packages small and focused.
- Prefer composition over inheritance.
- Handle errors explicitly.
- Write tests for new functionality.
- Keep functions short and readable.
- Document exported types and functions.
- Use meaningful commit messages.

---

# Technology Stack

- Go
- Cobra CLI
- client-go
- AWS SDK for Go v2
- Docker SDK
- Prometheus Client
- GitHub Actions
- Docker
- YAML
- REST APIs

---

# Road to v1.0

- [ ] Stable CLI
- [ ] Configuration loader
- [ ] Kubernetes integration
- [ ] Docker integration
- [ ] AWS integration
- [ ] Prometheus exporter
- [ ] REST API
- [ ] Unit tests
- [ ] GitHub Actions
- [ ] Documentation
- [ ] Docker image
- [ ] v1.0 Release

---

# Contributing

Contributions, suggestions, and issue reports are welcome.

If you would like to contribute:

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Open a Pull Request

---

# License

This project is licensed under the MIT License.

---

# Author

**Gedion Kiprotich**

Junior DevOps Engineer | Linux Enthusiast | Cloud & Kubernetes Learner

---

## ⭐ Follow the Journey

InfraPilot is being built incrementally as a practical journey into Go programming for DevOps engineers. Every completed level introduces new language concepts while adding real functionality to the project.

If you find the project useful, consider giving it a ⭐ to follow its progress.