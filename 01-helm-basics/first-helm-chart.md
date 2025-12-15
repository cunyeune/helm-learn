# First Helm Chart

## 1. Mục tiêu của bài này

Sau bài này, bạn sẽ:

* Hiểu **Helm chart là gì**
* Biết cấu trúc **chuẩn của một Helm chart**
* Tự tạo **chart đầu tiên**
* Deploy ứng dụng lên Kubernetes bằng Helm
* Biết cách **custom values**
* Hiểu luồng Helm render → apply

---

## 2. Helm Chart là gì?

**Helm Chart** là một package chứa:

* Kubernetes manifest (YAML)
* Template (`{{ }}`)
* Cấu hình (`values.yaml`)
* Metadata (`Chart.yaml`)

📌 Một chart = **1 ứng dụng**

---

## 3. Tạo Helm Chart đầu tiên

### 3.1 Tạo chart bằng lệnh `helm create`

```bash
helm create my-first-chart
```

Cấu trúc sinh ra:

```text
my-first-chart/
├── Chart.yaml
├── values.yaml
├── charts/
├── templates/
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── serviceaccount.yaml
│   ├── ingress.yaml
│   ├── _helpers.tpl
│   └── NOTES.txt
```

📌 Helm đã tạo **chart chuẩn production**

---

## 4. Phân tích từng thành phần (RẤT QUAN TRỌNG)

---

## 4.1 Chart.yaml – Metadata của chart

```yaml
apiVersion: v2
name: my-first-chart
description: A Helm chart for Kubernetes
type: application
version: 0.1.0
appVersion: "1.0.0"
```

| Field      | Ý nghĩa                        |
| ---------- | ------------------------------ |
| apiVersion | Helm chart API (v2 cho Helm 3) |
| name       | Tên chart                      |
| version    | Version của chart              |
| appVersion | Version ứng dụng               |

📌 **version ≠ appVersion**

---

## 4.2 values.yaml – Cấu hình mặc định

```yaml
replicaCount: 1

image:
  repository: nginx
  pullPolicy: IfNotPresent
  tag: "latest"

service:
  type: ClusterIP
  port: 80
```

📌 Toàn bộ file này **có thể override**

---

## 4.3 templates/ – Nơi Helm render YAML

Đây là nơi:

* Chứa manifest Kubernetes
* Dùng template syntax (`{{ }}`)

---

## 5. Hiểu Helm Template Syntax

Ví dụ trong `deployment.yaml`:

```yaml
replicas: {{ .Values.replicaCount }}
```

### 5.1 Các biến quan trọng

| Biến            | Ý nghĩa                |
| --------------- | ---------------------- |
| `.Values`       | Giá trị từ values.yaml |
| `.Chart`        | Thông tin chart        |
| `.Release`      | Thông tin release      |
| `.Capabilities` | Thông tin cluster      |

---

### 5.2 Ví dụ `.Release`

```yaml
name: {{ .Release.Name }}
namespace: {{ .Release.Namespace }}
```

---

## 6. Deploy chart đầu tiên

### 6.1 Render trước để kiểm tra

```bash
helm template my-app ./my-first-chart
```

📌 Không tạo resource, chỉ render YAML

---

### 6.2 Deploy thật lên cluster

```bash
helm install my-app ./my-first-chart
```

Kiểm tra:

```bash
kubectl get pods
helm list
```

---

## 7. Custom Values

### 7.1 Override bằng file values

Tạo `values-dev.yaml`:

```yaml
replicaCount: 2

image:
  tag: "1.25"
```

Deploy:

```bash
helm upgrade --install my-app ./my-first-chart \
  -f values-dev.yaml
```

---

### 7.2 Override bằng `--set`

```bash
helm install my-app ./my-first-chart \
  --set replicaCount=3
```

📌 Không khuyến nghị dùng lâu dài

---

## 8. Notes.txt – Hướng dẫn sau khi deploy

Ví dụ:

```text
1. Get the application URL by running these commands:
```

Helm sẽ in ra **sau khi install thành công**

---

## 9. Helpers.tpl – Chuẩn hóa template

File `_helpers.tpl` dùng để:

* Define function
* Chuẩn hóa naming
* Tránh lặp code

Ví dụ:

```yaml
{{- define "my-first-chart.fullname" -}}
{{ .Release.Name }}-{{ .Chart.Name }}
{{- end -}}
```

Dùng:

```yaml
name: {{ include "my-first-chart.fullname" . }}
```

---

## 10. Upgrade Chart

Sửa `values.yaml`:

```yaml
replicaCount: 3
```

Upgrade:

```bash
helm upgrade my-app ./my-first-chart
```

---

## 11. Rollback Chart

Xem history:

```bash
helm history my-app
```

Rollback:

```bash
helm rollback my-app 1
```

---

## 12. Lint & Debug

### 12.1 Lint

```bash
helm lint ./my-first-chart
```

---

### 12.2 Dry-run + debug

```bash
helm install my-app ./my-first-chart \
  --dry-run --debug
```

---

## 13. Best Practice khi tạo chart

✅ 1 chart = 1 ứng dụng
✅ Không hardcode value
✅ Tách values theo môi trường
✅ Dùng `_helpers.tpl`
✅ Luôn `helm template` trước deploy

---

## 14. Cleanup

```bash
helm uninstall my-app
```

---

## 15. Tổng kết

Bạn đã:

* Tạo Helm chart đầu tiên
* Hiểu cấu trúc chart
* Deploy & upgrade ứng dụng
* Biết debug & rollback
