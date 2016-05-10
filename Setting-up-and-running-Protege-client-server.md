Setting up, running and accessing a Protege server assumes that there is an installation of Protege (5-beta21 was the last tested distribution). The necessary tools are `git` to fetch the repositories, `Maven 3` to build the projects, and a `terminal` to execute the given commands. The basic steps to set up and run a Protege server are:

* Run `git clone https://github.com/protegeproject/metaproject metaproject`
* Go to metaproject folder and run `mvn install`
* Run `git clone https://github.com/protegeproject/protege-server protege-server`
* Go to protege-server folder and run `mvn install`
* Copy the resulting JAR `protege-server/target/protege-server.jar` to `Protege/plugins` folder
* Run `git clone https://github.com/protegeproject/protege-client protege-client`
* Go to protege-client folder and run `mvn package`
* Copy the resulting JAR `protege-client/target/protege-client.jar` to `Protege/plugins` folder
* Go to `protege-server/target/server-distribution/server` and execute: `./run.sh`
* Open Protege app