# Experiment notes
This document contains notes and thought on my work with Fedora OS.
It is updated regularly and can be rambling along ... no specific format
or guideline to follow.

# History
## April 20 2018:
### Installing Docker:
Use this website `https://developer.fedoraproject.org/tools/docker/docker-installation.html`

```
sudo dnf install docker
sudo systemctl start docker
sudo docker run hello-world (testing it out)
```
Optionally, you can create a docker group and add you as a user:

```
sudo groupadd docker && sudo gpasswd -a ${USER} docker && sudo systemctl restart docker
newgrp docker
```

### Installing Openshift
Use this website `https://developer.fedoraproject.org/deployment/openshift/about.html`

```
sudo dnf install origin-clients docker
oc cluster up
```
if experimenting an error:
```
 Checking Docker daemon configuration ... FAIL
   Error: did not detect an --insecure-registry argument on the Docker daemon
   Solution:

     Ensure that the Docker daemon is running with the following argument:
        --insecure-registry 172.30.0.0/16
```
Then edit this file: `/etc/containers/registries.conf` with the following content:
```
[registries.insecure]
registries = ['172.30.0.0/16']
```
and restart Docker with: ` sudo systemctl restart docker `

Then retry the command: `oc cluster up` 

### Installing go:
Use this website: `https://developer.fedoraproject.org/tech/languages/go/go-installation.html`
```
sudo dnf install golang
mkdir -p $HOME/go
echo 'export GOPATH=$HOME/go' >> $HOME/.bashrc
echo 'export GOBIN=$GOPATH/bin' >> $HOME/.bashrc
echo 'export PATH=$PATH:$GOBIN' >> $HOME/.bashrc
source $HOME/.bashrc
```
I followed a recommended approach of programming in Go in that source code is @ `$GOPATH/src`

# Experiments
None