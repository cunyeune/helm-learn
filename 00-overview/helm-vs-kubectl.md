# Helm vs kubectl

## 1. kubectl là gì?

`kubectl` là CLI chính thức để tương tác với Kubernetes API Server.

Dùng để:
- Apply YAML
- Debug resource
- Scale, rollout, delete

Ví dụ:
```bash
kubectl apply -f deployment.yaml
kubectl get pods
kubectl logs pod-name
````

---

## 2. Helm là gì so với kubectl?

| kubectl                 | Helm                    |
| ----------------------- | ----------------------- |
| Tool thao tác trực tiếp | Tool quản lý package    |
| Apply YAML thuần        | Render YAML từ template |
| Không có version        | Có version & release    |
| Không rollback          | Có rollback             |
| Khó tái sử dụng         | Tái sử dụng cao         |

👉 **Helm không thay thế kubectl**, mà **dùng kubectl bên dưới**.

---

## 3. So sánh chi tiết

### 3.1 Quản lý cấu hình

**kubectl**

```yaml
image: nginx:1.25
```

➡️ Phải sửa tay cho từng môi trường

**Helm**

```yaml
image:
  tag: {{ .Values.image.tag }}
```

➡️ Dùng `values.yaml` cho từng env

---

### 3.2 Triển khai nhiều môi trường

**kubectl**

```text
deployment-dev.yaml
deployment-staging.yaml
deployment-prod.yaml
```

❌ Duplicate YAML

**Helm**

```text
values-dev.yaml
values-prod.yaml
```

✅ 1 chart – nhiều môi trường

---

### 3.3 Upgrade ứng dụng

**kubectl**

```bash
kubectl apply -f deployment.yaml
```

❌ Không track version

**Helm**

```bash
helm upgrade my-app .
```

✅ Có history

---

### 3.4 Rollback

**kubectl**

* Phải nhớ version cũ
* Apply lại YAML

**Helm**

```bash
helm rollback my-app 1
```

---

### 3.5 CI/CD

**kubectl**

* Script dài
* Khó maintain

**Helm**

* Chuẩn
* Gọn
* Dễ automate

---

## 4. Khi nào dùng kubectl?

Dùng `kubectl` khi:

* Debug cluster
* Xem log
* Test nhanh
* Học Kubernetes cơ bản

Ví dụ:

```bash
kubectl exec -it pod -- sh
```

---

## 5. Khi nào dùng Helm?

Dùng Helm khi:

* Deploy application
* Microservices
* Có CI/CD
* Có nhiều môi trường

---

## 6. Helm + kubectl = best practice

Trong thực tế:

* **kubectl** → vận hành & debug
* **Helm** → deploy & lifecycle app

👉 DevOps chuyên nghiệp **luôn dùng cả hai**.

---

## 7. Tổng kết

| Tiêu chí    | kubectl | Helm |
| ----------- | ------- | ---- |
| Deploy app  | ❌       | ✅    |
| Rollback    | ❌       | ✅    |
| Tái sử dụng | ❌       | ✅    |
| Debug       | ✅       | ❌    |
| CI/CD       | ❌       | ✅    |

📌 **Học kubectl trước, Helm sau – đó là con đường đúng.**