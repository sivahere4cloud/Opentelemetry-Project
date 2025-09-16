


# 🚀 Project_New_OpenTelemetry

This repository contains a **polyglot microservices demo** instrumented with **OpenTelemetry** to showcase **end‑to‑end observability** in a cloud‑native environment.
It simulates a real‑world **e‑commerce platform** with multiple services written in different languages, deployed using modern DevOps practices.

---

## 🏗️  Architecture at a Glance

The system is organized into four main layers:

### 🖥️  Frontend
- **Web Frontend (Next.js/React)** – user‑facing storefront
- **Frontend Proxy (Envoy)** – routes requests to backend services
- **Image Provider (nginx)** – serves product images
- **Mobile App (React Native)** – simulates mobile traffic

---

### ⚙️ Core Business Services
- **Product Catalog (Go)** – product info
- **Cart (.NET)** – shopping cart management
- **Checkout (Go)** – order checkout
- **Payment (Node.js)** – payment processing
- **Shipping (Rust)** + **Quote (PHP)** – shipping logic
- **Currency (C++)** – currency conversion
- **Email (Ruby)** – order confirmations
- **Ad (Java)** + **Recommendation (Python)** – personalization
- **Fraud Detection (Kotlin)** – fraud checks
- **Accounting (.NET)** – financial records

---

### 📡 Infrastructure & Async Processing
- **Kafka** – async messaging for orders
- **Cache (Valkey/Redis)** – performance optimization
- **Flagd + Flagd‑UI** – feature flagging

---

### 🔍 Observability Stack
- **OpenTelemetry Collector** – central pipeline for telemetry data
- **Jaeger** – distributed tracing
- **Prometheus** – metrics collection
- **OpenSearch** – logs and search
- **Grafana** – dashboards and visualization

---


## 🔄 Data Flow

1. **User request** enters via frontend → routed by Envoy
2. **Backend services** handle business logic (HTTP/gRPC + Kafka)
3. **Telemetry** emitted by each service via OpenTelemetry SDKs
4. **Collector** processes telemetry and exports to Jaeger, Prometheus, OpenSearch
5. **Visualization** in Grafana and Jaeger for full observability

---

## 🛠️  Deployment Journey

### 🔹 Local Development
- Verified the demo architecture (frontend, backend services, observability stack) running on **localhost** using Docker Compose:
  ```bash
  docker-compose up -d
🔹 Cloud Infrastructure with Terraform
- Provisioned AWS infrastructure using Terraform:
- S3 bucket → remote backend for storing Terraform state
- DynamoDB table → state file locking to prevent concurrent changes
- VPC → custom networking for EKS cluster
- EKS Cluster → Kubernetes control plane for deploying workloads
🔹 Application Deployment on AWS
- Deployed the OpenTelemetry demo application onto the EKS cluster.
- Edited the Frontend Proxy (Envoy) deployment to expose services externally.
🔹 Load Balancer → Ingress Controller
- Initially tested with an AWS Load Balancer for external access.
- Later replaced it with an Ingress Controller (NGINX Ingress) to achieve path‑based routing:
- /frontend → frontend service
- /cart → cart service
- /checkout → checkout service
- /observability/* → Jaeger, Grafana, Prometheus, OpenSearch
👉 This provided fine‑grained routing and a more production‑ready setup.

🎯 Key Takeaways
- Demonstrates end‑to‑end DevOps workflow: local → Terraform → AWS EKS.
- Implements remote state management with S3 + DynamoDB.
- Showcases Kubernetes ingress routing for multi‑service apps.
- Provides a realistic microservices demo for DevOps, SRE, and Cloud‑Native learning.



