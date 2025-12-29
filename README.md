# Final Folder Structure

```bash
/opt/otel-tempo
├── docker-compose.yml
├── otel-collector.yaml
├── prometheus.yml
├── tempo.yaml
└── alloy
    └── config.alloy
```


# File Contents (copy‑paste ready)

## A) `/opt/otel-tempo/docker-compose.yml`

> ✅ Services: **otel-collector + alloy + tempo + prometheus**


```yaml
# -------------------------------------------------
# Components:
# - OTEL Collector (BasicAuth + optional sampling) -> Alloy
# - Alloy: servicegraph + spanmetrics -> remote_write -> Prometheus
# - Tempo: trace storage/query (local backend)
# -------------------------------------------------

services:

  otel-collector:
    image: otel/opentelemetry-collector-contrib:0.142.0
    container_name: otel-collector
    command: ["--config=/etc/otelcol/otel-collector.yaml"]
    volumes:
      - ./otel-collector.yaml:/etc/otelcol/otel-collector.yaml:ro
    ports:
      - "4317:4317"   # OTLP gRPC (DEVs send traces here)
      - "4318:4318"   # OTLP HTTP (DEVs send traces here)
    restart: unless-stopped
    mem_limit: 2g
    cpus: "2.0"
    depends_on:
      - alloy

  tempo-init:
    image: busybox:latest
    volumes:
      - tempo-data:/data
    command: >
      sh -c "
        mkdir -p /data/blocks /data/wal &&
        chmod 777 /data /data/blocks /data/wal &&
        echo 'Permissions fixed on /data (blocks + wal)'
      "
    restart: "no"

  tempo:
    image: grafana/tempo:2.9.0
    container_name: tempo
    command:
      - "-config.file=/etc/tempo/tempo.yaml"
      - "-config.expand-env=true"
    volumes:
      - ./tempo.yaml:/etc/tempo/tempo.yaml:ro
      - tempo-data:/data
    ports:
      - "3200:3200"   # Tempo query API (Grafana later will use this)
    restart: unless-stopped
    mem_limit: 12g
    cpus: "5.0"
    depends_on:
      - tempo-init
    healthcheck:
      test: ["CMD", "wget", "--quiet", "--spider", "http://localhost:3200/ready"]
      interval: 15s
      timeout: 5s
      retries: 5

  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    command:
      - "--config.file=/etc/prometheus/prometheus.yml"
      - "--web.enable-remote-write-receiver"
      - "--storage.tsdb.retention.time=30d"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - prometheus-data:/prometheus
    ports:
      - "9090:9090"   # Prometheus (Grafana later will use this)
    restart: unless-stopped
    mem_limit: 2g
    cpus: "2.0"

  alloy:
    image: grafana/alloy:latest
    container_name: alloy
    command:
      - "run"
      - "--server.http.listen-addr=0.0.0.0:12345"
      - "/etc/alloy/config.alloy"
    volumes:
      - ./alloy/config.alloy:/etc/alloy/config.alloy:ro
    ports:
      - "12345:12345"  # Optional Alloy UI/debug (আপনি চাইলে firewall দিয়ে block করতে পারেন)
    restart: unless-stopped
    mem_limit: 2g
    cpus: "2.0"
    depends_on:
      - tempo
      - prometheus

volumes:
  tempo-data:
    driver: local
    driver_opts:
      type: none
      o: bind
      device: /data

  prometheus-data:
```

---

## B) `/opt/otel-tempo/otel-collector.yaml`

> ✅ Developers OTLP পাঠাবে **collector এ**
> ✅ BasicAuth enabled (আপনি চাইলে disable করতে পারেন)
> ✅ Collector → Alloy forward করবে

