# My notes:

```
sudo docker run --name patient-portal-app -e MYSQL_ROOT_PASSWORD=password -d mysql:5.7.20
./gradlew -Pprod <---- need the internet up and running to be successful
```

## Need to create PatientPortal database for this to work.

```
./gradlew -Pprod bootRepackage, then docker build manually.
./gradlew -Pprod buildDocker
sudo docker run -it patientporta:latest
```

## Modified application-prod.yml to use ${MYSQL_HOST} and ${MYSQL_ROOT_PSW} env vars.

```
./gradlew clean
./gradlew -Pprod
```

## verify it works.

```
./gradlew -Pprod bootRepackage
./gradlew -Pprod buildDocker
sudo docker run -it patientportal:latest --env MYSQL_HOST=172.17.0.2 --env MYSQL_ROOT_PSW=password
```

## pushing up the hub:

```
sudo docker login
sudo docker tag patientportal:latest drtran/patientportal:latest
sudo docker push drtran/patientportal:latest

minishift start --vm-driver virtualbox 
oc adm registry -- need to do this only once the pod will be running after initially created

oc login -u system:admin
oc import-image drtran/patientportal --from=drtran/patientportal --insecure --confirm=true --all=true
```

## make sure image is properly imported into the right project.

```
oc new-app -e MYSQL_USER=user -e MYSQL_PASSWORD=password -e MYSQL_ROOT_PASSWORD=password registry.access.redhat.com/openshift3/mysql-55-rhel7
oc expose service mysql-55-rhel7
```

## you need to create database PatientPortal

```
oc get pods --- show all pods
```

I use Mysql Workbench to login to openshift mysql pod by allowing port forwarding:
oc port-forward mysql-55-rhel7-xxxx 3306:3306 -- make sure to get the right pod name!

```
CREATE DATABASE PatientPortal
```

## I started a new mysql server with oc 

```
oc new-app -e MYSQL_HOST=172.7.0.5 -e MYSQL_ROOT_PSW=password patientportal
```


## Installing openshift on ubuntu:

```
cd
wget https://github.com/openshift/origin/releases/download/v1.5.1/openshift-origin-client-tools-v1.5.1-7b451fc-linux-64bit.tar.gz
tar -xvf openshift-origin-client-tools-v1.5.1-7b451fc-linux-64bit.tar.gz
mv openshift-origin-client-tools-v1.5.1-7b451fc-linux-64bit oc-tool

sudo vi /etc/docker/daemon.json:
{"insecure-registries" : ["172.30.0.0/16"]}
sudo systemctl restart docker
./oc cluster up --skip-registry-check=true

```

## ---------------------- THIS DID NOT WORK ---------------------------

```
output:
kiet@kiet-VirtualBox:~/oc-tool$ ./oc cluster up --skip-registry-check=true
-- Checking OpenShift client ... OK
-- Checking Docker client ... OK
-- Checking Docker version ... 
   WARNING: Cannot verify Docker version
-- Checking for existing OpenShift container ... OK
-- Checking for openshift/origin:v1.5.1 image ... OK
-- Checking for available ports ... 
   WARNING: Binding DNS on port 8053 instead of 53, which may not be resolvable from all clients.
-- Checking type of volume mount ... 
   Using nsenter mounter for OpenShift volumes
-- Creating host directories ... OK
-- Finding server IP ... 
   Using 10.0.2.15 as the server IP
-- Starting OpenShift container ... 
   Creating initial OpenShift configuration
   Starting OpenShift using container 'origin'
   Waiting for API server to start listening
   OpenShift server started
-- Adding default OAuthClient redirect URIs ... OK
-- Installing registry ... OK
-- Installing router ... OK
-- Importing image streams ... OK
-- Importing templates ... OK
-- Login to server ... OK
-- Creating initial project "myproject" ... OK
-- Removing temporary directory ... OK
-- Checking container networking ... OK
-- Server Information ... 
   OpenShift server started.
   The server is accessible via web console at:
       https://10.0.2.15:8443

   You are logged in as:
       User:     developer
       Password: developer

   To login as administrator:
       oc login -u system:admin

```

