# Observability Stack (Grafana + Prometheus + Loki + Promtail + Blackbox)

Este proyecto levanta **toda la observabilidad** en un solo lugar.
No necesitas Docker en tus otros repos. Solo aquí.

## 1) Requisitos
- Docker y Docker Compose instalados.
- Tu API FastAPI corriendo local en `http://localhost:8000` (ajusta en `prometheus/prometheus.yml`).
- Tu Dashboard Vue corriendo local en `http://localhost:5173` (ajusta en `prometheus/prometheus.yml`).
- (Opcional) MySQL local o externo accesible.

## 2) Variables
Puedes definir `GRAFANA_MYSQL_PASSWORD` y `MYSQL_HOST` al levantar:
```bash
export GRAFANA_MYSQL_PASSWORD=changeme
export MYSQL_HOST=mysql  # o IP/host real de tu DB
```

## 3) Levantar
```bash
docker compose up -d
```

## 4) Endpoints
- Grafana: http://localhost:3000 (admin / admin123)
- Prometheus: http://localhost:9090
- Loki: http://localhost:3100
- Blackbox: http://localhost:9115

## 5) Qué medirás
- **FastAPI**: expón `/metrics` con Prometheus client. Prometheus hará scrape.
- **Dashboard (Vue)**: disponibilidad/latencia vía Blackbox. (Opcional Faro Web SDK para UX).
- **Mobile (Ionic)**: envía eventos al backend; backend los expone en `/metrics`.

## 6) Usuarios MySQL
Crea un usuario de solo lectura para Grafana y otro para mysqld-exporter en tu MySQL real:
```sql
CREATE USER 'grafana_ro'@'%' IDENTIFIED BY 'changeme';
GRANT SELECT ON smart_technical.* TO 'grafana_ro'@'%';
FLUSH PRIVILEGES;

CREATE USER 'exporter'@'%' IDENTIFIED BY 'exporter_pass' WITH MAX_USER_CONNECTIONS 3;
GRANT PROCESS, REPLICATION CLIENT, SELECT ON *.* TO 'exporter'@'%';
FLUSH PRIVILEGES;
```

## 7) Ajustes
- Edita `prometheus/prometheus.yml`:
  - `fastapi` target → host:puerto real de tu API.
  - `blackbox_http_dash` → URL real del Dashboard.
- Si no usas el servicio `mysql` del compose, ignóralo y usa tu propio MySQL (cambia `MYSQL_HOST`).

## 8) Siguientes pasos
- Importa dashboards en Grafana (puedo darte JSONs listos).
- Agrega métricas en tu FastAPI y eventos móviles.
- (Opcional) Integra **Grafana Faro** en Vue para web vitals y errores JS.