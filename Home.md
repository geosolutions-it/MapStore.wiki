![MapStore](http://opensdi.geo-solutions.it/images/box_slide_mapstore.png)

**[MapStore](http://mapstore.geo-solutions.it)** has been developed to create, save, browse and share in a simple and intuitive way mashups created using content from sources server like **Google Maps**, **OpenStreetMap**, **MapQuest** or specific servers provided by your organization or anyone else. MapStore consists of two main components as **MapManager** and **[GeoStore] (http://github.com/geosolutions-it/geostore)**, respectively front-end and back-end.

# Quick Start Demo
In order to test-drive MapStore download the binary [here](http://goo.gl/cmpWO), and follow the instructions [here](http://github.com/geosolutions-it/mapstore/wiki/Quick-Start-Guide).

[![MapStore](http://demo.geo-solutions.it/share/images/DownloadMapstore.png)](http://goo.gl/cmpWO)

See also:

* [MapStore online presentation](http://www.slideshare.net/search/slideshow?searchfrom=header&q=mapstore+geosolutions)
* [MapStore GeoNetwork integration](http://goo.gl/Swefa)
* [MapStore standard (Windows installer)](http://goo.gl/BE02J)
* [MapStore GeoNetwork integration (Windows installer)](http://goo.gl/UY3oB)
* [MapStore Training Material](http://goo.gl/LJVn2k)
* [MapStore OnLine Documentation (EN)](http://demo.geo-solutions.it/share/github/mapstore/downloads/training/windows/doc/en/index.html)

**All Releases** [here](http://goo.gl/zsQk0P)

* **MapStore v1.4 Release Notes** [here](https://github.com/geosolutions-it/mapstore/wiki/1.4-Release-Notes)
* **MapStore v1.5 Release Notes** [here](https://github.com/geosolutions-it/mapstore/wiki/1.5-Release-Notes)
* **MapStore v1.5.1 Release Notes** [here](https://github.com/geosolutions-it/MapStore/wiki/1.5.1-Release-Notes)
* **MapStore v1.6 Release Notes** [here](https://github.com/geosolutions-it/mapstore/wiki/1.6-Release-Notes)

# Documentation
 * [Users](https://github.com/geosolutions-it/mapstore/wiki/Users-Page)
 * [Developers](https://github.com/geosolutions-it/mapstore/wiki/Developers-Page)
 * [Security](https://github.com/geosolutions-it/mapstore/wiki/Security-Page)
 * [MapStore Configuration](https://github.com/geosolutions-it/mapstore/wiki/mapStoreConfig-File)
 * [Manager Configuration](https://github.com/geosolutions-it/MapStore/wiki/Map-Manager-Plugins)
 * [Roadmap] (https://github.com/geosolutions-it/mapstore/wiki/Roadmap)
 * [Proposals for Enhancement] (https://github.com/geosolutions-it/mapstore/wiki/Improvement-Proposals)

# Architecture
The following figure shows the components of the architecture on which the project is based.
![MapStore Architecture](http://demo.geo-solutions.it/share/mapstorewiki/MapStore.jpg)

* [MapManager](wiki/Map Manager) allow the user to create, delete and search maps.
* **MapComposer** to a powerfull and intuitive frontend that allow the user to create maps.
* **MapViewer** is a more basic Viewer of which you can do make: embed-link, marker's injection, routes injection, etc ...
* [Metadata Explorer](http://github.com/geosolutions-it/mapstore/wiki/Metadata-Explorer) is an indipendent JavaScript component that can comunicate with one or more Catalog Service for the Web(CSW). 
* [GeoStore](https://github.com/geosolutions-it/geostore/wiki) is an open source Java enterprise application for storing, searching and retrieving data on the fly. GeoStore implements a flexible and modular infrastructure developed on top of Java Enterprise technology in order to create, manage, navigate and search map definitions. GeoStore integrates the authentication and authorization management as per Role Based Access Control (RBAC) paradigm. This protects maps from unauthorized access. The standard storage mechanism of GeoStore consists of a DBMS: Oracle and PostgreSQL are supported. 
* [Http-Proxy](https://github.com/geosolutions-it/http-proxy/wiki) is a forward HTTP proxy to allow the viewer and the composer to make cross origin calls to external servers.

# MapStore Building Blocks

MapStore current release ( **v1.6** ) uses the following main JavaScript Open Source libraries:

* ExtJS 3.4.1.1 [Click here for more details](http://www.sencha.com/products/extjs3/download/)
* GeoExt 1.0 [Click here for more details](http://geoext.org/)
* OpenLayers 2.13.1 [Click here for more details](http://openlayers.org/)

# Build and Deploy Instructions
You can read the **MapStore** build and deploy instructions [here](wiki/MapStore Build and Deployment).

# License
MapStore is based on the [GeoExplorer](http://suite.opengeo.org/opengeo-docs/geoexplorer/) Open Source framework and it is licensed under a [GPL license V3.0](https://github.com/geosolutions-it/MapStore/blob/master/license.txt).