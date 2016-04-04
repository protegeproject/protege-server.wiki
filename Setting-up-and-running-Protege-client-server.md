Setting up, running and accessing a Protege server assumes that there is an installation of Protege (5-beta21 was the last tested distribution). The basic steps to set up and run a Protege server are:

* git clone https://github.com/protegeproject/protege-client protege-client
* Go to protege-client folder and run `mvn install`
* Copy the resulting JAR `protege-client/target/protege-client.jar` to `Protege/plugins` folder
* git clone https://github.com/protegeproject/protege-server protege-server
* Go to protege-server folder and run `mvn package`
* Copy the resulting JAR `protege-server/target/protege-server.jar` to `Protege/plugins` folder
* Go to `protege-server/target/server-distribution/server` and execute in the terminal: `./run.sh`
* Open Protege app