## Another try with the latest origin 3.9:


```
 ./oc cluster up --skip-registry-check=true
WARNING: Binding DNS on port 8053 instead of 53, which may not be resolvable from all clients.
Using Docker shared volumes for OpenShift volumes
Using 127.0.0.1 as the server IP
Starting OpenShift using openshift/origin:v3.9.0 ...
OpenShift server started.

The server is accessible via web console at:
    https://127.0.0.1:8443

You are logged in as:
    User:     developer
    Password: <any value>

To login as administrator:
    oc login -u system:admin

```



## Purge Maven Local Repo:
Javassist can cause problem --- mvn dependency:purge-local-repository
JHipster blank space can be solved by re-run the yo jhipster -- it is annoying.


## Tried again 4/1/2018:

## Modified /etc/docker/daemon.json file to include:

```
{"insecure-registries":[172.30.0.0/16"]}
```

added oc-tool folder into $PATH to .bashrc
added PROFILE to drtran to .bashrc
. .bashrc


## restart the oc cluster up:

```
oc cluster up --host-data-dir='/home/kiet/oc/profiles/$PROFILE/data' --host-config-dir='/home/kiet/oc/profiles/$PROFILE/config'

```

## TO REUSE EXISTING CONFIG: add --use-existing-config

```
oc cluster up --host-data-dir='/home/kiet/oc/profiles/$PROFILE/data' --host-config-dir='/home/kiet/oc/profiles/$PROFILE/config' --use-existing-config
```

### output

```
Pulling image openshift/origin:v3.9.0
Pulled 1/4 layers, 26% complete
Pulled 2/4 layers, 70% complete
Pulled 3/4 layers, 83% complete
Pulled 4/4 layers, 100% complete
Extracting
Image pull complete
WARNING: Binding DNS on port 8053 instead of 53, which may not be resolvable from all clients.
Using Docker shared volumes for OpenShift volumes
Using 127.0.0.1 as the server IP
Starting OpenShift using openshift/origin:v3.9.0 ...

OpenShift server started.

The server is accessible via web console at:
    https://127.0.0.1:8443

You are logged in as:
    User:     developer
    Password: <any value>

To login as administrator:
    oc login -u system:admin
```

## I installed kvm for ubuntu:
```
  wget https://github.com/dhiltgen/docker-machine-kvm/releases/download/v0.10.0/docker-machine-driver-kvm-ubuntu16.04
  sudo mv docker-machine-driver-kvm-ubuntu16.04 /usr/local/bin/.
  chmod +x /usr/local/bin/docker-machine-driver-kvm
  sudo mv docker-machine-driver-kvm-ubuntu16.04 /usr/local/bin/docker-machine-driver-kvm
```


# ********************* I finally got openshift to work on UBUNTU 16.04! *****************************

