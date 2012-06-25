These instructions describe how to deploy MapStore assuming you have a copy of the application source code from GitHub.

## Getting a copy of the application

To get a copy of the application source code, use:

    you@prompt:~$ git clone https://github.com/geosolutions-it/mapstore.git

**To initialize, build and to run the application you need [Ant](http://ant.apache.org/) and [Maven](http://maven.apache.org/). In addition, to pull in external dependencies, you'll neeed [Git](http://git-scm.com/) installed. Before running in development mode or preparing the application for deployment, you need to pull in external dependencies.**

## Getting dependencies

The MapStore contains a submodule to manage **CSW** (Catalog Service for the Web). After cloning the application 
you have to initialize and pull this component. Do this by running the following command in the mapstore directory:
 
    you@prompt:~$ cd mapstore/
    you@prompt:~/mapstore$ git submodule init
    you@prompt:~/mapstore$ git submodule update (atr this step enter the required user name and password if needed)
    you@prompt:~/mapstore$ ant init (to assemble the ringoJS server side JavaScript)

## Running MapStore in development mode

The **MapComposer** application can be run in development mode. In development mode, individual scripts are available to a debugger. To run the application in development mode, run `ant debug`:

    you@prompt:~$ cd mapstore
    you@prompt:~/mapstore$ ant debug

If the build succeeds, you'll be able to browse to the application at http://localhost:8081/.
By default, the application runs on port 8081.  To change this, you can set the `app.port` property as follows (setting the port to 9080):

    you@prompt:~/mapstore$ ant -Dapp.port=9080 debug

## Preparing MapStore for deployment

### Preparing MapStore dependencies 

MapStore needs **GeoStore** in order to save and organize maps. Before deploy MapStore in your servlet container, read 
the GeoStore build and configuration instructions [here](https://github.com/geosolutions-it/geostore/wiki/Building-instructions). 

MapStore needs also **Http-Proxy** to manage cross origin calls. Before deploy you MapStore instance, read the Http-Proxy build and configuration instructions [here](https://github.com/geosolutions-it/http-proxy/wiki).

The MapComposer component provide two GUI tools that allows the user to **import/export** map context. To enable these tools you have to build and deploy the **xmlJsonTranslate** service in your servlet container. To do this enter the followig command in mapstore directory:

    you@prompt:~$ cd mapstore
    you@prompt:~/mapstore$ cd mapcomposer/backend/xmlJsonTranslate
    you@prompt:~$ mvn install (Maven build)

After the Maven build phase move the **xmlJsonTranslate.war** file to your servlet container. To enable the xmlJsonTranslate inside the MapComposer configuration you have to add the following property to the composer configuration placed in the mapstore/mapcomposer/app/templates/composer.html:
     
    ...
 
    app = new GeoExplorer.Composer({
          modified: false,
          proxy: proxy,
          xmlJsonTranslateService: "http://youthost:yourport/xmlJsonTranslate/",
          defaultSourceType: "gxp_wmssource",
          renderToTab : 'appTabs',
 
    ...

The MapStore application can be run in distribution mode. In distribution mode, scripts are concatenated and minified.
Before moving your application to a production environment, run ant with the "dist" target.  The "dist" target will result in a directory that can be dropped in a servlet container like [Apache Tomcat](http://tomcat.apache.org/download-60.cgi).

    you@prompt:~$ cd mapstore
    you@prompt:~/mapstore$ ant dist

After the build you will have two new directories created:

* mapcomposer/build/mapcomposer
* mapmanager/build/mapmanager

To deploy your MapStore move these directories to your servlet container.
 
