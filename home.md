my raw note is located here: [raw note](https://github.com/drtran/devops-scripts/wiki/my-raw-notes)

# Scripts for openshift, docker, and jhipster.

## Pull and run mysql server:
The following command starts a docker container with mysql 5.7.20. 
```
sudo docker run --name patient-portal-app -e MYSQL_ROOT_PASSWORD=??? -d mysql:5.7.20
```
To find the ip address to get to the docker container I use 
I downloaded and installed MySQL Workbench software. I used this to create PatientPortal database for the PatientPortal web application.

I modified the application-prod.yml to use environment variables for database info:
```
export MYSQL_HOST=ip-address
```