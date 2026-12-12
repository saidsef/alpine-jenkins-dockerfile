# Alpine Jenkins

The image runs a Jenkins controller on the official Jenkins Alpine image. It installs the plugins listed in [`files/plugins.txt`](https://github.com/saidsef/alpine-jenkins-dockerfile/blob/main/files/plugins.txt), and a startup script configures users, security and integrations on every start. A Prometheus JMX exporter serves JVM and Jenkins metrics on a second port.

CI publishes the image to Docker Hub as `docker.io/saidsef/alpine-jenkins-dockerfile`. The `latest` tag follows the `main` branch, and a `vYYYY.MM` tag names the month of each build.

| Page | Covers |
|---|---|
| [Installation](installation.md) | Building the image, running it with Docker or Kubernetes, and logging in |
| [Configuration](configuration.md) | Environment variables, ports, volumes, plugins and the startup script |
| [Metrics and tracing](metrics.md) | Prometheus JMX exporter and OpenTelemetry |
| [MCP server](mcp-server.md) | Connecting an MCP client to Jenkins |
| [Troubleshooting](troubleshooting.md) | Startup, login and browser problems |

## Further reading

- [Official Jenkins image](https://github.com/jenkinsci/docker/blob/master/README.md)
- [Job DSL API](https://jenkinsci.github.io/job-dsl-plugin/)
- [Example pipelines](https://github.com/jenkinsci/pipeline-examples)