```
kiet@kiet-VirtualBox:~$ oc login -u developer -p developer
Login successful.

You have one project on this server: "myproject"

Using project "myproject".
kiet@kiet-VirtualBox:~$ oc project
Using project "myproject" on server "https://127.0.0.1:8443".
kiet@kiet-VirtualBox:~$ oc project myproject
Already on project "myproject" on server "https://127.0.0.1:8443".
kiet@kiet-VirtualBox:~$ oc new-app --name='cotd' --labels name='cotd' php~https://github.com/devops-with-openshift/cotd.git -e SELECTOR=cats
--> Found image ce2e30d (4 days old) in image stream "openshift/php" under tag "7.1" for "php"

    Apache 2.4 with PHP 7.1 
    ----------------------- 
    PHP 7.1 available as container is a base platform for building and running various PHP 7.1 applications and frameworks. PHP is an HTML-embedded scripting language. PHP attempts to make it easy for developers to write dynamically generated web pages. PHP also offers built-in database integration for several commercial and non-commercial database management systems, so writing a database-enabled webpage with PHP is fairly simple. The most common use of PHP coding is probably as a replacement for CGI scripts.

    Tags: builder, php, php71, rh-php71

    * A source build using source code from https://github.com/devops-with-openshift/cotd.git will be created
      * The resulting image will be pushed to image stream "cotd:latest"
      * Use 'start-build' to trigger a new build
    * This image will be deployed in deployment config "cotd"
    * Ports 8080/tcp, 8443/tcp will be load balanced by service "cotd"
      * Other containers can access this service through the hostname "cotd"

--> Creating resources with label name=cotd ...
    imagestream "cotd" created
    buildconfig "cotd" created
    deploymentconfig "cotd" created
    service "cotd" created
--> Success
    Build scheduled, use 'oc logs -f bc/cotd' to track its progress.
    Application is not exposed. You can expose services to the outside world by executing one or more of the commands below:
     'oc expose svc/cotd' 
    Run 'oc status' to view your app.
kiet@kiet-VirtualBox:~$ oc logs -f bc/cotd
Cloning "https://github.com/devops-with-openshift/cotd.git" ...
	Commit:	ad379c510fa62a5e333906669969a38b45710c83 (set default theme back to pets)
	Author:	eformat <eformat@gmail.com>
	Date:	Mon Feb 6 15:54:03 2017 +1000
---> Installing application source...
=> sourcing 20-copy-config.sh ...
---> 09:10:47     Processing additional arbitrary httpd configuration provided by s2i ...
=> sourcing 00-documentroot.conf ...
=> sourcing 50-mpm-tuning.conf ...
=> sourcing 40-ssl-certs.sh ...

Pushing image 172.30.1.1:5000/myproject/cotd:latest ...
Pushed 0/10 layers, 0% complete
Pushed 1/10 layers, 11% complete
Pushed 2/10 layers, 21% complete
Pushed 3/10 layers, 30% complete
Pushed 4/10 layers, 41% complete
Pushed 5/10 layers, 51% complete
Pushed 6/10 layers, 67% complete
Pushed 7/10 layers, 74% complete
Pushed 8/10 layers, 89% complete
Pushed 9/10 layers, 99% complete
Pushed 10/10 layers, 100% complete
Push successful
kiet@kiet-VirtualBox:~$ 

kiet@kiet-VirtualBox:~$ oc describe imagestream cotd
Name:			cotd
Namespace:		myproject
Created:		2 minutes ago
Labels:			app=cotd
			name=cotd
Annotations:		openshift.io/generated-by=OpenShiftNewApp
Docker Pull Spec:	172.30.1.1:5000/myproject/cotd
Image Lookup:		local=false
Unique Images:		1
Tags:			1

latest
  no spec tag

  * 172.30.1.1:5000/myproject/cotd@sha256:8b18649a28cbd186e0dc6e518c0ca285218095face00d008890a5906c286a723
      About a minute ago
kiet@kiet-VirtualBox:~$ oc expose service cotd
route "cotd" exposed
kiet@kiet-VirtualBox:~$ oc describe route cotd
Name:			cotd
Namespace:		myproject
Created:		9 seconds ago
Labels:			app=cotd
			name=cotd
Annotations:		openshift.io/host.generated=true
Requested Host:		cotd-myproject.127.0.0.1.nip.io
			  exposed on router router 9 seconds ago
Path:			<none>
TLS Termination:	<none>
Insecure Policy:	<none>
Endpoint Port:		8080-tcp

Service:	cotd
Weight:		100 (100%)
Endpoints:	172.17.0.2:8443, 172.17.0.2:8080


```

## Make another build for petclinic sample

