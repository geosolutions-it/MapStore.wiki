These instructions describe how to deploy MapStore assuming you have a copy of the application source code from GitHub.

## Getting a copy of the application

To get a copy of the application source code, use:

    you@prompt:~$ git clone https://github.com/geosolutions-it/mapstore.git

**To initialize, build and to run the application you need [Ant](http://ant.apache.org/). In addition, to pull in external dependencies, you'll neeed [Git](http://git-scm.com/) installed. Before running in development mode or preparing the application for deployment, you need to pull in external dependencies.**

## Getting dependencies

The MapStore contains a submodule to manage **CSW** (Catalog Service for the Web). After cloning the application 
you have to initialize and pull this component. Do this by running the following command in the mapstore directory:
 
    you@prompt:~$ cd mapstore/
    you@prompt:~/mapstore$ git submodule init
    you@prompt:~/mapstore$ git submodule update (atr this step enter the required user name and password if needed)
    you@prompt:~/mapstore$ ant init (to assemble the ringoJS server side JavaScript)

## Running in development mode

The **MapComposer** application can be run in development mode. In development mode, individual scripts are available to a debugger. To run the application in development mode, run `ant debug`:

    you@prompt:~$ cd mapstore
    you@prompt:~/mapstore$ ant debug

If the build succeeds, you'll be able to browse to the application at http://localhost:8081/.
By default, the application runs on port 8081.  To change this, you can set the `app.port` property as follows (setting the port to 9080):

    you@prompt:~/mapstore$ ant -Dapp.port=9080 debug

## Preparing the application for deployment