```yaml
extensions:
  basicauth/otel:
    htpasswd:
      inline: "oteluser:$apr1$SmO2Ovoq$hGQv4ZxNujWGmlWCqlBdC1"  # TODO: replace

receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
        auth:
          authenticator: basicauth/otel
      http:
        endpoint: 0.0.0.0:4318
        auth:
          authenticator: basicauth/otel

processors:
  # NOTE: sampling_percentage=100 মানে no sampling.
  # Production volume বেশি হলে 5-20% দিতে পারেন।
  probabilistic_sampler:
    hash_seed: 42
    sampling_percentage: 100.0

  memory_limiter:
    check_interval: 5s
    limit_percentage: 70
    spike_limit_percentage: 20

  batch:
    send_batch_size: 1000
    timeout: 10s

exporters:
  otlp/alloy:
    endpoint: alloy:4317
    tls:
      insecure: true

service:
  extensions: [basicauth/otel]
  pipelines:
    traces:
      receivers: [otlp]
      processors: [probabilistic_sampler, memory_limiter, batch]
      exporters: [otlp/alloy]
```

---

## C) `/opt/otel-tempo/alloy/config.alloy`

> ✅ Alloy OTLP receive করবে (collector থেকে)
> ✅ Service Graph + Span Metrics generate করবে
> ✅ Prometheus‑এ remote_write করবে
> ✅ Tempo‑তে traces পাঠাবে

```alloy
logging {
  level = "info"
}

otelcol.receiver.otlp "from_collector" {
  grpc { endpoint = "0.0.0.0:4317" }
  http { endpoint = "0.0.0.0:4318" }

  output {
    traces = [otelcol.processor.batch.traces.input]
  }
}

otelcol.processor.batch "traces" {
  output {
    traces = [
      otelcol.exporter.otlp.tempo.input,
      otelcol.connector.servicegraph.default.input,
      otelcol.connector.spanmetrics.default.input,
    ]
  }
}

otelcol.connector.servicegraph "default" {
  metrics_flush_interval = "15s"

  store {
    ttl       = "10s"
    max_items = 50000
  }

  output {
    metrics = [otelcol.exporter.prometheus.default.input]
  }
}

otelcol.connector.spanmetrics "default" {
  namespace               = "traces.spanmetrics"
  metrics_flush_interval  = "15s"
  aggregation_temporality = "CUMULATIVE"

  histogram {
    unit = "ms"
    explicit {
      buckets = ["5ms","10ms","25ms","50ms","100ms","250ms","500ms","1s","2s","5s","10s"]
    }
  }

  output {
    metrics = [otelcol.exporter.prometheus.default.input]
  }
}

otelcol.exporter.prometheus "default" {
  forward_to = [prometheus.remote_write.local.receiver]
}

prometheus.remote_write "local" {
  endpoint {
    url = "http://prometheus:9090/api/v1/write"
  }
}

otelcol.exporter.otlp "tempo" {
  client {
    endpoint = "tempo:4317"
    tls { insecure = true }
  }
}
```

---

## D) `/opt/otel-tempo/prometheus.yml`

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: prometheus
    static_configs:
      - targets: ["prometheus:9090"]
```

---

## E) `/opt/otel-tempo/tempo.yaml`

```yaml
stream_over_http_enabled: true

server:
  http_listen_port: 3200
  log_level: info

distributor:
  receivers:
    otlp:
      protocols:
        grpc:
          endpoint: 0.0.0.0:4317
        http:
          endpoint: 0.0.0.0:4318

ingester:
  trace_idle_period: 30s
  max_block_duration: 30m

compactor:
  compaction:
    block_retention: 360h   # 30 days

storage:
  trace:
    backend: local
    local:
      path: /data/blocks
    wal:
      path: /data/wal

memberlist:
  join_members:
    - tempo:7946
```

---

# Run Commands (infra bring-up)

```bash
cd /opt/otel-tempo
docker compose up -d
docker compose ps
```

---

# Developers‑দের জন্য Endpoint Summary

* **Send traces (OTLP gRPC):** `http://<server-ip>:4317`
* **Send traces (OTLP HTTP):** `http://<server-ip>:4318`
* **Tempo API:** `http://<server-ip>:3200`
* **Prometheus:** `http://<server-ip>:9090`

---

# Grafana manually add করলে কী কী datasource লাগবে (quick)

