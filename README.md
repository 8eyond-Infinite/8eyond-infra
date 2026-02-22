# 🛠️ 8eyond Infinite - Infrastructure & Ops

Trung tâm điều khiển hạ tầng cho **8eyond Infinite**.

## 🚀 Tổng quan Hệ thống
- **OS:** Windows 10 + WSL2 (Ubuntu)
- **Engine:** Docker Desktop (Data stored in `D:\DevTools\Docker`)
- **Orchestration:** Kubernetes v1.34.1 (Single Node Cluster)
- **IaC:** Terraform & Helm

---

## 📋 Lệnh vận hành nhanh (Cheat Sheet)

### 1. Quản lý Kubernetes (K8s)
- **Kiểm tra trạng thái:** `kubectl cluster-info`
- **Xem các Pod đang chạy:** `kubectl get pods -A`
- **Theo dõi log Backend:** `kubectl logs -f deployment/backend`

### 2. Quản lý Helm (Gói ứng dụng)
- **Cập nhật Repo:** `helm repo update`
- **Danh sách ứng dụng:** `helm list`
- **Gỡ cài đặt:** `helm uninstall <app-name>`

### 3. Kết nối công cụ (Port Forwarding)
*Lưu ý: Giữ Terminal mở khi chạy các lệnh này.*
- **Redis (cho Redis Insight):** `kubectl port-forward pod/forge-redis 6379:6379`
- **Grafana (Dashboard):** `kubectl port-forward service/grafana 3000:80`

---

## 🔐 Bảo mật & Quản lý
- **Lấy mật khẩu Admin Grafana (PowerShell):**
  ```powershell
  kubectl get secret --namespace default grafana -o jsonpath="{.data.admin-password}" | ForEach-Object { [System.Text.Encoding]::UTF8.GetString([System.Convert]::FromBase64String($_)) }