```
kiet@kiet-VirtualBox:~$ oc new-build https://github.com/drtran/forked-spring-petclinic.git --name='petclinic' --image-stream='openshift/wildfly:10.1'
--> Found image fdd5894 (11 days old) in image stream "openshift/wildfly" under tag "10.1" for "openshift/wildfly:10.1"

    WildFly 10.1.0.Final 
    -------------------- 
    Platform for building and running JEE applications on WildFly 10.1.0.Final

    Tags: builder, wildfly, wildfly10

    * The source repository appears to match: jee
    * A source build using source code from https://github.com/drtran/forked-spring-petclinic.git will be created
      * The resulting image will be pushed to image stream "petclinic:latest"
      * Use 'start-build' to trigger a new build

--> Creating resources with label build=petclinic ...
    imagestream "petclinic" created
    buildconfig "petclinic" created
--> Success
    Build configuration "petclinic" created and build triggered.
    Run 'oc logs -f bc/petclinic' to stream the build progress.


kiet@kiet-VirtualBox:~$ oc new-app petclinic --name='petclinic' 
--> Found image eab3b0c (About a minute old) in image stream "myproject/petclinic" under tag "latest" for "petclinic"

    docker.io/myproject/petclinic-1:849132f8 
    ---------------------------------------- 
    Platform for building and running JEE applications on WildFly 10.1.0.Final

    Tags: builder, wildfly, wildfly10

    * This image will be deployed in deployment config "petclinic"
    * Port 8080/tcp will be load balanced by service "petclinic"
      * Other containers can access this service through the hostname "petclinic"

--> Creating resources ...
    deploymentconfig "petclinic" created
    service "petclinic" created
--> Success
    Application is not exposed. You can expose services to the outside world by executing one or more of the commands below:
     'oc expose svc/petclinic' 
    Run 'oc status' to view your app.
kiet@kiet-VirtualBox:~$ oc expose service petclinic
route "petclinic" exposed
kiet@kiet-VirtualBox:~$ oc describe route petclinic
Name:			petclinic
Namespace:		myproject
Created:		8 seconds ago
Labels:			app=petclinic
Annotations:		openshift.io/host.generated=true
Requested Host:		petclinic-myproject.127.0.0.1.nip.io
			  exposed on router router 7 seconds ago
Path:			<none>
TLS Termination:	<none>
Insecure Policy:	<none>
Endpoint Port:		8080-tcp

Service:	petclinic
Weight:		100 (100%)
Endpoints:	172.17.0.5:8080

```

## Importing docker image from docker hub: drtran/patientportal