Grafana → Data Sources:

* **Prometheus URL:** `http://<server-ip>:9090`
* **Tempo URL:** `http://<server-ip>:3200`
* Tempo datasource settings → **Service map datasource = Prometheus**

---
---
---



</br>



---

# 🧭 Step-by-Step: Grafana GUI Setup

ধরি Grafana already running আছে (`http://<grafana-ip>:3000`)

---

## 🔹 STEP 1: Grafana Login

1. Browser খুলুন

   ```
   http://<grafana-ip>:3000
   ```
2. Login

   * Username: `admin`
   * Password: `admin` (বা যেটা সেট করেছেন)

---

## 🔹 STEP 2: Prometheus Datasource Add করুন

### 2.1 Data Sources পেজে যান

Left sidebar →
**⚙️ Administration → Data sources → Add data source**

### 2.2 Prometheus Select করুন

* Data source type: **Prometheus**

### 2.3 Prometheus Config

| Field  | Value                           |
| ------ | ------------------------------- |
| Name   | `Prometheus`                    |
| URL    | `http://<infra-server-ip>:9090` |
| Access | Server (default)                |

⬇️ নিচে গিয়ে
👉 **Save & test**

✅ Green message আসতে হবে:

> *Data source is working*

---

## 🔹 STEP 3: Tempo Datasource Add করুন (সবচেয়ে গুরুত্বপূর্ণ)

### 3.1 Add Data Source

**Add data source → Tempo**

### 3.2 Tempo Basic Config

| Field  | Value                           |
| ------ | ------------------------------- |
| Name   | `Tempo`                         |
| URL    | `http://<infra-server-ip>:3200` |
| Access | Server                          |

---

### 3.3 Tempo → Trace to Metrics (CRITICAL)

Scroll করুন **Trace to metrics** section এ:

| Field                 | Value          |
| --------------------- | -------------- |
| Data source           | **Prometheus** |
| Span start time shift | `-5m`          |
| Span end time shift   | `+5m`          |

✅ এটা Spanmetrics কাজ করাতে লাগে

---

### 3.4 Tempo → Service Graph (CRITICAL)

Scroll করুন **Service graph** section এ:

| Field       | Value          |
| ----------- | -------------- |
| Data source | **Prometheus** |

✅ না দিলে Service Graph আসবে না

---

### 3.5 Tempo → Node Graph Enable

Scroll করুন **Node graph** section এ:

✔️ **Enable node graph**

---

### 3.6 Save

👉 **Save & test**

Expected:

> ✔️ Data source connected
> ✔️ TraceQL enabled

---

## 🔹 STEP 4: Verify Traces (Explore → Tempo)

1. Left sidebar → **Explore**
2. Top left datasource dropdown → **Tempo**
3. Query type → **Search**
4. Click **Run query**

👉 Traces list দেখালে OK
👉 কোনো trace খুলে span tree দেখুন

---

## 🔹 STEP 5: Service Graph / Node Graph দেখা

### 5.1 Service Graph

Explore → Tempo
Query type: **Service Graph**

* Time range: **Last 15m / 30m**
* Click **Run query**

👉 Services গুলো node হিসেবে আসবে
👉 Edge থাকলে service-to-service call দেখাবে

---

### 5.2 Node Graph View

Explore → Tempo
Left panel → **Node graph**

👉 Circle-based graph দেখবেন

* latency
* RPS
* error rate (future)


---

# 🧪 Common Problems & Fix

### ❌ Service Graph Empty

✔️ Check:

* Prometheus datasource added?
* Tempo datasource → **Service graph datasource = Prometheus**?

---


### ❌ Traces visible but metrics empty

✔️ Alloy running?
✔️ `otelcol.connector.servicegraph` enabled? (আপনার আছে ✅)

---

# 🧾 What Developers Need (Share this)

Developers only need:

```
OTLP Endpoint (gRPC): http://<infra-ip>:4317
OTLP Endpoint (HTTP): http://<infra-ip>:4318
```

Grafana setup **central team একবারই করবে**।