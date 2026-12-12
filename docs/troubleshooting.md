# Troubleshooting

## Jenkins does not answer on port 8080

Check that the container is running and read its log:

```bash
docker ps --filter ancestor=docker.io/saidsef/alpine-jenkins-dockerfile:latest
docker logs <container>
```

Docker reports the container as `starting` until the first health check passes, and as `healthy` once `/login` answers:

```bash
docker inspect --format '{{.State.Health.Status}}' <container>
```

On Kubernetes, `kubectl describe pod jenkins-0` shows whether the pod is waiting for resources or failing its startup probe. [`deployment/base/jenkins.yml`](https://github.com/saidsef/alpine-jenkins-dockerfile/blob/main/deployment/base/jenkins.yml) sets the resource requests and probe timings.

## Slow startup

Jenkins loads every plugin in `files/plugins.txt` before it serves the login page. The first start on a small machine takes longest. The password banner appears once the startup script has run, and [Login](installation.md#login) shows how to find it.

## Failed login

- Without `JENKINS_ADMIN_PASSWORD`, every start generates a new password. Use the password from the most recent banner in the log.
- The startup script resets the password on every start. A password changed in Jenkins lasts only until the next restart.
- On Kubernetes, the Secret must be named `jenkins-admin`, hold the key `password` and exist in the StatefulSet's namespace. The pod reads it at start, and `kubectl delete pod jenkins-0` restarts the pod with a new value.

## Startup script errors

Each step of the startup script that fails prints a line that starts with `-->` and contains `failed`, followed by the exception:

```bash
docker logs <container> 2>&1 | grep -A1 -- '--> .*failed'
```

## Plugin pages that do not load

The startup script enforces Content Security Policy. A browser blocks any script or style that the policy does not allow, and the browser console names the blocked resource. [Content Security Policy](configuration.md#content-security-policy) shows how to switch the header to report-only.

## Links to the wrong host

The startup script sets the Jenkins URL from `JENKINS_HOSTNAME`. Jenkins uses that URL for absolute links, such as those in e-mails. Set the variable to the host that users reach Jenkins on. On Kubernetes, Kustomize copies the Ingress host into the variable, and [Kubernetes](installation.md#kubernetes) describes how to change it.
