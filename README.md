# Monitoreo con Prometheus y Grafana

Práctica sencilla para monitorear métricas usando Docker, Prometheus, Grafana y Node Exporter.

## Tecnologías

- Docker
- Prometheus
- Grafana
- Node Exporter

## Ejecución

```bash
docker compose up -d
```

## Verificar contenedores:

```bash
docker ps
```

## Accesos

### Prometheus:

```bash
http://localhost:9090
```

### Grafana:

```bash
http://localhost:3000
```

### Usuario de Grafana:

```bash
admin
admin
```

## Evidencias

### Contenedores ejecutándose

![alt text](img/docker-ps.png)

### Targets en Prometheus

![alt text](img/prometheus-targets.png)

### Dashboard en Grafana

![alt text](img/grafana-dashboard.png)

## Resultado

Se configuró correctamente el monitoreo básico con Prometheus y Grafana usando Docker.
