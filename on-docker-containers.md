# Install docker on ubuntu 16.04
I followed the direction from this website: https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-16-04. The activity can be summarized as follows:
```

```
# Make a docker image from jhipster project:
The following activities are for packaging and making a docker image for a JHipster Monolithic Java Web Application project
```
Modified application-prod.yml to use ${MYSQL_HOST} and ${MYSQL_ROOT_PSW} env vars.
./gradlew clean
./gradlew -Pprod
verify it works.
./gradlew -Pprod bootRepackage
./gradlew -Pprod buildDocker
sudo docker run -it patientportal:latest --env MYSQL_HOST=172.17.0.2 --env MYSQL_ROOT_PSW=password
```
# Push an image to hub.docker.io website
You need to sign up for an account on docker's hub.
You can then push your docker image there (think of it like the github but for image binary)

```
sudo docker login
sudo docker tag patientportal:latest drtran/patientportal:latest
sudo docker push drtran/patientportal:latest
```
