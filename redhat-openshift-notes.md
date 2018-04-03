# Redhat Openshift Installation on Ubuntu 16.04
It seems that the only thing openshift requires prior to installation is docker & kvm driver. I prepared them as follows:

## Preparation
### Docker
* Required docker - visit my notes on docker [here](https://github.com/drtran/devops-scripts/wiki/on-docker-containers).
* Add the following text to /etc/docker/daemon.json (create if not exist):
```
{"insecure-registries":["172.30.0.0/16"]}
```
I restart the docker daemon with:
```
sudo systemctl stop docker
sudo systemctl start docker
```
or simply one command like this:
```
sudo systemctl restart docker
```
and make sure the docker daemon runs correctly with this command:
```
sudo systemctl status docker
```
### Installing KVM
I followed instruction from ubuntu website [here](https://help.ubuntu.com/community/KVM/Installation) and from Daniel Hiltgen [here](https://github.com/dhiltgen/docker-machine-kvm/releases) (with some modification) to prepare & install KVM for ubuntu 16.04:
```
sudo apt-get install qemu-kvm libvirt-bin ubuntu-vm-builder bridge-utils
sudo gpasswd -a $(whoami) libvirtd
newgrp libvirtd
wget https://github.com/dhiltgen/docker-machine-kvm/releases/download/v0.10.0/docker-machine-driver-kvm-ubuntu16.04
chmod +x docker-machine-driver-kvm-ubuntu16.04
sudo mv docker-machine-driver-kvm-ubuntu16.04 /usr/local/bin/docker-machine-driver-kvm
```
## Installing OpenShift Client (oc)
* Download OC [here](https://github.com/openshift/origin/releases/download/v3.9.0/openshift-origin-client-tools-v3.9.0-191fece-linux-64bit.tar.gz)
```
wget https://github.com/openshift/origin/releases/download/v3.9.0/openshift-origin-client-tools-v3.9.0-191fece-linux-64bit.tar.gz
tar xvf openshift-origin-client-tools-v3.9.0-191fece-linux-64bit.tar.gz
mv openshift-origin-client-tools-v3.9.0-191fece-linux-64bit ~/oc-tool
```
I edit and source (.) my .bashrc to include the following lines:
```
export PATH=~/oc-tools:$PATH
export PROFILE=drtran
```
then for one time:
```
. .bashrc
```
Redhat Openshift client - oc - is now ready for use. I started up an openshift cluster as follows:
```
cd oc-tool
sudo ./oc cluster up --host-data-dir='/home/kiet/oc/profiles/drtran/data' --host-config-dir='/home/oc/profiles/drtran/config'
cd
sudo chown -R kiet:kiet /home/kiet/.kube
```
The console url is given when the after a successfully start up. Mine is https://127.0.0.1:8443

That's it. To shutdown the cluster I use this command:
```
cd oc-tool
sudo ./oc cluster down
```
## Deploy a simple php sample app:
This sample is from the DevOps for Openshift book:

```
oc new-app --name='cotd' --labels name='cotd' php~http://github.com/devops-with-openshift/cotd.git -e SELECTOR=cats
oc expose service cotd
oc describe route cotd
```
I use describe route to get the url for the newly deployed app from a browser.


## Build and deploy a sample code from spring framework:
```
oc new-build https://github.com/drtran/forked-spring-petclinic.git --name=petclinic-latest --image-stream=openshift/wildfly:10.1
oc logs -f bc/petclinic-latest
oc new-app petclinic-latest:latest --name=petclinic-latest
oc expose svc petclinic-latest
oc describe route petclinic-latest
```
Visit the website via one of these URLs: 
``` http://petclinic-latest-myproject.127.0.0.1.nip.io/petclinic/ ```
or 
``` http://172.17.0.5:8080/petclinic/.```