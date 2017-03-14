Intellimed protégé client-server installation
====

For the preparation of the integration of ontology based services into the intellimed application we have set up a protege client-server instance to enable doctors to work on the ontologies together in a team. The client-server mode allows multiple protege clients to simultaneously edit a shared ontology stored on a protege server. The client-server mode is also referred to as the multi-user mode of protege and is suitable for projects in which multiple users need to access and edit the same ontology. The communication between the client and server is realized using the Java Remote Method Invocation (RMI).

The protege server for managing the intellimed ontology has been set up at Amazon EC2:

- EC2 Name: intellimed-webprotege
- EC2 IP: 52.212.18.84
- Hostname: brain.intellimedis.com
- User: ubuntu

The host is reachable via SSH on port 22 from everywhere. The SSH authentication is only possible via key, so if you want to have administrator access to the server an administrator needs to add your public key to the .authorized_keys file of the user ubuntu.

    Host brain.intellimedis
      Hostname brain.intellimedis.com
      Port 22 
      User ubuntu
      LocalForward 5100 127.0.0.1:5100 


protege server build
====

For the installation we executed the basic build steps described in the wiki at https://github.com/protegeproject/protege-server. The following packages are required to build the project:

  - git
  - maven3
  - jdk (1.7 or above)

The basic steps to build the protege server:

- Run `git clone https://github.com/protegeproject/metaproject metaproject`
- Go to metaproject folder and run `mvn install`
- Run `git clone https://github.com/protegeproject/protege-server protege-server`
- Go to protege-server folder and run `mvn install`
- Run `git clone https://github.com/protegeproject/protege-client protege-client`
- Go to protege-client folder and run `mvn package`

The server distribution is located at `protege-server/target/server-distribution/server`

protege server setup at brain.intellimedis.com
====

As a prerequisite we installed the JDK 1.8 to run the protege server:

    sudo add-apt-repository ppa:webupd8team/java -y
    sudo apt-get update
    sudo apt-get install oracle-java8-installer

As another prerequisite we installed tmux to be able to decouple the ssh session that is running the server

    sudo apt-get install tmux

The contents of the server distribution resulting from the previously executed build have been moved to the following directory:

    /data/protegeserver

Then the run.sh has been modified to listen on localhost only to avoid that we provide the RMI interface to the public (which is a security risk)

    #!/bin/sh
    
    cd `dirname $0`
    
    java -Xmx3500M -Xms250M \
       -server \
       -Djava.rmi.server.hostname=localhost \
       -DentityExpansionLimit=100000000 \
       -Dfile.encoding=UTF-8 \
       -Dorg.protege.owl.server.configuration=metaproject.owl \
       -Dlogback.configurationFile=conf/logback.xml \
       -classpath bundles/guava.jar:bundles/slf4j-api.jar:bundles/logback-core.jar:bundles/logback-classic.jar:bin/org.apache.felix.main.jar:bin/protege-launcher.jar \
       org.protege.osgi.framework.Launcher

Additionally the server port in metaproject.owl has been configured to listen on port 5100. With this, the setup is complete and it should be possible to run
the server with ./run.sh

The users that are allowed to access the ontology server can be configured in /data/protegeserver/configuration/UsersAndGroups. They have to be given in the following format:

    User: username Password: password
      Groups: administrator username ;

When you add or remove users you have to restart the server when the changes should have an effect.


start and stop protege server
====

As the included scripts are not compatibe to put them into the linux runlevels the server has to be manually started and stopped. To let the server run in background
we use a decoupled session created with tmux. To do so, open a new tmux session:

    tmux new -s protege_server

Within that session you can start the server by executing the run script:

    /data/protegeserver/run.sh

afterwards you can close the ssh session or detach the session and the server keeps running.

To stop the server you can connect via ssh again and attach to the tmux session:

    tmux attach -t protege_server

here just type CTRL+C to cancel the server execution, this stops the server. Other important tmux commands:

    tmux switch -t session_name (Switches to another session)
    tmux list-sessions (Lists the sessions)
    tmux detach or CTRL+D (Detaches from current session)


set up a windows client for ssh access to protege server
====

To set up the access from a windows client you need two software packages: puttygen and putty. The first step is to generate keys with puttygen that
can be put to the server for SSH access. This is what you have to do to generate your public-private key pair:

1) First you need to download puttygen.exe from http://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html
2) Launch the program, and then click the Generate button. The program generates the keys for you.
3) Save the public and private keys by clicking the save public key and save private key buttons. These files have to be used by putty to establish the SSH connection later on.
4) From the Public key for pasting into OpenSSH authorized_keys file field at the top of the window, copy all the text (starting with ssh-rsa) to your clipboard by pressing Ctrl-C. This key
needs to be pasted into the ~/.ssh/authorized_keys at the server.

After you have generated the public-private key pair and copied the public key to the authorized_keys file of the user on the server you can configure the SSH access and port forwarding:

1) First, you need to download putty.exe from http://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html
2) Launch the program and open the 'SSH -> Auth' section
3) Select your private key file for authentication
4) Open the 'SSH' section and enter the username to be used for ssh access in the field 'Auto-login username'
5) Open the 'SSH -> Tunnels' section
6) In the 'Source port' field enter 5100
7) In the 'Destionation' field enter localhost
8) Click 'Add' to add the port forwarding
9) Open the 'Sessions' section in the left menu
10) In the 'Host' field enter brain.intellimedis.com
11) Ensure that 'Port' field is set to 22
12) Ensure that 'Connection type' is 'SSH' selected
13) Save the session so that it can be reused easily later
14) Click 'open' to test the connection


set up protege windows client to work on the ontology server
====

This procedure works with Protege Client 5.0 or 5.1. First you need to build the plugins from source as you might already did for the server:

- Run `git clone https://github.com/protegeproject/metaproject metaproject`
- Go to metaproject folder and run `mvn install`
- Run `git clone https://github.com/protegeproject/protege-server protege-server`
- Go to protege-server folder and run `mvn install`
- Run `git clone https://github.com/protegeproject/protege-client protege-client`
- Go to protege-client folder and run `mvn package`

Then you need to pu the files into your protege applications plugins folder:

- Copy the resulting JAR `protege-server/target/protege-server.jar` to `Protege/plugins` folder
- Copy the resulting JAR `protege-client/target/protege-client.jar` to `Protege/plugins` folder

Afterwards when you start the protege client you should have a new menu entry 'File -> Open from Protege OWL Server'. Now, before you
can proceed you have to open the SSH tunnel by establishing the connection with putty.

- Server address: rmi-owl2-server://127.0.0.1:5100/
- Username: username (from /data/protegeserver/configuration/UsersAndGroups on server)
- Password: The password

Click 'Connect to server' and voilá you should be ready to go.


set up the protege server for client ssh access
====

As the server is configured to listen on localhost:5100 a tunnel needs to be set up from the client to the server to access that port. Therefore we use SSH-Tunnels with
local port forwarding. To add a new user that wants to work on the ontology he needs to be created on the server first:

    sudo adduser username

The user does not need any special permissions. Change to the newly created user and configure the SSH access:

    sudo su username
    mkdir ~/.ssh
    chmod 700 ~/.ssh

Then paste the public key that you have previously generated on the client into the ~/.ssh/authorized_keys file. Test if you are able to log in via ssh from the new client.