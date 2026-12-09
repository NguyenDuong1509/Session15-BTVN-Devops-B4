# BÁO CÁO PHÂN TÍCH: PROMETHEUS FILE SERVICE DISCOVERY (`file_sd_configs`)

## 1. Hạn chế của `static_configs` trong môi trường Microservices

Khi khai báo bằng `static_configs`:
```yaml
scrape_configs:
  - job_name: 'microservices'
    static_configs:
      - targets: ['10.0.0.51:8080', '10.0.0.52:8080']
```
Mỗi khi hệ thống tự động scale thêm container mới (ví dụ `10.0.0.53:8080`), Sysadmin phải sửa trực tiếp file `prometheus.yml` và thực hiện reload hoặc restart Prometheus. Điều này không thể tự động hóa mượt mà qua script/CI-CD.

---

## 2. Giải pháp: Chuyển sang `file_sd_configs` với `targets.json`

### 2.1. Cấu hình `prometheus/prometheus.yml`:
```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: 'microservices'
    file_sd_configs:
      - files:
          - '/etc/prometheus/targets.json'
        refresh_interval: 15s
```

### 2.2. Cấu hình `prometheus/targets.json`:
```json
[
  {
    "targets": [
      "10.0.0.51:8080",
      "10.0.0.52:8080"
    ],
    "labels": {
      "env": "production"
    }
  }
]
```

---

## 3. Cơ chế hoạt động tự động (Không cần Reload / Restart)

1. **File Watcher & Periodic Refresh:** Prometheus theo dõi sự thay đổi của file `/etc/prometheus/targets.json` thông qua cơ chế file-watch của hệ điều hành kết hợp chu kỳ quét lại `refresh_interval: 15s`.
2. **Tách biệt cấu hình và dữ liệu động:**
   - File `prometheus.yml` chứa các cấu hình tĩnh ít thay đổi (scrape_configs, rule_files).
   - File `targets.json` chỉ chứa danh sách IP động và labels (`env: production`). Một script auto-scaling, Ansible hoặc Service Registry chỉ việc ghi đè file `targets.json`.
3. **Zero-Touch Discovery:** Ngay khi `targets.json` được cập nhật thêm `10.0.0.53:8080` (hoặc gỡ bớt node khi scale down), Prometheus tự động cập nhật danh sách scrape targets trong bộ nhớ **mà không cần chạy `/-/reload` hay `docker compose restart`**.
