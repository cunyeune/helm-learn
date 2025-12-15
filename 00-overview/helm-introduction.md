# Helm Introduction

## 1. Helm là gì?

Helm là **package manager cho Kubernetes**, giúp bạn:
- Đóng gói (package) các tài nguyên Kubernetes
- Cài đặt, nâng cấp, rollback ứng dụng một cách **nhanh, nhất quán**
- Quản lý cấu hình theo môi trường (dev / staging / prod)

👉 Nếu Kubernetes giống như **Linux**, thì **Helm giống như apt/yum**.

---

## 2. Vấn đề khi triển khai Kubernetes thuần (kubectl)

Khi triển khai ứng dụng bằng `kubectl apply`, bạn thường gặp các vấn đề:

- Phải quản lý **nhiều file YAML**
- Hard-code giá trị (image, port, env, domain…)
- Khó tái sử dụng giữa các môi trường
- Rollback phức tạp
- Không có version cho deployment

Ví dụ:
```bash
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl apply -f ingress.yaml
````

➡️ Khi ứng dụng lớn lên, số lượng YAML có thể lên đến **hàng chục hoặc hàng trăm file**.

---

## 3. Helm giải quyết vấn đề gì?

Helm giúp bạn:

✅ Gom nhiều file YAML thành **1 Helm Chart**
✅ Tách **logic triển khai** và **cấu hình**
✅ Quản lý version cho application
✅ Hỗ trợ upgrade / rollback
✅ Chuẩn hóa cách deploy giữa các team

---

## 4. Helm Chart là gì?

**Helm Chart** là một package mô tả toàn bộ ứng dụng Kubernetes.

Một chart thường bao gồm:

* Deployment
* Service
* Ingress
* ConfigMap
* Secret
* HPA (nếu có)

📦 Chart ≈ 1 ứng dụng

---

## 5. Các khái niệm quan trọng trong Helm

### 5.1 Chart

* Là thư mục chứa toàn bộ cấu hình Helm
* Có thể public hoặc private
* Ví dụ: `nginx`, `mysql`, `elasticsearch`

---

### 5.2 Release

* Là **một instance của Chart** đã được cài vào cluster
* Một chart có thể có **nhiều release**

Ví dụ:

```bash
helm install my-nginx nginx-chart
helm install my-nginx-prod nginx-chart
```

---

### 5.3 values.yaml

* File chứa **biến cấu hình**
* Có thể override khi cài đặt

Ví dụ:

```yaml
image:
  repository: nginx
  tag: 1.25
```

---

### 5.4 Template

* Helm sử dụng **Go Template**
* Cho phép:

  * Condition (`if`)
  * Loop (`range`)
  * Variable

Ví dụ:

```yaml
image: {{ .Values.image.repository }}:{{ .Values.image.tag }}
```

---

## 6. Cách Helm hoạt động (High-level)

1. Bạn viết Helm Chart
2. Helm render template + values → YAML thuần
3. Helm gửi YAML cho Kubernetes API
4. Kubernetes tạo resource

```text
Chart + values
      ↓
   Render
      ↓
 Kubernetes YAML
      ↓
  kubectl apply (ngầm)
```

---

## 7. Helm dùng trong thực tế khi nào?

Helm rất phù hợp khi:

* Deploy microservices
* Có nhiều môi trường
* Cần CI/CD
* Dùng Kubernetes lâu dài

Không nên dùng Helm khi:

* Chỉ deploy 1 Pod đơn giản
* Học Kubernetes cơ bản (nên học kubectl trước)

---

## 8. Helm versions

| Helm version | Trạng thái     |
| ------------ | -------------- |
| Helm v2      | ❌ Deprecated   |
| Helm v3      | ✅ Đang sử dụng |

📌 **Helm v3 không còn Tiller**, bảo mật tốt hơn.

---

## 9. Ai nên học Helm?

* DevOps Engineer
* Platform Engineer
* Backend Engineer deploy trên Kubernetes
* SRE

👉 Với vai trò DevOps (như bạn), Helm là **kỹ năng bắt buộc**.

---

## 10. Tổng kết

* Helm giúp quản lý ứng dụng Kubernetes **chuyên nghiệp**
* Chuẩn hóa deploy
* Dễ mở rộng
* Dễ tích hợp CI/CD

📘 Phần tiếp theo: **So sánh Helm vs kubectl**

