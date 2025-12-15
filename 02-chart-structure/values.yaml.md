# values.yaml trong Helm

## 1. values.yaml là gì?

`values.yaml` là file **chứa toàn bộ cấu hình mặc định** cho Helm chart.

* Dữ liệu trong `values.yaml` sẽ được:

  * Inject vào các file trong `templates/`
  * Truy cập thông qua đối tượng **`.Values`**
* Người dùng có thể **ghi đè (override)** giá trị trong `values.yaml` khi deploy

👉 Nói ngắn gọn:

> `values.yaml` = nơi **tách cấu hình ra khỏi template**

---

## 2. Vị trí của values.yaml

```bash
mychart/
├── Chart.yaml
├── values.yaml       # <-- file này
├── templates/
│   ├── deployment.yaml
│   └── service.yaml
```

---

## 3. Ví dụ values.yaml cơ bản

```yaml
replicaCount: 2

image:
  repository: nginx
  tag: "1.25"
  pullPolicy: IfNotPresent

service:
  type: ClusterIP
  port: 80

resources: {}
```

---

## 4. Cách Helm sử dụng values.yaml

Trong template, bạn truy cập như sau:

```yaml
spec:
  replicas: {{ .Values.replicaCount }}
```

Helm sẽ render thành:

```yaml
replicas: 2
```

---

## 5. Ghi đè giá trị values.yaml (Override)

### 5.1 Ghi đè bằng `--set`

```bash
helm install myapp . \
  --set replicaCount=3
```

### 5.2 Ghi đè bằng file riêng

```bash
helm install myapp . \
  -f values-prod.yaml
```

📌 Thứ tự ưu tiên (từ thấp → cao):

1. `values.yaml`
2. File `-f values-xxx.yaml`
3. `--set`

---

## 6. Cấu trúc values.yaml chuẩn DevOps

### 6.1 replicaCount

```yaml
replicaCount: 2
```

* Số pod chạy song song
* Thường map với `Deployment.spec.replicas`

---

### 6.2 image

```yaml
image:
  repository: myregistry.local/webfilm-backend
  tag: "1.0.0"
  pullPolicy: IfNotPresent
```

Trong template:

```yaml
image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
imagePullPolicy: {{ .Values.image.pullPolicy }}
```

📌 Best practice:

* Không hard-code image trong template
* Image tag nên map với `appVersion`

---

### 6.3 imagePullSecrets

```yaml
imagePullSecrets:
  - name: harbor-secret
```

Trong template:

```yaml
imagePullSecrets:
{{- toYaml .Values.imagePullSecrets | nindent 8 }}
```

---

### 6.4 service

```yaml
service:
  type: ClusterIP
  port: 8080
```

Map với:

```yaml
spec:
  type: {{ .Values.service.type }}
  ports:
    - port: {{ .Values.service.port }}
```

---

### 6.5 ingress

```yaml
ingress:
  enabled: true
  className: nginx
  hosts:
    - host: api.webfilm.local
      paths:
        - path: /
          pathType: Prefix
```

Trong template:

```yaml
{{- if .Values.ingress.enabled }}
apiVersion: networking.k8s.io/v1
kind: Ingress
...
{{- end }}
```

👉 Cho phép bật/tắt Ingress bằng config

---

### 6.6 resources

```yaml
resources:
  limits:
    cpu: "500m"
    memory: "512Mi"
  requests:
    cpu: "200m"
    memory: "256Mi"
```

Template:

```yaml
resources:
{{- toYaml .Values.resources | nindent 12 }}
```

---

### 6.7 env (biến môi trường)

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

### 6.8 configMap

```yaml
config:
  database:
    host: mysql
    port: 3306
```

Trong ConfigMap:

```yaml
data:
  DATABASE_HOST: {{ .Values.config.database.host | quote }}
```

---

## 7. values.yaml cho nhiều môi trường

### 7.1 values-dev.yaml

```yaml
replicaCount: 1
image:
  tag: dev
```

### 7.2 values-prod.yaml

```yaml
replicaCount: 3
image:
  tag: "1.0.0"
resources:
  limits:
    cpu: "1"
    memory: "1Gi"
```

Deploy:

```bash
helm install myapp . -f values-prod.yaml
```

---

## 8. values.yaml và security

❌ **Không nên** lưu secret trực tiếp:

```yaml
dbPassword: 123456
```

✅ Nên dùng:

* Kubernetes Secret
* External Secret
* Helm + SOPS

Ví dụ:

```yaml
secret:
  existingSecret: db-secret
```

---

## 9. Debug values.yaml

### 9.1 Xem giá trị render

```bash
helm template myapp .
```

### 9.2 Xem values đang dùng của release

```bash
helm get values myapp
```

---

## 10. Best Practices cho values.yaml

✅ Cấu trúc rõ ràng, có nhóm logic
✅ Giá trị mặc định an toàn
✅ Không hard-code secrets
✅ Dùng `enabled: true/false` để bật/tắt feature
✅ Viết values.yaml như **API cho chart**

---

## 11. Ví dụ values.yaml hoàn chỉnh (thực tế)

```yaml
replicaCount: 2

image:
  repository: harbor.local/webfilm/backend
  tag: "1.0.0"
  pullPolicy: IfNotPresent

service:
  type: ClusterIP
  port: 8080

ingress:
  enabled: true
  className: nginx
  hosts:
    - host: api.webfilm.local
      paths:
        - path: /
          pathType: Prefix

resources:
  requests:
    cpu: "200m"
    memory: "256Mi"
  limits:
    cpu: "500m"
    memory: "512Mi"
```

---

## 12. Tổng kết

* `values.yaml` là **linh hồn cấu hình** của Helm chart
* Template chỉ nên chứa logic, **không chứa giá trị cứng**
* Viết values.yaml tốt = chart dễ reuse, dễ CI/CD
