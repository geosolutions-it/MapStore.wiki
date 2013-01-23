This page provide a quickly guide in order to run the MapStore with all his components described in the [WIKI home page](https://github.com/geosolutions-it/mapstore/wiki).
You can start using MapStore following the steps below:

0. If you don't have Java installed , download and install a Java Development Kit (1.6 or later) from [here](http://www.oracle.com/technetwork/java/javase/downloads/index.html), and set an environment variable JAVA_HOME to the pathname of the directory into which you installed the JDK.

1. Download the MapStore binary [here](http://demo.geo-solutions.it/share/github/mapstore/downloads/binaries/mapstore-binary-v1.0.0.zip).

2. Unpack the binary into a convenient location so that the  distribution resides in its own directory (conventionally named  "mapstore").  For the purposes of the remainder of this document, the symbolic name MAPSTORE_HOME is used to refer to the directory where MapStore resides.

3. Start Up MapStore:
Execute the following shell commands:

        Windows:
        cd %MAPSTORE_HOME%
        startup

        UNIX:
        cd $MAPSTORE_HOME
        ./startup.sh

4. Wait until the startup process has completed (you should see the message "Started SelectChannelConnector@0.0.0.0:8080" at the bottom of the startup windows) and access the MapStore HomePage [here](http://localhost:8080/)
   
5. Login to MapStore, clicking on the Login button and entering the following credentials:
 * username: admin
 * password: admin

6. Create a map clicking on the "New Map" button

If you have any problem starting MapStore, look [here](https://github.com/geosolutions-it/mapstore/wiki/Troubleshoot)

For advanced configuration information, look [here](https://github.com/geosolutions-it/mapstore/wiki/Configuration)

To shutdown MapStore execute the following shell commands:

     Windows:
     cd %MAPSTORE_HOME%
     shutdown

     UNIX:
     cd $MAPSTORE_HOME
     ./shutdown.sh