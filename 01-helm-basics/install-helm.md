# Install Helm

## 1. Helm là gì và cài Helm để làm gì?

Helm là **package manager cho Kubernetes**, tương tự như:

* `apt` đối với Ubuntu
* `yum` đối với CentOS
* `pip` đối với Python
* `npm` đối với NodeJS

👉 Helm giúp bạn:

* Đóng gói toàn bộ manifest Kubernetes (Deployment, Service, ConfigMap, Secret, …)
* Triển khai ứng dụng **nhanh – lặp lại được – có version**
* Dễ rollback, upgrade, cấu hình theo môi trường

📌 **Helm là CLI tool**, bạn chỉ cần cài Helm **trên máy DevOps**, không cài vào cluster.

---

## 2. Điều kiện trước khi cài Helm

Trước khi cài Helm, bạn cần đảm bảo:

### 2.1 Có Kubernetes cluster

Có thể là:

* Minikube
* Kind
* K3s
* Kubernetes on-prem
* Kubernetes cloud (EKS, GKE, AKS…)

### 2.2 Đã cài `kubectl`

Kiểm tra:

```bash
kubectl version --client
```

### 2.3 `kubectl` đã kết nối được cluster

```bash
kubectl get nodes
```

Nếu ra danh sách node → OK
Nếu lỗi → cần cấu hình lại kubeconfig trước khi học Helm.

---

## 3. Các cách cài Helm

Helm hỗ trợ nhiều hệ điều hành:

* Linux
* macOS
* Windows

👉 **Khuyến nghị**: dùng package manager hoặc script chính thức

---

## 4. Cài Helm trên Linux

### 4.1 Cách 1: Cài bằng script chính thức (Khuyến nghị)

Helm cung cấp script `get-helm-3`

```bash
curl -fsSL https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
```

Script sẽ:

* Tự động detect OS / architecture
* Download Helm version mới nhất
* Cài vào `/usr/local/bin/helm`

#### Kiểm tra

```bash
helm version
```

Kết quả mong đợi:

```text
version.BuildInfo{Version:"v3.x.x", GitCommit:"...", GoVersion:"go1.xx"}
```

---

### 4.2 Cách 2: Cài bằng package manager (APT)

#### Bước 1: Thêm Helm repo

```bash
curl https://baltocdn.com/helm/signing.asc | sudo apt-key add -
sudo apt-get install apt-transport-https --yes
echo "deb https://baltocdn.com/helm/stable/debian/ all main" | sudo tee /etc/apt/sources.list.d/helm-stable-debian.list
```

#### Bước 2: Cài Helm

```bash
sudo apt update
sudo apt install helm
```

#### Kiểm tra

```bash
helm version
```

---

## 5. Cài Helm trên macOS

### 5.1 Cài bằng Homebrew (Khuyến nghị)

```bash
brew install helm
```

Kiểm tra:

```bash
helm version
```

---

### 5.2 Cài thủ công (ít dùng)

1. Download binary từ:
   [https://github.com/helm/helm/releases](https://github.com/helm/helm/releases)

2. Giải nén và copy:

```bash
mv helm /usr/local/bin/
chmod +x /usr/local/bin/helm
```

---

## 6. Cài Helm trên Windows

### 6.1 Cài bằng Chocolatey (Khuyến nghị)

```powershell
choco install kubernetes-helm
```

Kiểm tra:

```powershell
helm version
```

---

### 6.2 Cài bằng Scoop

```powershell
scoop install helm
```

---

### 6.3 Cài thủ công

1. Download file `.zip` từ GitHub Helm
2. Giải nén
3. Add thư mục chứa `helm.exe` vào `PATH`

---

## 7. Kiểm tra Helm sau khi cài

### 7.1 Kiểm tra version

```bash
helm version
```

### 7.2 Kiểm tra Helm có nói chuyện được với cluster không

```bash
helm list
```

Nếu cluster chưa có release nào → kết quả rỗng là **bình thường**.

---

## 8. Helm 2 vs Helm 3 (Rất quan trọng)

| Tiêu chí          | Helm 2      | Helm 3   |
| ----------------- | ----------- | -------- |
| Thành phần server | Có (Tiller) | ❌ Không  |
| Bảo mật           | Kém hơn     | Tốt hơn  |
| Namespace         | Giới hạn    | Tốt      |
| RBAC              | Phức tạp    | Đơn giản |

📌 **Hiện nay chỉ học Helm 3**
👉 Repo này **KHÔNG đề cập Helm 2**

---

## 9. Cấu trúc hoạt động của Helm 3

```text
Helm CLI
   |
   |----> Kubernetes API Server
                |
                |----> Create / Update resources
```

Helm:

* Không chạy pod riêng
* Không cần cài vào cluster
* Chỉ dùng quyền của kubeconfig

---

## 10. Các lỗi thường gặp khi cài Helm

### 10.1 `helm: command not found`

👉 Helm chưa nằm trong `PATH`

Kiểm tra:

```bash
which helm
```

---

### 10.2 `Error: Kubernetes cluster unreachable`

👉 `kubectl` chưa kết nối cluster

Kiểm tra:

```bash
kubectl get nodes
```

---

### 10.3 Permission denied

👉 User không có quyền ghi `/usr/local/bin`

Cách xử lý:

```bash
sudo mv helm /usr/local/bin/
```

---

## 11. Best Practice khi cài Helm

✅ Luôn dùng Helm 3
✅ Kiểm tra `kubectl` trước khi dùng Helm
✅ Không cài Helm trong container trừ khi cần CI/CD
✅ Pin version Helm trong môi trường production

---

## 12. Tổng kết

Sau bước này, bạn đã:

* Hiểu Helm là gì
* Cài Helm đúng cách
* Biết cách kiểm tra Helm hoạt động
* Hiểu kiến trúc Helm 3