```
kiet@kiet-VirtualBox:~$ oc login -u system:admin
Logged into "https://127.0.0.1:8443" as "system:admin" using existing credentials.

You have access to the following projects and can switch between them with 'oc project <projectname>':

    default
    kube-public
    kube-system
  * myproject
    openshift
    openshift-infra
    openshift-node
    openshift-web-console

Using project "myproject".
kiet@kiet-VirtualBox:~$ oc adm registry
--> Creating registry registry ...
    serviceaccount "registry" created
    error: clusterrolebindings "registry-registry-role" already exists
    deploymentconfig "docker-registry" created
    service "docker-registry" created
--> Failed
kiet@kiet-VirtualBox:~$ oc import-image^C
kiet@kiet-VirtualBox:~$ oc import-image drtran/patientportal --from=drtran/patientportal --insecure --confirm=true --all=true
The import completed successfully.

Name:			patientportal
Namespace:		myproject
Created:		Less than a second ago
Labels:			<none>
Annotations:		openshift.io/image.dockerRepositoryCheck=2018-04-01T09:55:05Z
Docker Pull Spec:	172.30.1.1:5000/myproject/patientportal
Image Lookup:		local=false
Unique Images:		1
Tags:			1

latest
  tagged from drtran/patientportal:latest
    will use insecure HTTPS or HTTP connections

  * drtran/patientportal@sha256:c4a9d3b519b27b89261788bceafe3235604b33445f38004badfa5130b580d38c
      Less than a second ago

Image Name:	patientportal:latest
Docker Image:	drtran/patientportal@sha256:c4a9d3b519b27b89261788bceafe3235604b33445f38004badfa5130b580d38c
Name:		sha256:c4a9d3b519b27b89261788bceafe3235604b33445f38004badfa5130b580d38c
Created:	Less than a second ago
Annotations:	image.openshift.io/dockerLayersOrder=ascending
Image Size:	99.68MB (first layer 2.066MB, last binary layer 43.15MB)
Image Created:	47 hours ago
Author:		<none>
Arch:		amd64
Command:	/bin/sh -c echo "The application will start in ${JHIPSTER_SLEEP}s..." &&     sleep ${JHIPSTER_SLEEP} &&     java ${JAVA_OPTS} -Djava.security.egd=file:/dev/./urandom -jar /app.war
Working Dir:	<none>
User:		<none>
Exposes Ports:	8080/tcp
Docker Labels:	<none>
Environment:	PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/lib/jvm/java-1.8-openjdk/jre/bin:/usr/lib/jvm/java-1.8-openjdk/bin
		LANG=C.UTF-8
		JAVA_HOME=/usr/lib/jvm/java-1.8-openjdk/jre
		JAVA_VERSION=8u151
		JAVA_ALPINE_VERSION=8.151.12-r0
		SPRING_OUTPUT_ANSI_ENABLED=ALWAYS
		JHIPSTER_SLEEP=0
		JAVA_OPTS=

kiet@kiet-VirtualBox:~$ oc new-app -e MYSQL_USER=user -e MYSQL_PASSWORD=password -e MYSQL_ROOT_PASSWORD=password registry.access.redhat.com/openshift3/mysql-55-rhel7
--> Found Docker image c7e7236 (14 months old) from registry.access.redhat.com for "registry.access.redhat.com/openshift3/mysql-55-rhel7"

    MySQL 5.5 
    --------- 
    MySQL is a multi-user, multi-threaded SQL database server

    Tags: database, mysql, mysql55

    * An image stream will be created as "mysql-55-rhel7:latest" that will track this image
    * This image will be deployed in deployment config "mysql-55-rhel7"
    * Port 3306/tcp will be load balanced by service "mysql-55-rhel7"
      * Other containers can access this service through the hostname "mysql-55-rhel7"
    * This image declares volumes and will default to use non-persistent, host-local storage.
      You can add persistent volumes later by running 'volume dc/mysql-55-rhel7 --add ...'

--> Creating resources ...
    imagestream "mysql-55-rhel7" created
    deploymentconfig "mysql-55-rhel7" created
    service "mysql-55-rhel7" created
--> Success
    Application is not exposed. You can expose services to the outside world by executing one or more of the commands below:
     'oc expose svc/mysql-55-rhel7' 
    Run 'oc status' to view your app.
kiet@kiet-VirtualBox:~$ oc get all -o name
deploymentconfigs/cotd
deploymentconfigs/docker-registry
deploymentconfigs/mysql-55-rhel7
deploymentconfigs/petclinic
buildconfigs/cotd
buildconfigs/petclinic
builds/cotd-1
builds/petclinic-1
imagestreams/cotd
imagestreams/mysql-55-rhel7
imagestreams/patientportal
imagestreams/petclinic
routes/cotd
routes/petclinic
pods/cotd-1-build
pods/cotd-1-c48nb
pods/docker-registry-1-brvd7
pods/mysql-55-rhel7-1-2vz5q
pods/mysql-55-rhel7-1-deploy
pods/petclinic-1-48qtn
pods/petclinic-1-build
replicationcontrollers/cotd-1
replicationcontrollers/docker-registry-1
replicationcontrollers/mysql-55-rhel7-1
replicationcontrollers/petclinic-1
services/cotd
services/docker-registry
services/mysql-55-rhel7
services/petclinic
kiet@kiet-VirtualBox:~$ oc expose mysql-55-rhel7
error: resource(s) were provided, but no name, label selector, or --all flag specified
See 'oc expose -h' for help and examples.
kiet@kiet-VirtualBox:~$ oc expose service mysql-55-rhel7
route "mysql-55-rhel7" exposed
kiet@kiet-VirtualBox:~$ oc describe route mysql-55-rhel7
Name:			mysql-55-rhel7
Namespace:		myproject
Created:		42 seconds ago
Labels:			app=mysql-55-rhel7
Annotations:		openshift.io/host.generated=true
Requested Host:		mysql-55-rhel7-myproject.127.0.0.1.nip.io
			  exposed on router router 42 seconds ago
Path:			<none>
TLS Termination:	<none>
Insecure Policy:	<none>
Endpoint Port:		3306-tcp

Service:	mysql-55-rhel7
Weight:		100 (100%)
Endpoints:	172.17.0.8:3306
kiet@kiet-VirtualBox:~$ 
```

