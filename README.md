# Cloud-Native Retail Platform

A containerized, microservices-based retail application that I use to explore cloud-native application development, service communication, infrastructure automation, and distributed-system observability on AWS.

The project brings together independently deployable services for the retail workflow and provides local orchestration as well as Terraform-based deployment paths for AWS infrastructure. I have also extended the development setup with an OpenTelemetry tracing pipeline so that service-to-service requests can be inspected across the application.

> **Project status:** Personal cloud engineering project in progress.

---

## Overview

A retail application is a useful way to understand how a distributed backend behaves in practice. Instead of implementing the entire application as one process, this project separates key responsibilities into services that communicate over HTTP and can be packaged and operated independently.

The current repository includes:

- A store UI that communicates with backend services.
- Separate catalog, cart, checkout, and orders services.
- Docker Compose configuration for running the services together locally.
- Terraform configurations for deploying to Amazon EKS, Amazon ECS, and AWS App Runner.
- Helm-based Kubernetes deployment assets.
- An optional OpenTelemetry Collector and Jaeger tracing stack for investigating distributed requests.
- An Nx workspace for organizing service-level build, test, lint, and infrastructure tasks.

## What I focused on

### 1. Running a distributed application locally

I configured a combined Docker Compose entry point under `src/app`. It includes the UI and the core backend services, with an override that wires the UI to the service endpoints and controls service startup dependencies.

This makes it possible to work with the application as a system rather than starting each component independently.

### 2. Distributed tracing and observability

I added a tracing-oriented Docker Compose overlay and an OpenTelemetry Collector configuration.

The tracing flow is:

```text
Retail UI / Backend Services
          |
          | OTLP over HTTP
          v
   OpenTelemetry Collector
          |
          | OTLP HTTP export
          v
        Jaeger
          |
          v
   Trace inspection UI
```

The overlay configures the application services to export traces to the collector. Jaeger provides an interface for exploring traces and understanding how requests move between services.

This is useful for investigating latency, service boundaries, and failures that are difficult to understand from an individual service's logs alone.

### 3. Infrastructure as Code with Terraform

The repository contains separate deployment configurations for different AWS container platforms:

| Deployment target | What the configuration is for |
| --- | --- |
| Amazon EKS | Kubernetes-based deployment with AWS-managed dependencies |
| Amazon ECS | Container orchestration using ECS and Fargate |
| AWS App Runner | Managed deployment of the application services |

The EKS configuration includes networking, cluster and node-group resources, application deployment through Helm, and optional OpenTelemetry and Istio integrations. The ECS configuration includes a VPC, Fargate-based services, service connectivity, and optional observability settings.

These deployment paths provide a way to compare how different AWS container platforms handle application hosting, networking, and service operation.

### 4. Working with a multi-service codebase

The repository uses an Nx workspace to organize application and infrastructure projects. Service-level project definitions expose tasks such as building, testing, linting, and running individual components.

This structure is useful when working across multiple services because it provides a consistent way to discover and execute project tasks.

---

## Architecture

The application is organized around the following responsibilities:

| Component | Responsibility | Implementation |
| --- | --- | --- |
| UI | Storefront and coordination of frontend API calls | Java / Spring Boot |
| Catalog | Product catalog API | Go |
| Cart | Shopping cart management | Java / Spring Boot |
| Checkout | Checkout workflow orchestration | Node.js |
| Orders | Order management | Java / Spring Boot |

The recommendations directory contains an OpenAPI contract. The repository documentation describes the recommendations backend as not implemented; the UI currently uses a stub implementation rather than a separate deployed recommendations service.

### Repository layout

```text
.
├── .github/
│   └── workflows/          # GitHub Actions workflows
├── docs/
│   ├── images/              # Architecture and application images
│   └── features.md          # Application feature notes
├── samples/
│   ├── data/                # Sample catalog data
│   └── images/              # Sample product images
├── src/
│   ├── app/                 # Combined local orchestration
│   │   ├── docker-compose.yml
│   │   ├── compose.override.yaml
│   │   ├── docker-compose.tracing.yml
│   │   └── otel-collector-config.yml
│   ├── catalog/             # Product catalog service
│   ├── cart/                # Cart service
│   ├── checkout/             # Checkout service
│   ├── orders/               # Orders service
│   ├── recommendations/     # Recommendations OpenAPI contract
│   └── ui/                   # Retail storefront
├── terraform/
│   ├── apprunner/
│   ├── ecs/
│   ├── eks/
│   └── lib/
├── nx.json
├── package.json
└── README.md
```

---

## Technology stack

