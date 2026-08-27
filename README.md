# MSP_LATAM

Production-ready skeleton for POL_LATAM platform.

This repository contains a Go + gRPC microservices skeleton implementing core components described in the architecture specification:

- api-gateway (HTTP/gRPC gateway, HMAC auth middleware)
- cashier-service (dynamic cashier builder)
- risk-service (prescoring / scoring)
- routing-service (smart routing & cascading)
- provider-mock (simulated payment provider)
- ledger-service (append-only event API + Postgres schema)

What's included:
- proto/pol.proto — service definitions for gRPC
- services/* — skeleton services with Dockerfiles
- k8s/* — example Kubernetes manifests (templates)
- .github/workflows/ci.yml — CI build/test pipeline (example)

How to use (local development):
1. Generate protobuf code: `protoc --go_out=. --go-grpc_out=. proto/pol.proto` (requires protoc + go plugins)
2. Build services: `make build` or build with Dockerfiles provided
3. Deploy to Kubernetes using manifests in k8s/ or run services locally

Notes:
- This is a scaffold to bootstrap development. Each service contains TODOs and configuration placeholders for secrets, metrics, and tracing.
- See the architecture document `Техническая_спецификация_архитектуры_POL_LATAM.md` for full design.
