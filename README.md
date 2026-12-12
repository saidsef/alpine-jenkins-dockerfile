# Jenkins Docker Container [![CI](https://github.com/saidsef/alpine-jenkins-dockerfile/actions/workflows/docker.yml/badge.svg)](https://github.com/saidsef/alpine-jenkins-dockerfile/actions/workflows/docker.yml) [![Tagging](https://github.com/saidsef/alpine-jenkins-dockerfile/actions/workflows/tagging.yml/badge.svg)](https://github.com/saidsef/alpine-jenkins-dockerfile/actions/workflows/tagging.yml) [![Release](https://github.com/saidsef/alpine-jenkins-dockerfile/actions/workflows/release.yml/badge.svg)](https://github.com/saidsef/alpine-jenkins-dockerfile/actions/workflows/release.yml)

The image runs a Jenkins controller on the official Jenkins Alpine image. It installs the plugins listed in [`files/plugins.txt`](files/plugins.txt), and a startup script configures users, security and integrations on every start. A Prometheus JMX exporter serves JVM and Jenkins metrics on port 8081.

## Quick start

Build the image and run it:

```bash
git clone https://github.com/saidsef/alpine-jenkins-dockerfile.git
cd alpine-jenkins-dockerfile
docker build -t docker.io/saidsef/alpine-jenkins-dockerfile:latest .
docker run -d --name jenkins -p 8080:8080 -p 8081:8081 docker.io/saidsef/alpine-jenkins-dockerfile:latest
```

To skip the build, run the same `docker run` command. Docker pulls the published image.

The startup script prints the administrator password in the log once Jenkins has loaded every plugin. Wait for the line, then stop following the log with Ctrl+C:

```bash
docker logs -f jenkins 2>&1 | grep 'created local'
```

```text
--> created local users 'admin' and 'saidsef' with generated password: <password>
```

Open [http://localhost:8080](http://localhost:8080) and log in as `admin` with that password. Every start generates a new password. To choose a password that lasts across restarts, replace the container with one that sets `JENKINS_ADMIN_PASSWORD`:

```bash
docker rm -f jenkins
docker run -d --name jenkins -p 8080:8080 -p 8081:8081 -e JENKINS_ADMIN_PASSWORD='<password>' docker.io/saidsef/alpine-jenkins-dockerfile:latest
```

## Documentation

The full documentation is published at [alpine-jenkins-dockerfile.readthedocs.io](https://alpine-jenkins-dockerfile.readthedocs.io/).

| Page | Covers |
|---|---|
| [Installation](docs/installation.md) | Building the image, running it with Docker or Kubernetes, and logging in |
| [Configuration](docs/configuration.md) | Environment variables, ports, volumes, plugins and the startup script |
| [Metrics and tracing](docs/metrics.md) | Prometheus JMX exporter and OpenTelemetry |
| [MCP server](docs/mcp-server.md) | Connecting an MCP client to Jenkins |
| [Troubleshooting](docs/troubleshooting.md) | Startup, login and browser problems |

## Contributing

Pull requests are welcome. [CONTRIBUTING.md](CONTRIBUTING.md) describes the process.

## Licence

The project is released under the [MIT License](LICENSE.md).
