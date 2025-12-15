# Thư mục templates trong Helm

## 1. templates là gì?

Thư mục `templates/` chứa **các file YAML Kubernetes có sử dụng Helm template syntax**.

* Helm sẽ:

  1. Lấy file trong `templates/`
  2. Render (thay thế biến, xử lý logic)
  3. Sinh ra YAML Kubernetes thuần
  4. Apply vào cluster

👉 Kubernetes **không hiểu Helm**, chỉ hiểu YAML sau khi render.

---

## 2. Cấu trúc templates phổ biến

```bash
templates/
├── deployment.yaml
├── service.yaml
├── ingress.yaml
├── configmap.yaml
├── secret.yaml
├── _helpers.tpl
└── NOTES.txt
```

---

## 3. Cú pháp template Helm cơ bản

Helm dùng **Go Template** + **Sprig functions**

### 3.1 In giá trị (Print)

```yaml
replicas: {{ .Values.replicaCount }}
```

| Ký hiệu    | Ý nghĩa          |
| ---------- | ---------------- |
| `{{ }}`    | In giá trị       |
| `.`        | Context hiện tại |
| `.Values`  | values.yaml      |
| `.Chart`   | Chart.yaml       |
| `.Release` | Release info     |

---

### 3.2 Các object quan trọng

```yaml
{{ .Chart.Name }}
{{ .Chart.Version }}

{{ .Release.Name }}
{{ .Release.Namespace }}

{{ .Values.image.tag }}
```

---

## 4. Template Deployment hoàn chỉnh

### 4.1 deployment.yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Release.Name }}
  labels:
    app: {{ .Chart.Name }}
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      app: {{ .Chart.Name }}
  template:
    metadata:
      labels:
        app: {{ .Chart.Name }}
    spec:
      containers:
        - name: {{ .Chart.Name }}
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          imagePullPolicy: {{ .Values.image.pullPolicy }}
```

---

## 5. Logic điều kiện (`if / else`)

### 5.1 Bật/tắt resource

```yaml
{{- if .Values.ingress.enabled }}
apiVersion: networking.k8s.io/v1
kind: Ingress
...
{{- end }}
```

* Nếu `enabled: false` → không tạo Ingress

---

### 5.2 if – else

```yaml
{{- if eq .Values.service.type "NodePort" }}
nodePort: 30080
{{- else }}
port: {{ .Values.service.port }}
{{- end }}
```

---

## 6. Vòng lặp (`range`)

### 6.1 Lặp env variables

values.yaml:

```yaml
env:
  APP_ENV: production
  LOG_LEVEL: info
```

Template:

```yaml
env:
{{- range $key, $value := .Values.env }}
  - name: {{ $key }}
    value: "{{ $value }}"
{{- end }}
```

---

### 6.2 Lặp list

```yaml
imagePullSecrets:
{{- range .Values.imagePullSecrets }}
  - name: {{ .name }}
{{- end }}
```

---

## 7. with – đổi context

```yaml
{{- with .Values.resources }}
resources:
{{- toYaml . | nindent 12 }}
{{- end }}
```

* Tránh viết dài `.Values.resources.xxx`
* Dễ đọc, dễ maintain

---

## 8. Xử lý YAML indentation

### 8.1 toYaml

```yaml
{{ toYaml .Values.resources }}
```

### 8.2 nindent

```yaml
{{- toYaml .Values.resources | nindent 12 }}
```

📌 **Rất quan trọng** để tránh lỗi YAML

---

## 9. Default value & fail-safe

### 9.1 default

```yaml
replicas: {{ .Values.replicaCount | default 1 }}
```

---

### 9.2 required (bắt buộc)

```yaml
image:
  repository: {{ required "image.repository is required" .Values.image.repository }}
```

👉 Helm sẽ fail nếu thiếu giá trị

---

## 10. NOTES.txt

### 10.1 NOTES.txt là gì?

File hiển thị message sau khi install:

```bash
helm install myapp .
```

### 10.2 Ví dụ

```txt
Application {{ .Chart.Name }} has been deployed.

Access it via:
{{- if .Values.ingress.enabled }}
  http://{{ (index .Values.ingress.hosts 0).host }}
{{- else }}
  kubectl port-forward svc/{{ .Release.Name }} 8080:80
{{- end }}
```

---

## 11. Debug template

### 11.1 Render không apply

```bash
helm template myapp .
```

### 11.2 Debug chi tiết

```bash
helm install myapp . --dry-run --debug
```

---

## 12. Lỗi thường gặp trong templates

| Lỗi              | Nguyên nhân                  |
| ---------------- | ---------------------------- |
| YAML parse error | Sai indent                   |
| nil pointer      | Truy cập value không tồn tại |
| map has no entry | Sai key                      |

📌 Giải pháp:

* Dùng `default`
* Dùng `with`
* Validate bằng `helm lint`

---

## 13. Best Practices cho templates

✅ Logic đơn giản, không phức tạp
✅ Không hard-code giá trị
✅ Dùng helper function (`_helpers.tpl`)
✅ Luôn test với `helm template`
✅ Template = logic, values.yaml = data

---

## 14. Ví dụ flow thực tế

```bash
helm install webfilm-backend . \
  -f values-prod.yaml \
  --set image.tag=1.0.1
```

Helm sẽ:

1. Load Chart.yaml
2. Load values.yaml
3. Merge values
4. Render templates
5. Apply YAML

---

## 15. Tổng kết

* `templates/` là nơi Helm **thực sự phát huy sức mạnh**
* Hiểu rõ `if / range / with` là bắt buộc
* Debug tốt → tránh downtime khi deploy