| Area | Technologies |
| --- | --- |
| Cloud platform | AWS |
| Containers | Docker, Docker Compose |
| Orchestration | Kubernetes, Amazon EKS, Amazon ECS, Fargate |
| Application packaging | Helm |
| Infrastructure as Code | Terraform |
| Backend services | Java, Spring Boot, Go, Node.js |
| Workspace tooling | Nx, Yarn |
| Observability | OpenTelemetry, Jaeger |
| CI/CD and repository automation | GitHub Actions |

---

## Run locally

### Prerequisites

Install the following tools before starting:

- Git
- Docker Desktop (including Docker Compose)
- Node.js and Yarn 4 for workspace tooling
- Java 21 and Go if you plan to run or work on those services directly

### 1. Clone the repository

```bash
git clone https://github.com/arian-kovax/Cloud-Native-Retail-App-.git
cd Cloud-Native-Retail-App-
```

### 2. Start the application

From the repository root:

```bash
docker compose --project-directory src/app up --build --detach --wait --wait-timeout 120
```

The root package also defines the following convenience commands:

```bash
yarn compose:up
yarn compose:down
```

### 3. Open the storefront

Once the containers are healthy, open:

- **Storefront:** http://localhost:8888

The Compose configuration publishes the UI on port 8888. Individual service configuration and port mappings are defined in their respective Compose files.

### 4. Stop the application

```bash
docker compose --project-directory src/app down
```

Or use:

```bash
yarn compose:down
```

---

## Explore distributed traces

The repository includes an optional tracing overlay that adds the OpenTelemetry Collector and Jaeger to the local environment.

Start the application with the tracing overlay:

```bash
docker compose \
  --project-directory src/app \
  -f docker-compose.yml \
  -f compose.override.yaml \
  -f docker-compose.tracing.yml \
  up --build --detach --wait
```

Open Jaeger at:

- **Jaeger UI:** http://localhost:16686

The collector receives OTLP traces over HTTP on port 4318 and exports them to Jaeger. Generate application traffic through the storefront, then use Jaeger's service and trace views to inspect the requests that have been recorded.

To stop the stack, use the same Compose files with the `down` command.

---

## Deploy to AWS

Terraform configurations are provided for three deployment approaches.

### Amazon EKS

```bash
cd terraform/eks/default
terraform init
terraform validate
terraform plan
terraform apply
```

After provisioning, configure kubectl using the command returned by:

```bash
terraform output -raw configure_kubectl
```

The repository also includes a minimal EKS configuration under `terraform/eks/minimal`.

### Amazon ECS

```bash
cd terraform/ecs/default
terraform init
terraform validate
terraform plan
terraform apply
```

Retrieve the application endpoint after deployment:

```bash
terraform output -raw application_url
```

### AWS App Runner

```bash
cd terraform/apprunner/default
terraform init
terraform validate
terraform plan
terraform apply
```

Retrieve the application endpoint:

```bash
terraform output -raw application_url
```

> **AWS cost warning:** Applying these Terraform configurations creates cloud resources that can incur charges. Review the plan, understand the services and regions being provisioned, and destroy resources when they are no longer required. Do not apply infrastructure to an account without understanding the expected costs.

---

## Engineering considerations

Some of the areas this project is intended to help me investigate and improve include:

- How independently deployed services communicate and depend on one another.
- How container health checks and startup ordering affect local development.
- How distributed traces help follow a request across service boundaries.
- How the same application architecture can be deployed using different AWS container services.
- How infrastructure can be described, validated, and provisioned with Terraform.
- How a multi-language codebase can be structured and operated consistently.

## Current scope and limitations

A few details are worth making explicit:

- The recommendations backend is not currently implemented as an independent service; the UI uses a stub.
- The repository provides multiple Terraform deployment configurations, but their presence does not imply that every target has been deployed to a live AWS account.
- The local tracing setup is an optional Compose overlay and must be started separately from the default stack.
- This is a learning and development environment, not a production-ready retail platform. Production use would require additional security hardening, secrets management, capacity planning, resilience testing, and operational controls.

## Roadmap

The next areas I plan to explore as the project develops:

- [ ] Implement a standalone recommendations service and connect it to the storefront.
- [ ] Improve automated integration and end-to-end test coverage.
- [ ] Add repeatable local observability checks for cross-service request traces.
- [ ] Review CI workflows for consistent build and test validation.
- [ ] Document deployment decisions and operational trade-offs across EKS, ECS, and App Runner.
- [ ] Add deployment evidence and architecture diagrams from my own environment as the infrastructure work progresses.

I maintain this repository as my own working project to configure, extend, document, and experiment with the cloud-native deployment and observability setup.

Please refer to the upstream repository and the license and attribution files included in this repository for original component ownership and third-party notices.

---

## Author

**Arian Kovacs**

- GitHub: [@arian-kovax](https://github.com/arian-kovax)
- Repository: [Cloud-Native Retail Platform](https://github.com/arian-kovax/Cloud-Native-Retail-App-)
