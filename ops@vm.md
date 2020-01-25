# Ops - VM

## Grafana / Influxdb deployment

* OPNFV Barometer deployment: <https://opnfv-barometer.readthedocs.io/en/latest/release/userguide/installguide.docker.html>
* Grafana, InfluxDB and Telegraf deployment automation with Ansible: <https://github.com/paralect/deploy-grafana>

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

### Docker for CI/CD

* Docker.DotNet: <https://github.com/Microsoft/Docker.DotNet>
* A way to use Docker for integration tests: <https://jeremydmiller.com/2018/08/27/a-way-to-use-docker-for-integration-tests/>

## Packer

Made by [HashiCorp](https://www.packer.io/intro/index.html):

* [Builders](https://www.packer.io/docs/builders/index.html)
  * Docker
  * File
  * HyperV (from ISO or VMCX)
  * QEmu
  * VirtualBox (from ISO or OVF)
  * VMWare (from ISO or VMX) 
* [Provisioners](https://www.packer.io/docs/provisioners/index.html):
  * File
  * PowerShell
  * Shell
  * Windows Shell
  * Windows Restart
* [Post-Processors](https://www.packer.io/docs/post-processors/index.html)
  * Compress: _.zip, .tar, .gz, .tar.gz, .lz4 and .tar.lz4_
  * Docker...
  * Manifest
  * Shell
  * *Vagrant*: makes a _box_ that can target: AWS, Azure, DigitalOcean, *Hyper-V*, LXC, Parallels, QEMU, *VirtualBox* , *VMware* , *Docker*

Links:

* Use Packer to create an ISO for a physical server: <https://groups.google.com/forum/#!topic/packer-tool/v5U2spAQjQc> (last link broken)
* Example Packer scripts here: <https://github.com/Microsoft/azure-pipelines-image-generation> - these are the images used by MS in Azure DevOps' Pipelines (aka VSTS)
  * Windows Server 2012 R2 or 2016 or Windows 1803 + VS 2015 / 2017 (Enterprise Editions)
  * Linux: Ubuntu 1604

## AppRolla

Deployment Framework in PS inspired by Capistrano (made by AppVeyor): <https://github.com/appveyor/AppRolla>