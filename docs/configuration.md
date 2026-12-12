# Configuration

## Environment variables

| Variable | Default | Read by | Effect |
|---|---|---|---|
| `JENKINS_ADMIN_PASSWORD` | Unset | Startup script | Password for the `admin` and `saidsef` users. When it is unset, the script generates a password on every start and prints it in the log. |
| `JENKINS_HOSTNAME` | `jenkins.saidsef.co.uk` | Startup script | Sets the Jenkins URL to `https://<host>/` and the administrator e-mail address to `jenkins@<host>`. An empty value makes the script use the IP address of the container. |
| `PORT` | `8080` | Docker health check | Port that the health check requests. Jenkins listens on port 8080 whatever this value is. |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | Unset | Startup script | OTLP endpoint for the OpenTelemetry plugin. [OpenTelemetry](metrics.md#opentelemetry) describes the export. |
| `JAVA_OPTS` | Set in the Dockerfile | Base image entrypoint | JVM options for Jenkins. [JVM options](#jvm-options) lists what the image sets. |
| `JENKINS_JAVA_OPTS` | Unset | Base image entrypoint | Extra JVM options, which the entrypoint appends to `JAVA_OPTS`. |
| `BUILD_ID` | `0.0.0.0-boo!` | Nothing at runtime | Label from the `BUILD_ID` build argument. |
| `PROMETHEUS_JMX_JAR_VERSION` | Set in the Dockerfile | Image build | Release of the JMX exporter that the build downloads. |

Setting `JAVA_OPTS` replaces the options that the image sets, including the JMX exporter. Add JVM options through `JENKINS_JAVA_OPTS` instead.

To move Jenkins to another port, set `JENKINS_OPTS=--httpPort=<port>` and `PORT=<port>` together. Variables from the base image, such as `JENKINS_HOME`, `JENKINS_OPTS` and `JENKINS_SLAVE_AGENT_PORT`, keep the meaning and defaults that the [official image documentation](https://github.com/jenkinsci/docker/blob/master/README.md) gives them.

## Build arguments

| Argument | Default | Effect |
|---|---|---|
| `BUILD_ID` | `0.0.0.0-boo!` | Sets the `BUILD_ID` environment variable and writes the value to `/tmp/build_id.txt`. CI builds set it to `vYYYY.MM`. |

`PROMETHEUS_JMX_JAR_VERSION` is an environment variable, not a build argument. Change it in the Dockerfile.

## Ports

| Port | Protocol | Purpose |
|---|---|---|
| `8080` | HTTP | Jenkins web interface, REST API and [MCP endpoint](mcp-server.md) |
| `8081` | HTTP | [Prometheus JMX exporter](metrics.md#prometheus-jmx-exporter) |
| `50000` | TCP | Inbound agents. The startup script turns this listener off, although the base image exposes the port. |

## Volumes

Docker creates an anonymous volume for each path unless a named volume or bind mount covers it.

| Path | Declared by | Contents |
|---|---|---|
| `/var/jenkins_home` | Base image | Jenkins home, including configuration, plugins and users |
| `/var/jenkins_home/jobs` | Image | Job configuration and build history |
| `/var/jenkins_home/logs` | Image | Jenkins logs |
| `/var/jenkins_home/secrets` | Image | Encryption keys for stored credentials |
| `/var/jenkins_home/cache` | Image | Empty directory |
| `/var/jenkins_home/jenkins-jobs` | Image | Empty directory |

Jenkins runs as the `jenkins` user with UID 1000. A bind-mounted directory must be writable by that UID.

## JVM options

The Dockerfile sets `JAVA_OPTS` to these options:

- Load the Prometheus JMX exporter as a Java agent on port 8081.
- Turn off the setup wizard and anonymous usage statistics.
- Point the footer link at the maintainer's site.
- Size the heap and metaspace from the memory limit of the container.

The [Dockerfile](https://github.com/saidsef/alpine-jenkins-dockerfile/blob/main/Dockerfile) holds the exact values. The build also turns off the banner that offers plugin upgrades after an update.

## Plugins

[`files/plugins.txt`](https://github.com/saidsef/alpine-jenkins-dockerfile/blob/main/files/plugins.txt) lists plugins by name without versions. Each build installs the latest release of every plugin with its dependencies. To add a plugin, add its ID on a new line and rebuild the image.

## Startup script

[`groovy/custom.groovy`](https://github.com/saidsef/alpine-jenkins-dockerfile/blob/main/groovy/custom.groovy) runs from `init.groovy.d` on every start and applies these settings:

| Setting | Value |
|---|---|
| Jenkins URL | `https://<JENKINS_HOSTNAME>/` |
| Administrator e-mail address | `Mr Jenkins <jenkins@<JENKINS_HOSTNAME>>` |
| Security realm | Jenkins user database, with sign-up turned off |
| Users | `admin` and `saidsef`, with the same password |
| Authorisation | Matrix-based. `admin` and `saidsef` hold Overall/Administer, and anonymous users do not have any access. |
| CSRF protection | On, with proxy compatibility |
| Executors on the controller | 1 |
| Inbound TCP agent port | Off |
| Theme | Dark (System), with user themes allowed |
| Audit trail | Written to standard output with the prefix `audit` |
| OpenTelemetry endpoint | Value of `OTEL_EXPORTER_OTLP_ENDPOINT`, when set |
| Content Security Policy | Enforced |
| Reverse proxy check | Disabled |

A step that fails prints a line that starts with `-->` and ends with `failed` or `failed to disable`, followed by the exception. Jenkins carries on with the next step. [Login](installation.md#login) describes the password banner.

### Content Security Policy

The startup script turns on [Content Security Policy](https://www.jenkins.io/doc/book/security/csp/) enforcement on every start. Jenkins sends a `Content-Security-Policy` header, and browsers block any script or style that the policy does not allow. A plugin page that stops working under the policy works again once Jenkins sends the header as report-only:

```bash
docker run -p 8080:8080 -e JENKINS_JAVA_OPTS=-Djenkins.security.csp.CspHeader.headerName=Content-Security-Policy-Report-Only docker.io/saidsef/alpine-jenkins-dockerfile:latest
```

### Reverse proxy check

The startup script disables the reverse proxy check under **Manage Jenkins**. Jenkins serves the System page at both `/manage/configure` and `/configure`, and the check only passes from a page under `/manage`. Opening `/configure` shows a broken proxy warning even when the proxy forwards every request correctly. The [reverse proxy troubleshooting guide](https://www.jenkins.io/doc/book/system-administration/reverse-proxy-configuration-troubleshooting/) describes how to test a proxy by hand.
