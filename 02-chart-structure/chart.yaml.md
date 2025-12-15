# Chart.yaml trong Helm

## 1. Chart.yaml là gì?

`Chart.yaml` là **file metadata (siêu dữ liệu)** quan trọng nhất của một Helm chart.
Nó mô tả thông tin cơ bản của chart như:

* Tên chart
* Phiên bản chart
* Phiên bản ứng dụng
* Mô tả
* Người maintain
* Dependencies (chart phụ thuộc)

👉 Helm **bắt buộc** phải có file `Chart.yaml` để chart có thể hoạt động.

---

## 2. Vị trí của Chart.yaml

Cấu trúc chart Helm tiêu chuẩn:

```bash
mychart/
├── Chart.yaml        # <-- file đang học
├── values.yaml
├── templates/
└── charts/
```

---

## 3. Ví dụ đầy đủ của Chart.yaml

```yaml
apiVersion: v2
name: my-app
description: A Helm chart for deploying My App on Kubernetes

type: application

version: 0.1.0
appVersion: "1.0.0"

keywords:
  - my-app
  - backend
  - api

home: https://example.com/my-app
sources:
  - https://github.com/example/my-app

maintainers:
  - name: devops-team
    email: devops@example.com

icon: https://example.com/logo.png

dependencies:
  - name: mysql
    version: "9.4.0"
    repository: "https://charts.bitnami.com/bitnami"
```

---

## 4. Giải thích chi tiết từng trường

### 4.1 `apiVersion`

```yaml
apiVersion: v2
```

| Giá trị | Ý nghĩa                         |
| ------- | ------------------------------- |
| `v1`    | Helm 2 (đã deprecated)          |
| `v2`    | Helm 3 (hiện tại, **nên dùng**) |

👉 **Luôn dùng `v2` với Helm 3**

---

### 4.2 `name`

```yaml
name: my-app
```

* Tên của Helm chart
* Chỉ được chứa: chữ thường, số, dấu `-`
* **Không được** có khoảng trắng

✅ Ví dụ hợp lệ:

* `web-api`
* `user-service`

❌ Không hợp lệ:

* `My App`
* `my_app`

---

### 4.3 `description`

```yaml
description: A Helm chart for deploying My App on Kubernetes
```

* Mô tả ngắn gọn chart làm gì
* Hiển thị khi chạy:

```bash
helm search repo
```

👉 Nên viết rõ ràng để người khác hiểu chart dùng làm gì

---

### 4.4 `type`

```yaml
type: application
```

Có 2 loại:

| Type          | Ý nghĩa                                            |
| ------------- | -------------------------------------------------- |
| `application` | Chart deploy ứng dụng (phổ biến nhất)              |
| `library`     | Chart dùng làm thư viện (chỉ chứa helper template) |

👉 **Chart thông thường luôn là `application`**

---

### 4.5 `version` (Chart version)

```yaml
version: 0.1.0
```

* Phiên bản **của chart**
* Tuân theo **Semantic Versioning**: `MAJOR.MINOR.PATCH`

Ví dụ:

* `0.1.0`: chart mới, đang phát triển
* `1.0.0`: chart ổn định

📌 Helm dùng version này để:

* Quản lý release
* So sánh, upgrade chart

---

### 4.6 `appVersion` (Application version)

```yaml
appVersion: "1.0.0"
```

* Phiên bản **của ứng dụng**, không phải chart
* Chỉ mang tính **tham khảo**
* Helm **không dùng để so sánh logic**

👉 Thường map với:

* Tag Docker image
* Version phần mềm

💡 Best practice:

```yaml
version: 0.2.0
appVersion: "2.1.3"
```

---

### 4.7 `keywords`

```yaml
keywords:
  - backend
  - api
  - golang
```

* Từ khóa giúp tìm chart
* Dùng khi publish chart repo

---

### 4.8 `home`

```yaml
home: https://example.com/my-app
```

* Trang chủ của project
* Không bắt buộc

---

### 4.9 `sources`

```yaml
sources:
  - https://github.com/example/my-app
```

* Link source code
* Có thể có nhiều link

---

### 4.10 `maintainers`

```yaml
maintainers:
  - name: devops-team
    email: devops@example.com
```

* Người/team chịu trách nhiệm chart
* Nên khai báo trong môi trường công ty

---

### 4.11 `icon`

```yaml
icon: https://example.com/logo.png
```

* URL icon chart
* Chủ yếu dùng khi public chart

---

## 5. Dependencies (Chart phụ thuộc)

### 5.1 Khai báo dependencies

```yaml
dependencies:
  - name: mysql
    version: "9.4.0"
    repository: "https://charts.bitnami.com/bitnami"
```

👉 Nghĩa là:

* Chart này **phụ thuộc** chart `mysql`
* Helm sẽ tự download chart con

### 5.2 Cập nhật dependencies

Sau khi khai báo:

```bash
helm dependency update
```

Sẽ tạo thư mục:

```bash
charts/
└── mysql-9.4.0.tgz
```

---

## 6. So sánh nhanh: version vs appVersion

| Trường       | Dùng cho           |
| ------------ | ------------------ |
| `version`    | Helm chart         |
| `appVersion` | Ứng dụng bên trong |

📌 Khi upgrade chart:

* `version` **bắt buộc tăng**
* `appVersion` tăng khi app đổi version

---

## 7. Best Practices khi viết Chart.yaml

✅ Luôn dùng `apiVersion: v2`
✅ Dùng semantic version cho `version`
✅ `name` rõ ràng, phản ánh đúng service
✅ Ghi đầy đủ `description`, `maintainers`
✅ Tách rõ `chart version` và `app version`

---

## 8. Ví dụ Chart.yaml cho DevOps thực tế

```yaml
apiVersion: v2
name: webfilm-backend
description: Backend API service for WebFilm system

type: application

version: 0.1.0
appVersion: "1.0.0"

maintainers:
  - name: devops
    email: devops@company.local
```

---

## 9. Tổng kết

* `Chart.yaml` là **trái tim metadata** của Helm chart
* Helm **không chạy được** nếu thiếu file này
* Hiểu rõ `version` và `appVersion` là cực kỳ quan trọng khi CI/CD