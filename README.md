# Session 15 - Bài tập 4: Tự động hóa Giám sát với Prometheus Service Discovery

Dự án triển khai cơ chế **`file_sd_configs`** trong Prometheus để tự động phát hiện các microservice backend khi scale up/down thông qua file `targets.json` mà không cần reload hay restart Prometheus.

---

## 🛠️ Cấu hình hoàn chỉnh

### 1. `prometheus/prometheus.yml`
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

### 2. `prometheus/targets.json`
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

## 🚀 Lợi ích & Kiểm thử

- Khi cần thêm hoặc bớt server (scale up/down), chỉ cần cập nhật `prometheus/targets.json`, Prometheus tự động nhận diện trong vòng `15s` mà **không cần reload/restart**.

```bash
# Kiểm tra cú pháp cấu hình:
docker run --rm --entrypoint /bin/promtool \
  -v $(pwd)/prometheus/prometheus.yml:/etc/prometheus/prometheus.yml \
  -v $(pwd)/prometheus/targets.json:/etc/prometheus/targets.json \
  prom/prometheus:v2.48.0 check config /etc/prometheus/prometheus.yml

# Xem danh sách targets đã nạp từ targets.json:
curl -s http://localhost:9090/api/v1/targets | jq '.data.activeTargets[] | {scrapeUrl, env: .labels.env}'
```

---

## 🖼️ Minh chứng hoàn thành (Proofs)

Các ảnh chụp màn hình minh chứng nằm trong `homework/session_15/exercise_04/`:
1. `prometheus_file_sd_config_proof.png`: File `prometheus.yml` sử dụng `file_sd_configs` và kiểm tra `promtool` SUCCESS.
2. `targets_json_production_labels_proof.png`: File `targets.json` khai báo 2 IP `10.0.0.51:8080`, `10.0.0.52:8080` với nhãn `env: production`.
3. `prometheus_auto_discovery_no_restart_proof.png`: Prometheus tự động nhận danh sách IP từ `targets.json` và tự phát hiện target mới `10.0.0.53:8080` không cần reload/restart.
