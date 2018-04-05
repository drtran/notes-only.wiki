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

## Import and deploy an image from Docker's Hub:
The imported image is a Java monolithic web application that was developed using JHIPSTER Scaffolding framework. It requires a backend database server. I chose MySQL database server. It requires a preexistent database named PatientPortal. The following steps show how to create an instance of MySQL on an Openshift cluster:

### MySQL Instance 

```
oc new-app -e MYSQL_USER=user -e MYSQL_PASSWORD=password -e MYSQL_ROOT_PASSWORD=password registry.access.redhat.com/openshift3/mysql-55-rhel7
oc expose mysql-55-rhel7
oc expose service mysql-55-rhel7
oc describe route mysql-55-rhel7
```

- Install MySQL workbench 6.3.
- Connect to MySQL database at 172.17.0.7 (obtain the IP via oc describe route mysql-55-rhel7)
- Create PatientPortal database:
  CREATE DATABASE PatientPortal

It is important to note that the IP address of the MySQL instance varies. 

### Import a Docker image & run a container on OpenShift

I then import the docker image and create a new application named patient portal:
```
oc login -u system:admin
oc import-image drtran/patientportal --from=drtran/patientportal --insecure --confirm=true --all=true
oc login -u developer -p developer
oc new-app -e MYSQL_HOST=172.17.0.7 -e MYSQL_ROOT_PSW=password  patientportal

oc logs -f patientportal-1-xpfrq
```
The output looks like this from the 'logs' command:
```
kiet@kiet-VirtualBox:~$ oc logs -f patientportal-1-xpfrq
The application will start in 0s...

        ██╗ ██╗   ██╗ ████████╗ ███████╗   ██████╗ ████████╗ ████████╗ ███████╗
        ██║ ██║   ██║ ╚══██╔══╝ ██╔═══██╗ ██╔════╝ ╚══██╔══╝ ██╔═════╝ ██╔═══██╗
        ██║ ████████║    ██║    ███████╔╝ ╚█████╗     ██║    ██████╗   ███████╔╝
  ██╗   ██║ ██╔═══██║    ██║    ██╔════╝   ╚═══██╗    ██║    ██╔═══╝   ██╔══██║
  ╚██████╔╝ ██║   ██║ ████████╗ ██║       ██████╔╝    ██║    ████████╗ ██║  ╚██╗
   ╚═════╝  ╚═╝   ╚═╝ ╚═══════╝ ╚═╝       ╚═════╝     ╚═╝    ╚═══════╝ ╚═╝   ╚═╝

:: JHipster 🤓  :: Running Spring Boot 1.5.10.RELEASE ::
:: http://www.jhipster.tech ::

2018-04-03 09:28:47.726  INFO 8 --- [           main] c.e.patientportal.PatientPortalApp       : Starting PatientPortalApp on patientportal-1-xpfrq with PID 8 (/app.war started by ? in /usr/src/patientportal)
2018-04-03 09:28:47.735  INFO 8 --- [           main] c.e.patientportal.PatientPortalApp       : The following profiles are active: prod
2018-04-03 09:28:52.257  INFO 8 --- [           main] c.e.patientportal.config.WebConfigurer   : Web application configuration, using profiles: prod
2018-04-03 09:28:52.266  INFO 8 --- [           main] c.e.patientportal.config.WebConfigurer   : Web application fully configured
2018-04-03 09:29:02.444  INFO 8 --- [           main] c.e.patientportal.PatientPortalApp       : Started PatientPortalApp in 15.986 seconds (JVM running for 16.707)
2018-04-03 09:29:02.444  INFO 8 --- [           main] c.e.patientportal.PatientPortalApp       : 
----------------------------------------------------------
	Application 'PatientPortal' is running! Access URLs:
	Local: 		http://localhost:8080
	External: 	http://172.17.0.8:8080
	Profile(s): 	[prod]
----------------------------------------------------------

```