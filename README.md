# Learn Helm 🚀

Repository này được tạo ra nhằm mục đích **học, ghi chú và thực hành Helm từ cơ bản đến nâng cao**, dành cho DevOps Engineer làm việc với Kubernetes.

Helm được sử dụng để:
- Đóng gói ứng dụng Kubernetes
- Quản lý cấu hình theo môi trường
- Triển khai, nâng cấp và rollback ứng dụng một cách nhất quán

---

## 🎯 Mục tiêu

- Hiểu rõ **Helm core concepts**
- Thành thạo **viết và tùy biến Helm chart**
- Áp dụng Helm vào **môi trường thực tế (CI/CD, multi-env)**
- Xây dựng bộ chart có thể tái sử dụng trong công việc

---

## 🧠 Đối tượng

- DevOps / SRE
- Backend Engineer làm việc với Kubernetes
- Người đã có kiến thức cơ bản về Kubernetes và YAML

---

## 📌 Yêu cầu kiến thức trước khi học

- Kubernetes fundamentals (Pod, Deployment, Service, ConfigMap, Secret)
- YAML
- kubectl
- Docker (khuyến nghị)

---

## 🧩 Nội dung chính

### 00. Overview
- Helm là gì?
- Tại sao cần Helm?
- Helm vs kubectl

### 01. Helm Basics
- Cài đặt Helm
- Các lệnh Helm cơ bản
- Tạo Helm chart đầu tiên

### 02. Chart Structure
- Chart.yaml
- values.yaml
- templates/
- _helpers.tpl

### 03. Template Engine
- Go template syntax
- Control flow (if, range, with)
- Functions thường dùng
- Best practices khi viết template

### 04. Values & Multi Environment
- values theo môi trường (dev/staging/prod)
- Override values
- --set vs -f

### 05. Practice Charts
- Simple API
- Database (MySQL, Redis)
- Best practice chart structure

### 06. Dependencies
- Chart dependency
- Parent / Child chart
- helm dependency update

### 07. CI/CD
- Helm trong GitLab CI
- Deploy bằng Helm pipeline
- Versioning chart

### 08. Security
- Secrets trong Helm
- RBAC
- TLS / SSL
- Helm + cert-manager (concept)

### 09. Debug & Best Practices
- helm lint
- helm template
- dry-run
- Debug lỗi thường gặp

### Labs
- Deploy app bằng Helm
- Upgrade & rollback
- Multi-environment deployment

---

## 📁 Cấu trúc Repository

```text
learn-helm/
├── 00-overview/
├── 01-helm-basics/
├── 02-chart-structure/
├── 03-template-engine/
├── 04-values-and-env/
├── 05-practice-charts/
├── 06-dependencies/
├── 07-cicd/
├── 08-security/
├── 09-debug-and-best-practice/
└── labs/
