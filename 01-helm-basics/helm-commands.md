# Helm Commands

## 1. Tổng quan về Helm CLI

Helm CLI dùng để:

* Quản lý chart
* Triển khai ứng dụng lên Kubernetes
* Nâng cấp, rollback, gỡ bỏ release
* Quản lý repository chart

Cú pháp chung:

```bash
helm <command> [subcommand] [flags]
```

Ví dụ:

```bash
helm install my-app ./my-chart
```

---

## 2. Nhóm lệnh cơ bản nhất (BẮT BUỘC PHẢI NHỚ)

| Nhóm       | Lệnh                                                |
| ---------- | --------------------------------------------------- |
| Repository | `repo add`, `repo update`, `repo list`              |
| Chart      | `search`, `show`, `pull`                            |
| Release    | `install`, `upgrade`, `list`, `status`, `uninstall` |
| Debug      | `template`, `lint`, `history`, `rollback`           |

---

## 3. Helm version & help

### 3.1 Kiểm tra version

```bash
helm version
```

---

### 3.2 Xem trợ giúp

```bash
helm help
helm install --help
```

📌 **Luôn dùng `--help` trước khi dùng lệnh mới**

---

## 4. Helm Repository Commands

### 4.1 Thêm repository

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
```

Ý nghĩa:

* `bitnami` → tên repo (alias)
* URL → nơi chứa chart

---

### 4.2 Liệt kê repository

```bash
helm repo list
```

---

### 4.3 Cập nhật repository

```bash
helm repo update
```

📌 **Luôn chạy `repo update` trước khi install chart từ repo**

---

### 4.4 Xóa repository

```bash
helm repo remove bitnami
```

---

## 5. Helm Search Commands

### 5.1 Tìm chart trong repo

```bash
helm search repo nginx
```

---

### 5.2 Tìm chart trên Artifact Hub

```bash
helm search hub prometheus
```

📌 Lệnh này **không cần add repo**

---

## 6. Helm Show Commands

### 6.1 Xem thông tin chart

```bash
helm show chart bitnami/nginx
```

---

### 6.2 Xem values mặc định

```bash
helm show values bitnami/nginx
```

📌 **Rất quan trọng** – dùng trước khi override `values.yaml`

---

### 6.3 Xem README của chart

```bash
helm show readme bitnami/nginx
```

---

## 7. Helm Install

### 7.1 Cài chart đơn giản nhất

```bash
helm install my-nginx bitnami/nginx
```

* `my-nginx` → release name
* `bitnami/nginx` → chart

---

### 7.2 Cài vào namespace cụ thể

```bash
helm install my-nginx bitnami/nginx -n web --create-namespace
```

📌 Best practice: **1 release / 1 namespace**

---

### 7.3 Cài với file values

```bash
helm install my-nginx bitnami/nginx \
  -f values.yaml
```

---

### 7.4 Override value trực tiếp

```bash
helm install my-nginx bitnami/nginx \
  --set service.type=NodePort
```

📌 **Không khuyến nghị dùng `--set` trong production**

---

## 8. Helm List

### 8.1 Liệt kê release trong namespace hiện tại

```bash
helm list
```

---

### 8.2 Liệt kê tất cả namespace

```bash
helm list -A
```

---

## 9. Helm Status

```bash
helm status my-nginx
```

Hiển thị:

* Trạng thái release
* Resource đã tạo
* Notes của chart

---

## 10. Helm Upgrade

### 10.1 Upgrade chart

```bash
helm upgrade my-nginx bitnami/nginx
```

---

### 10.2 Upgrade với values mới

```bash
helm upgrade my-nginx bitnami/nginx \
  -f values.yaml
```

---

### 10.3 Install nếu chưa tồn tại

```bash
helm upgrade --install my-nginx bitnami/nginx
```

📌 **Rất hay dùng trong CI/CD**

---

## 11. Helm Uninstall

```bash
helm uninstall my-nginx
```

📌 Lệnh này:

* Xóa toàn bộ resource Kubernetes
* Xóa release khỏi Helm

---

## 12. Helm Template (CỰC KỲ QUAN TRỌNG)

### 12.1 Render YAML ra stdout

```bash
helm template my-nginx bitnami/nginx
```

👉 Không deploy gì cả

---

### 12.2 Render với values

```bash
helm template my-nginx bitnami/nginx \
  -f values.yaml
```

📌 Dùng để:

* Debug chart
* Kiểm tra manifest trước khi apply
* Dùng trong GitOps

---

## 13. Helm Lint

```bash
helm lint ./my-chart
```

Kiểm tra:

* Syntax
* Best practice
* Missing fields

---

## 14. Helm History & Rollback

### 14.1 Xem lịch sử release

```bash
helm history my-nginx
```

---

### 14.2 Rollback version cũ

```bash
helm rollback my-nginx 1
```

📌 Helm **KHÔNG xóa version cũ** → rollback rất nhanh

---

## 15. Helm Pull

### 15.1 Download chart về local

```bash
helm pull bitnami/nginx
```

---

### 15.2 Download & giải nén

```bash
helm pull bitnami/nginx --untar
```

---

## 16. Helm Debug Mode

```bash
helm install my-nginx bitnami/nginx --debug --dry-run
```

📌 `--dry-run` = không apply
📌 `--debug` = in chi tiết

---

## 17. So sánh Helm vs kubectl

| Tác vụ   | kubectl    | helm    |
| -------- | ---------- | ------- |
| Deploy   | Nhiều file | 1 chart |
| Rollback | Khó        | Rất dễ  |
| Version  | Không      | Có      |
| Template | Không      | Có      |

---

## 18. Lỗi thường gặp

### 18.1 Release name đã tồn tại

```text
Error: cannot re-use a name that is still in use
```

👉 Dùng:

```bash
helm upgrade
```

hoặc

```bash
helm uninstall
```

---

### 18.2 Chart không tồn tại

```text
Error: chart "nginx" not found
```

👉 Chạy:

```bash
helm repo update
```

---

## 19. Best Practice dùng Helm

✅ Luôn dùng `helm template` trước
✅ Values theo môi trường (`values-dev.yaml`, `values-prod.yaml`)
✅ Không commit secrets vào repo
✅ Dùng `helm upgrade --install` cho CI/CD

---

## 20. Tổng kết

Sau file này, bạn đã:

* Nắm được **toàn bộ lệnh Helm quan trọng**
* Biết cách install / upgrade / rollback
* Hiểu cách debug chart
