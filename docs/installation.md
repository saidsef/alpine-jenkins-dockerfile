# Installation

## Requirements

- Docker, to build or run the image.
- kubectl, to deploy the image to Kubernetes with Kustomize.

## Image build

```bash
git clone https://github.com/saidsef/alpine-jenkins-dockerfile.git
cd alpine-jenkins-dockerfile
docker build -t docker.io/saidsef/alpine-jenkins-dockerfile:latest .
```

The build installs every plugin in `files/plugins.txt`. [Build arguments](configuration.md#build-arguments) lists the options that `docker build` accepts. To use the published image instead, pull it:

```bash
docker pull docker.io/saidsef/alpine-jenkins-dockerfile:latest
```

## Docker

```bash
docker run -d --name jenkins -p 8080:8080 -p 8081:8081 \
  docker.io/saidsef/alpine-jenkins-dockerfile:latest
```

Jenkins serves its web interface on port 8080 and metrics on port 8081. Set `JENKINS_ADMIN_PASSWORD` to choose the administrator password. An environment file keeps the password out of shell history:

```bash
echo 'JENKINS_ADMIN_PASSWORD=<password>' > jenkins.env
docker run -d --name jenkins -p 8080:8080 -p 8081:8081 --env-file jenkins.env \
  docker.io/saidsef/alpine-jenkins-dockerfile:latest
```

### Run script

`scripts/run.sh` runs the image in the foreground with bind mounts. Jobs and secrets on those mounts survive a new container.

```bash
./scripts/run.sh [tag] [base-directory]
```

| Argument | Default | Purpose |
|---|---|---|
| `tag` | `latest` | Image tag to run |
| `base-directory` | Current directory | Directory under which the script creates `jenkins/` for the bind mounts |

The script names the image after the current directory. Run it from a clone named `alpine-jenkins-dockerfile`. It publishes port 8080 only, and it does not pass `JENKINS_ADMIN_PASSWORD`.

## Kubernetes

```bash
kubectl create namespace cicd
kubectl create secret generic jenkins-admin --namespace cicd \
  --from-literal=password='<password>'
kubectl apply --namespace cicd -k deployment/
```

The `jenkins-admin` Secret is optional. The StatefulSet reads its `password` key into `JENKINS_ADMIN_PASSWORD`. Without the Secret, the startup script generates a password. The manifests do not set a namespace. `--namespace` or the current kubectl context decides where they go.

| Kind | Name | Purpose |
|---|---|---|
| StatefulSet | `jenkins` | Runs one Jenkins controller pod, `jenkins-0` |
| Service | `jenkins` | Forwards port 80 to port 8080 on the controller |
| Ingress | `jenkins` | Routes the `jenkins` host through the `nginx` ingress class |
| ServiceAccount | `jenkins` | Runs the controller pod |
| Role and RoleBinding | `jenkins` | Lets the service account read Secrets, ConfigMaps and Pods in its namespace |

Kustomize copies the Ingress host into `JENKINS_HOSTNAME`, which sets the Jenkins URL. The base host is `jenkins`. [`deployment/preview/kustomization.yml`](https://github.com/saidsef/alpine-jenkins-dockerfile/blob/main/deployment/preview/kustomization.yml) shows an overlay that changes the host and the image tag.

The StatefulSet keeps jobs, builds and secrets in an `emptyDir` volume. Kubernetes deletes that volume with the pod. A replacement pod starts without them.

## Login

The startup script creates two local administrators, `admin` and `saidsef`, with the same password. It prints a banner in the container log on every start. Without `JENKINS_ADMIN_PASSWORD`, the banner contains the generated password:

```text
--> created local users 'admin' and 'saidsef' with generated password: <password>
--> generated because JENKINS_ADMIN_PASSWORD was unset - rotate it after first login
```

With `JENKINS_ADMIN_PASSWORD`, the banner names the variable instead:

```text
--> created local users 'admin' and 'saidsef' with the password from JENKINS_ADMIN_PASSWORD
```

Jenkins runs the startup script after it loads every plugin. The banner appears once that finishes. Read it from the log:

```bash
# Docker
docker logs jenkins 2>&1 | grep 'created local'

# Kubernetes
kubectl logs --namespace cicd jenkins-0 | grep 'created local'
kubectl port-forward --namespace cicd jenkins-0 8080:8080
```

`scripts/run.sh` prints the banner in its own terminal, because it runs the container in the foreground. Open `http://localhost:8080` and log in as `admin`.

The script sets the password again on every start. Without `JENKINS_ADMIN_PASSWORD`, each start generates a new password. A password changed in Jenkins lasts only until the next restart.
