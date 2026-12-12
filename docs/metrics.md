# Metrics and tracing

## Prometheus JMX exporter

The image loads the [Prometheus JMX exporter](https://github.com/prometheus/jmx_exporter) as a Java agent. The agent serves JVM and Jenkins MBeans as Prometheus metrics on port 8081, at `/metrics`. [`files/prometheus-jmx-config.yaml`](https://github.com/saidsef/alpine-jenkins-dockerfile/blob/main/files/prometheus-jmx-config.yaml) exports every MBean and keeps the original case of metric and label names.

```bash
docker run -d --name jenkins -p 8080:8080 -p 8081:8081 docker.io/saidsef/alpine-jenkins-dockerfile:latest
curl http://localhost:8081/metrics
```

`scripts/run.sh` publishes port 8080 only. Use `docker run` with `-p 8081:8081` to reach the exporter from the host.

On Kubernetes, the StatefulSet names container port 8081 `prometheus` and annotates the pod with `prometheus.io/scrape: "true"` and `prometheus.io/port: "8081"`. A Prometheus server that discovers targets from these annotations scrapes the pod without further configuration. The `jenkins` Service does not expose port 8081.

## OpenTelemetry

The [OpenTelemetry](https://plugins.jenkins.io/opentelemetry/) plugin sends build traces, Jenkins metrics and the Jenkins system log to an OTLP endpoint. Pipeline build logs stay in Jenkins. The startup script copies `OTEL_EXPORTER_OTLP_ENDPOINT` into the plugin configuration on every start. The OpenTelemetry SDK reads the other `OTEL_*` variables, such as `OTEL_METRIC_EXPORT_INTERVAL`, from the container environment. Without the endpoint variable, the plugin does not export anything until an administrator sets an endpoint under **Manage Jenkins** and **System**.

```bash
docker run -p 8080:8080 -e OTEL_EXPORTER_OTLP_ENDPOINT=http://otel-collector:4317 docker.io/saidsef/alpine-jenkins-dockerfile:latest
```
