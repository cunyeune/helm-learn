# _helpers.tpl trong Helm

## 1. `_helpers.tpl` là gì?

`_helpers.tpl` là file **chứa các template helper (hàm dùng chung)** trong Helm chart.

* File nằm trong thư mục `templates/`
* Tên bắt đầu bằng `_` → Helm **không render thành Kubernetes resource**
* Dùng để:

  * Chuẩn hóa naming
  * Chuẩn hóa labels
  * Tránh lặp code
  * Dễ maintain chart

👉 Có thể hiểu:

> `_helpers.tpl` = thư viện hàm cho Helm chart

---

## 2. Vị trí và cấu trúc

```bash
templates/
├── deployment.yaml
├── service.yaml
├── ingress.yaml
├── _helpers.tpl   # <-- file này
```

---

## 3. Cú pháp define / include

### 3.1 Định nghĩa helper (`define`)

```tpl
{{- define "mychart.name" -}}
{{ .Chart.Name }}
{{- end }}
```

* `"mychart.name"` là tên helper (namespace)
* Nên đặt theo format:
  **`<chart-name>.<function>`**

---

### 3.2 Gọi helper (`include`)

```yaml
metadata:
  name: {{ include "mychart.name" . }}
```

📌 `.` là **context**, luôn truyền vào helper

---

## 4. Helper đặt tên resource chuẩn

### 4.1 name (ngắn)

```tpl
{{- define "mychart.name" -}}
{{ .Chart.Name }}
{{- end }}
```

---

### 4.2 fullname (tránh trùng tên)

```tpl
{{- define "mychart.fullname" -}}
{{- if .Values.fullnameOverride }}
{{ .Values.fullnameOverride | trunc 63 | trimSuffix "-" }}
{{- else }}
{{ printf "%s-%s" .Release.Name .Chart.Name | trunc 63 | trimSuffix "-" }}
{{- end }}
{{- end }}
```

Sử dụng:

```yaml
metadata:
  name: {{ include "mychart.fullname" . }}
```

👉 Tránh lỗi:

* Kubernetes name > 63 ký tự
* Trùng resource name

---

## 5. Helper labels chuẩn Kubernetes

### 5.1 labels chung

```tpl
{{- define "mychart.labels" -}}
app.kubernetes.io/name: {{ include "mychart.name" . }}
helm.sh/chart: {{ printf "%s-%s" .Chart.Name .Chart.Version }}
app.kubernetes.io/instance: {{ .Release.Name }}
app.kubernetes.io/managed-by: {{ .Release.Service }}
{{- end }}
```

---

### 5.2 selectorLabels

```tpl
{{- define "mychart.selectorLabels" -}}
app.kubernetes.io/name: {{ include "mychart.name" . }}
app.kubernetes.io/instance: {{ .Release.Name }}
{{- end }}
```

---

### 5.3 Dùng labels trong template

```yaml
metadata:
  labels:
{{ include "mychart.labels" . | nindent 4 }}
```

---

## 6. Helper cho ServiceAccount

```tpl
{{- define "mychart.serviceAccountName" -}}
{{- if .Values.serviceAccount.create }}
{{ default (include "mychart.fullname" .) .Values.serviceAccount.name }}
{{- else }}
default
{{- end }}
{{- end }}
```

---

## 7. Helper image name

```tpl
{{- define "mychart.image" -}}
{{ .Values.image.repository }}:{{ .Values.image.tag | default .Chart.AppVersion }}
{{- end }}
```

Dùng trong Deployment:

```yaml
image: {{ include "mychart.image" . }}
```

---

## 8. Helper Ingress annotations

```tpl
{{- define "mychart.ingress.annotations" -}}
{{- if .Values.ingress.annotations }}
{{ toYaml .Values.ingress.annotations }}
{{- end }}
{{- end }}
```

---

## 9. Tổ chức helper chuẩn (Best Practice)

```tpl
{{/*
Expand the name of the chart
*/}}
{{- define "mychart.name" -}}
{{ .Chart.Name }}
{{- end }}

{{/*
Create a default fully qualified app name
*/}}
{{- define "mychart.fullname" -}}
...
{{- end }}

{{/*
Common labels
*/}}
{{- define "mychart.labels" -}}
...
{{- end }}
```

👉 Comment giúp:

* Người đọc hiểu helper làm gì
* Dễ maintain khi chart lớn

---

## 10. Ví dụ dùng helper trong Deployment

```yaml
metadata:
  name: {{ include "mychart.fullname" . }}
  labels:
{{ include "mychart.labels" . | nindent 4 }}

spec:
  selector:
    matchLabels:
{{ include "mychart.selectorLabels" . | nindent 6 }}
```

---

## 11. Lỗi thường gặp với helpers.tpl

| Lỗi                  | Nguyên nhân     |
| -------------------- | --------------- |
| template not defined | Sai tên helper  |
| nil pointer          | Quên truyền `.` |
| YAML lỗi             | Quên `nindent`  |

📌 Luôn dùng:

```yaml
{{ include "helper.name" . | nindent X }}
```

---

## 12. helpers.tpl cho chart lớn (microservice)

Khuyến nghị:

* Tất cả chart dùng **cùng format helper**
* Copy `_helpers.tpl` làm standard
* Giảm lỗi khi scale hệ thống

---

## 13. helpers.tpl & CI/CD

Trong CI:

```bash
helm lint .
helm template .
```

→ phát hiện lỗi helper sớm, tránh fail khi deploy

---

## 14. Tổng kết

* `_helpers.tpl` giúp chart:

  * Gọn
  * Chuẩn
  * Dễ mở rộng
* Chart chuyên nghiệp **bắt buộc có helpers**
* DevOps nên coi helpers như **framework riêng của team**
