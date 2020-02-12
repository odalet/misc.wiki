# Ops - Docker

## Docker For Windows

* Running Linux and Windows containers SxS: <https://devblogs.microsoft.com/premier-developer/running-docker-windows-and-linux-containers-simultaneously/>
* *OW
  * LCOW vs Moby: <https://docs.microsoft.com/en-us/virtualization/windowscontainers/deploy-containers/linux-containers>
  * WCOW: <https://docs.microsoft.com/en-us/virtualization/windowscontainers/quick-start/quick-start-windows-10>
  * LCOW Epic on moby project: <https://containerjournal.com/2016/10/28/linux-vs-windows-containers-whats-difference/>
* Kube
  * Kubernetes on Windows options (minikube vs docker for windows' kub): <https://learnk8s.io/blog/installing-docker-and-kubernetes-on-windows/>
  * Docker for Windows doc: <https://docs.docker.com/docker-for-windows/kubernetes/>
  * Deploy Kubernetes Web UI (Dashboard) on Docker for Windows: <https://www.ntweekly.com/2018/05/25/deploy-kubernetes-web-ui-dashboard-docker-windows/>
    * use <https://raw.githubusercontent.com/kubernetes/dashboard/master/aio/deploy/recommended/kubernetes-dashboard.yaml> instead of <https://raw.githubusercontent.com/kubernetes/dashboard/master/src/deploy/recommended/kubernetes-dashboard.yaml> for the `kubectl create -f` command.
    * modify the yml and add `- --enable-skip-login` near the comment in `kubernetes-dashboard` container specification (this has the **skip** button appear in the login page).
    * in order to modify the service config, use `kubectl apply -f kubernetes-dashboard.yaml`.

### Example Docker-deployed projects

* Onedev: <https://code.onedev.io/projects/onedev-manual/blob>
* OPNFV Barometer Docker Install Guide: <https://opnfv-barometer.readthedocs.io/en/latest/release/userguide/installguide.docker.html>

### Docker for CI/CD

* Docker.DotNet: <https://github.com/Microsoft/Docker.DotNet>
* A way to use Docker for integration tests: <https://jeremydmiller.com/2018/08/27/a-way-to-use-docker-for-integration-tests/>

## Packer

Made by [HashiCorp](https://www.packer.io/intro/index.html):

* Docker Packer: <https://packer.io/docs/builders/docker.html>
* Docker Post-Processor: <https://packer.io/docs/post-processors/docker-save.html>...