### Login to mysql @ 172.17.0.8:3306 from mysql workbench software

- created a database: CREATE DATABASE PatientPortal

Start a new app as follows:
```
kiet@kiet-VirtualBox:~$ oc new-app -e MYSQL_HOST=172.7.0.5 -e MYSQL_ROOT_PSW=password patientportal
--> Found image c8eac70 (47 hours old) in image stream "myproject/patientportal" under tag "latest" for "patientportal"

    * This image will be deployed in deployment config "patientportal"
    * Port 8080/tcp will be load balanced by service "patientportal"
      * Other containers can access this service through the hostname "patientportal"
    * WARNING: Image "myproject/patientportal:latest" runs as the 'root' user which may not be permitted by your cluster administrator

--> Creating resources ...
    deploymentconfig "patientportal" created
    service "patientportal" created
--> Success
    Application is not exposed. You can expose services to the outside world by executing one or more of the commands below:
     'oc expose svc/patientportal' 
    Run 'oc status' to view your app.
kiet@kiet-VirtualBox:~$ oc expose service patientportal
route "patientportal" exposed
kiet@kiet-VirtualBox:~$ oc describe route patientportal
Name:			patientportal
Namespace:		myproject
Created:		22 seconds ago
Labels:			app=patientportal
Annotations:		openshift.io/host.generated=true
Requested Host:		patientportal-myproject.127.0.0.1.nip.io
			  exposed on router router 22 seconds ago
Path:			<none>
TLS Termination:	<none>
Insecure Policy:	<none>
Endpoint Port:		8080-tcp

Service:	patientportal
Weight:		100 (100%)
Endpoints:	<none>
kiet@kiet-VirtualBox:~$ 

```

## JHipster & Logfile.xml
I decided to use stdout for logging for now until I figure out how to get file permission to work under openshift/docker
```
  oc delete dc patientportal
  oc delete svc patientportal
  ./gradlew clean
  ./gradlew -Pprod
  ./gradlew -Pprod bootRepackage
  ./gradlew -Pprod buildDocker
  sudo docker tag patientportal:latest drtran/patientportal:latest
  sudo docker push drtran/patientportal:latest
  oc login -u system:admin
  oc import-image drtran/patientportal --from=drtran/patientportal --insecure --confirm=true --all=true
  oc login -u developer -p developer
  oc get all -o name | grep patient
  oc new-app -e MYSQL_HOST=172.17.0.8 -e MYSQL_ROOT_PSW=password  patientportal
  oc expose svc patientportal
  oc describe route patientportal


  Name:			patientportal
Namespace:		myproject
Created:		9 seconds ago
Labels:			app=patientportal
Annotations:		openshift.io/host.generated=true
Requested Host:		patientportal-myproject.127.0.0.1.nip.io
			  exposed on router router 9 seconds ago
Path:			<none>
TLS Termination:	<none>
Insecure Policy:	<none>
Endpoint Port:		8080-tcp

Service:	patientportal
Weight:		100 (100%)
Endpoints:	172.17.0.9:8080

 ```
