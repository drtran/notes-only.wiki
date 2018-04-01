# My notes:

sudo docker run --name patient-portal-app -e MYSQL_ROOT_PASSWORD=password -d mysql:5.7.20

./gradlew -Pprod <---- need the internet up and running to be successful

	Need to create PatientPortal database for this to work.

./gradlew -Pprod bootRepackage, then docker build manually.
./gradlew -Pprod buildDocker
sudo docker run -it patientporta:latest

- Modified application-prod.yml to use ${MYSQL_HOST} and ${MYSQL_ROOT_PSW} env vars.
- ./gradlew clean
- ./gradlew -Pprod
- verify it works.
- ./gradlew -Pprod bootRepackage
- ./gradlew -Pprod buildDocker
- sudo docker run -it patientportal:latest --env MYSQL_HOST=172.17.0.2 --env MYSQL_ROOT_PSW=password

### pushing up the hub:
sudo docker login
sudo docker tag patientportal:latest drtran/patientportal:latest
sudo docker push drtran/patientportal:latest

minishift start --vm-driver virtualbox 
oc adm registry -- need to do this only once the pod will be running after initially created

oc login -u system:admin
oc import-image drtran/patientportal --from=drtran/patientportal --insecure --confirm=true --all=true

make sure image is properly imported into the right project.

oc new-app -e MYSQL_USER=user -e MYSQL_PASSWORD=password -e MYSQL_ROOT_PASSWORD=password registry.access.redhat.com/openshift3/mysql-55-rhel7

oc expose mysql-55-rhel7

### you need to create database PatientPortal
oc get pods --- show all pods

I use Mysql Workbench to login to openshift mysql pod by allowing port forwarding:
oc port-forward mysql-55-rhel7-xxxx 3306:3306 -- make sure to get the right pod name!

CREATE DATABASE PatientPortal

### I start a new mysql server with oc 
oc new-app -e MYSQL_HOST=172.7.0.5 -e MYSQL_ROOT_PSW=password patientportal



### Installing openshift on ubuntu:
cd
wget https://github.com/openshift/origin/releases/download/v1.5.1/openshift-origin-client-tools-v1.5.1-7b451fc-linux-64bit.tar.gz
tar -xvf openshift-origin-client-tools-v1.5.1-7b451fc-linux-64bit.tar.gz
mv openshift-origin-client-tools-v1.5.1-7b451fc-linux-64bit oc-tool

sudo vi /etc/docker/daemon.json:
{"insecure-registries" : ["172.30.0.0/16"]}
sudo systemctl restart docker
./oc cluster up --skip-registry-check=true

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

Another try with the latest origin 3.9:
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



### Purge Maven Local Repo:
Javassist can cause problem --- mvn dependency:purge-local-repository

JHipster blank space can be solved by re-run the yo jhipster -- it is annoying.



### Tried again 4/1/2018:
- Modified /etc/docker/daemon.json file to include:
```
{"insecure-registries":[172.30.0.0/16"]}
```

added oc-tool folder into $PATH to .bashrc
added PROFILE to drtran to .bashrc
. .bashrc


- restart the oc cluster up:
```
oc cluster up --host-data-dir='/home/kiet/oc/profiles/$PROFILE/data' --host-config-dir='/home/kiet/oc/profiles/$PROFILE/config'

TO REUSE EXISTING CONFIG: add --use-existing-config
oc cluster up --host-data-dir='/home/kiet/oc/profiles/$PROFILE/data' --host-config-dir='/home/kiet/oc/profiles/$PROFILE/config' --use-existing-config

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

```

