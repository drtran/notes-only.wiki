# Introduction
I started to learn more about JHIPSTER Scaffolding framework so that I can develop, test and deploy both `monolithic` and `microservice` applications quicker. At least, that is the promise. I am going to learn and do JHIPSTER using Ubuntu 16.04 Desktop VM running on my Windows 10 with Oracle VirtualBox 5.x.

I am going to need the following software and tools:
- Language: `Java JDK 1.8`
- Build Tool: `Gradle 4.x`
- Source Code Control Tool: `git` (Ubuntu comes with `git version 2.7.4`)
- Integrated Development Environment (IDE): `Eclipse version Oxygen`
- Package Manager: `Node.js version 6.x LTS`
- Package Manager: `Yarn version 0.27`
- Additional installation of `yeoman` and `jhipster generator`

## Installing `Java JDK 1.8`
I use the following site to install ORACLE JDK 8: [https://www.digitalocean.com/community/tutorials/how-to-install-java-with-apt-get-on-ubuntu-16-04](https://www.digitalocean.com/community/tutorials/how-to-install-java-with-apt-get-on-ubuntu-16-04).

```
sudo add-apt-repository ppa:webupd8team/java
sudo apt-get update
sudo apt-get install oracle-java8-installer
java -version
ls /usr/lib/jvm/java-8-oracle/
java -version
   java version "1.8.0_161"
   Java(TM) SE Runtime Environment (build 1.8.0_161-b12)
   Java HotSpot(TM) 64-Bit Server VM (build 25.161-b12, mixed mode)
```

After a successful installation using above steps, a version of Oracle JDK 8 will be stored here `/usr/lib/jvm/java-8-oracle/`

## Installing `Gradle 4.6`
I installed this manully by following the instruction from this website: [https://gradle.org/install/](https://gradle.org/install/)

```
sudo mkdir /opt/gradle
sudo mv gradle-4.6 /opt/gradle/.
vi .bashrc (add export PATH=$PATH:/opt/gradle/gradle-4.6/bin)
. .bashrc
gradle -version

  ------------------------------------------------------------
  Gradle 4.6
  ------------------------------------------------------------
  
  Build time:   2018-02-28 13:36:36 UTC
  Revision:     8fa6ce7945b640e6168488e4417f9bb96e4ab46c
  
  Groovy:       2.4.12
  Ant:          Apache Ant(TM) version 1.9.9 compiled on February 2 2017
  JVM:          1.8.0_161 (Oracle Corporation 25.161-b12)
  OS:           Linux 4.13.0-36-generic amd64

```
## Installing `Eclipse IDE Oxygen`.
I manually downloaded the software from http://www.eclipse.org. I then placed the folder under my `~/dev/bin` folder. I then run Eclipse from the downloaded folder. It is a straightforward process.

I chose `package` download for `64-bit Linux`

## Installing `node.js 8.x LTS`
I used this website for installing `node.js 8.x LTS`: [https://www.digitalocean.com/community/tutorials/how-to-install-node-js-on-ubuntu-16-04](https://www.digitalocean.com/community/tutorials/how-to-install-node-js-on-ubuntu-16-04). I chose installation using a PPA option.

```
cd ~
curl -sL https://deb.nodesource.com/setup_8.x -o nodesource_setup.sh
sudo bash nodesource_setup.sh
sudo apt-get install nodejs
nodejs -v
  v8.11.1
```
## Installing `Yarn 1.5.1`:
I used this website: https://yarnpkg.com/lang/en/docs/install/

```
curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -
echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list
sudo apt-get update && sudo apt-get install yarn
yarn -v
  1.5.1
nodejs -v
  8.11.1
npm -v
  5.6.0
```
## Additional installation of `yeoman` and `jhipster generator`

```
yarn global add yo
sudo npm install --global yo
npm install generator-jhipster
yarn global add generator-jhipster
```
Start using JHipster by issuing command `yo jhipster`. Answer the questions to build your application.
