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

# Installation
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

# Creating Applications with JHIPSTER

## Creating a Java `monolithic` web application with `jhipster`

kiet@kiet-VirtualBox:~/dev/java-code/toyota-kata$ yo jhipster

```
        ██╗ ██╗   ██╗ ████████╗ ███████╗   ██████╗ ████████╗ ████████╗ ███████╗
        ██║ ██║   ██║ ╚══██╔══╝ ██╔═══██╗ ██╔════╝ ╚══██╔══╝ ██╔═════╝ ██╔═══██╗
        ██║ ████████║    ██║    ███████╔╝ ╚█████╗     ██║    ██████╗   ███████╔╝
  ██╗   ██║ ██╔═══██║    ██║    ██╔════╝   ╚═══██╗    ██║    ██╔═══╝   ██╔══██║
  ╚██████╔╝ ██║   ██║ ████████╗ ██║       ██████╔╝    ██║    ████████╗ ██║  ╚██╗
   ╚═════╝  ╚═╝   ╚═╝ ╚═══════╝ ╚═╝       ╚═════╝     ╚═╝    ╚═══════╝ ╚═╝   ╚═╝

                            http://www.jhipster.tech

Welcome to the JHipster Generator v4.14.1
 _______________________________________________________________________________________________________________

  If you find JHipster useful consider supporting our collective https://opencollective.com/generator-jhipster
  Documentation for creating an application: http://www.jhipster.tech/creating-an-app/
 _______________________________________________________________________________________________________________

Application files will be generated in folder: /home/kiet/dev/java-code/toyota-kata
? May JHipster anonymously report usage statistics to improve the tool over time? No
? Which *type* of application would you like to create? Monolithic application (recommended for simple projects)
? What is the base name of your application? ToyotaKata
? What is your default Java package name? com.drkiettran.toyotakata
? Do you want to use the JHipster Registry to configure, monitor and scale your application? No
? Which *type* of authentication would you like to use? HTTP Session Authentication (stateful, default Spring Security mechanism)
? Which *type* of database would you like to use? SQL (H2, MySQL, MariaDB, PostgreSQL, Oracle, MSSQL)
? Which *production* database would you like to use? MySQL
? Which *development* database would you like to use? H2 with disk-based persistence
? Do you want to use the Spring cache abstraction? No (when using an SQL database, this will also disable the Hibernate L2 cache)
? Would you like to use Maven or Gradle for building the backend? Gradle
? Which other technologies would you like to use? 
? Which *Framework* would you like to use for the client? Angular 5
? Would you like to enable *SASS* support using the LibSass stylesheet preprocessor? No
? Would you like to enable internationalization support? No
? Besides JUnit and Karma, which testing frameworks would you like to use? Gatling, Cucumber, Protractor
? Would you like to install other generators from the JHipster Marketplace? No

```

## Run as test (by default):

```
./gradlew
```

## Run as production using `-Pprod'
I chose MySQL as my database. I have my local database running as a container/pod under openshift. You can check it out here: [https://github.com/drtran/devops-scripts/wiki/redhat-openshift-notes](https://github.com/drtran/devops-scripts/wiki/redhat-openshift-notes). I modified the application configuration file at `src/main/resources/config/application-prod.yml` with the following environment variables: `MYSQL_HOST`, `MYSQL_PORT`, `MYSQL_USER`, and `MYSQL_PASSWORD`.

```
spring:
    devtools:
        restart:
            enabled: false
        livereload:
            enabled: false
    datasource:
        type: com.zaxxer.hikari.HikariDataSource
        url: jdbc:mysql://${MYSQL_HOST}:${MYSQL_PORT}/ToyotaKata?useUnicode=true&characterEncoding=utf8&useSSL=false
        username: ${MYSQL_USER}
        password: ${MYSQL_PASSWORD}
        hikari:
            data-source-properties:
                cachePrepStmts: true
                prepStmtCacheSize: 250
                prepStmtCacheSqlLimit: 2048
                useServerPrepStmts: true
```

I exports these environment variables as follows:

```
export MYSQL_HOST=172.17.0.7
export MYSQL_PORT=3306
export MYSQL_USER=root
export MYSQL_PASSWORD=password
```

`NOTE`: I ran into problem of running as -Pprod. I checked on the Internet for a solution and found that if I were to remove the `bin` folder under my project, the compilation error would go away. It is a bug somewhere. Any way, make sure you have no `bin` or `etc` folder under your project.

```
./gradlew -Pprod
```

A successful run should have the following console output:

```
> Task :compileJava 
Note: Hibernate JPA 2 Static-Metamodel Generator 5.2.12.Final

> Task :bootRun 

        ██╗ ██╗   ██╗ ████████╗ ███████╗   ██████╗ ████████╗ ████████╗ ███████╗
        ██║ ██║   ██║ ╚══██╔══╝ ██╔═══██╗ ██╔════╝ ╚══██╔══╝ ██╔═════╝ ██╔═══██╗
        ██║ ████████║    ██║    ███████╔╝ ╚█████╗     ██║    ██████╗   ███████╔╝
  ██╗   ██║ ██╔═══██║    ██║    ██╔════╝   ╚═══██╗    ██║    ██╔═══╝   ██╔══██║
  ╚██████╔╝ ██║   ██║ ████████╗ ██║       ██████╔╝    ██║    ████████╗ ██║  ╚██╗
   ╚═════╝  ╚═╝   ╚═╝ ╚═══════╝ ╚═╝       ╚═════╝     ╚═╝    ╚═══════╝ ╚═╝   ╚═╝

:: JHipster 🤓  :: Running Spring Boot 1.5.10.RELEASE ::
:: http://www.jhipster.tech ::

2018-04-05 05:57:23.340  INFO 19121 --- [           main] com.drkiettran.toyotakata.ToyotaKataApp  : Starting ToyotaKataApp on kiet-VirtualBox with PID 19121 (/home/kiet/dev/java-code/toyota-kata/build/classes/java/main started by kiet in /home/kiet/dev/java-code/toyota-kata)
2018-04-05 05:57:23.344  INFO 19121 --- [           main] com.drkiettran.toyotakata.ToyotaKataApp  : The following profiles are active: prod
2018-04-05 05:57:28.144  INFO 19121 --- [           main] c.d.toyotakata.config.WebConfigurer      : Web application configuration, using profiles: prod
2018-04-05 05:57:28.156  INFO 19121 --- [           main] c.d.toyotakata.config.WebConfigurer      : Web application fully configured
2018-04-05 05:57:34.164  WARN 19121 --- [           main] i.g.j.c.liquibase.AsyncSpringLiquibase   : Warning, Liquibase took more than 5 seconds to start up!
2018-04-05 05:57:41.524  INFO 19121 --- [           main] com.drkiettran.toyotakata.ToyotaKataApp  : Started ToyotaKataApp in 19.551 seconds (JVM running for 20.496)
2018-04-05 05:57:41.524  INFO 19121 --- [           main] com.drkiettran.toyotakata.ToyotaKataApp  : 
----------------------------------------------------------
        Application 'ToyotaKata' is running! Access URLs:
        Local:          http://localhost:8080
        External:       http://127.0.1.1:8080
        Profile(s):     [prod]
----------------------------------------------------------
2018-04-05 05:58:32.215  WARN 19121 --- [ XNIO-2 task-10] o.z.p.spring.web.advice.AdviceTrait      : Unauthorized: Full authentication is required to access this resource
<============-> 92% EXECUTING [3m 59s]
> :bootRun
```
