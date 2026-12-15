# DevSecOps Monitoring Stack — Pertemuan 13
## Security Monitoring & Observability dengan ELK + Prometheus + Grafana

**Mata Kuliah:** DevSecOps  
**Institusi:** STT Nurul Fikri  
**Instructor:** April Rustianto, S.Komp., M.T., CCIE

---

## Struktur Direktori

```
devsecops-monitoring/
├── .env                          # Environment variables (password, port)
├── docker-compose.yml            # Definisi semua service
├── .github/
│   └── workflows/
│       └── deploy-monitoring.yml # CI/CD GitHub Actions
├── logstash/
│   └── pipeline/
│       └── security.conf         # Logstash pipeline (Grok + GeoIP)
├── filebeat/
│   └── filebeat.yml              # Filebeat log shipper
├── prometheus/
│   ├── prometheus.yml            # Scrape configs
│   ├── alertmanager.yml          # Alert routing
│   └── rules/
│       └── security_rules.yml   # Alert rules (SSH, HTTP, disk, CPU)
├── grafana/
│   ├── provisioning/
│   │   ├── datasources/
│   │   │   └── datasources.yml  # Auto-provision Prometheus + ES
│   │   └── dashboards/
│   │       └── dashboards.yml   # Dashboard provider config
│   └── dashboards/
│       └── security.json        # Security monitoring dashboard (11 panels)
└── nginx/
    └── nginx.conf               # Nginx + /nginx_status endpoint
```

## Cara Menjalankan

```bash
# 1. Clone atau extract project
cd devsecops-monitoring

# 2. Edit password di .env (WAJIB sebelum production)
nano .env

# 3. Jalankan semua service
docker compose up -d

# 4. Pantau startup (tunggu ~2-3 menit)
docker compose ps
docker compose logs -f

# 5. Akses layanan
# Kibana     : http://localhost:5601  (user: elastic)
# Prometheus : http://localhost:9090
# Grafana    : http://localhost:3000  (user: admin)
# Alertmanager: http://localhost:9093
```

## URL Layanan

| Service | URL | Credentials |
|---------|-----|-------------|
| Elasticsearch | http://localhost:9200 | elastic / StrongPass@123 |
| Kibana | http://localhost:5601 | elastic / StrongPass@123 |
| Prometheus | http://localhost:9090 | - |
| Alertmanager | http://localhost:9093 | - |
| Grafana | http://localhost:3000 | admin / admin@grafana123 |
| Nginx App | http://localhost:80 | - |

> **PENTING:** Ganti semua password di `.env` sebelum deploy ke server production!
