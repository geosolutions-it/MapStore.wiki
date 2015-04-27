## General Information

This section provides several useful informations for a developer in order to: manage the MapStore configuration,  add and configure additional plugins and  develop in general in MapStore.

## Configuration 

By default MapStore loads configuration from config/mapStoreConfig.js. Passing the parameter `config=myconfig` in a GET request the page will load: `config/myconfig.js` instead.
For more informations about configuration see the [configuration page](https://github.com/geosolutions-it/mapstore/wiki/mapStoreConfig-File)

**You can use MapStore as an alternative viewer for GeoNetwork**. See the [integration page](https://github.com/geosolutions-it/mapstore/wiki/GeoNetwork-Integration) for more details. 

**MapStore provides different levels of localization management**. See the [localization page](https://github.com/geosolutions-it/mapstore/wiki/Localization-Management) for more details.


## Plugins
Plugins (MapStore Tools) are used to add additional functionality to MapStore in a modular manner. Plugins may have action and / or specifics outputs. The action refers to a button or a menu item, while the output refers to something visible on the screen as a pop-up window or a panel (form a grid or something like that). 

In general the tools configuration isn't maintained in the MapStore state (for example if you save the Viewer context in GeoStore). However MapStore provide the possibility to save the plugin state if needed. 
So in a plugin configuration you can simply add the property:

`saveState: true`

If this property is present and set to true it enables the possibility to save the state of the plugin. Note that in this case the Plugin must implement the function `getState()` that calculates and returns its status (for more details about this functionality please click on the Medatada Explorer link below).

* [AddLayer Plugin](https://github.com/geosolutions-it/MapStore/wiki/AddLayer-plugin)
* [Advanced Snapping Agent](https://github.com/geosolutions-it/MapStore/wiki/AdvancedSnappingAgent)
* [Custom Geocoder based on WFS](https://github.com/geosolutions-it/MapStore/wiki/Custom-Geocoder-based-on-WFS)
* [Download Plugin](https://github.com/geosolutions-it/MapStore/wiki/Download-Plugin)
* [Feature Grid](https://github.com/geosolutions-it/mapstore/wiki/Feature-Grid-Plugin)
* [Geolocate](https://github.com/geosolutions-it/mapstore/wiki/Geolocate-Plugin)
* [Geo Location Menu](https://github.com/geosolutions-it/mapstore/wiki/GeoLocationMenu)
* [Google Source](https://github.com/geosolutions-it/mapstore/wiki/Google-Source---Developer)
* [Graticule](https://github.com/geosolutions-it/mapstore/wiki/Graticule)
* [Import Export](https://github.com/geosolutions-it/mapstore/wiki/Import-Export)
* [MapManager Plugins](https://github.com/geosolutions-it/MapStore/wiki/Map-Manager-Plugins)
* [Marker Editor](https://github.com/geosolutions-it/mapstore/wiki/MarkerEditor)
* [Metadata Explorer](https://github.com/geosolutions-it/mapstore/wiki/Metadata-Explorer-plugin)
* [MousePosition](https://github.com/geosolutions-it/mapstore/wiki/MousePosition-Plugin)
* [Nominatim Geocoder](https://github.com/geosolutions-it/mapstore/wiki/Nominatim-GeoCoder---Developer)
* [OverviewMap](https://github.com/geosolutions-it/mapstore/wiki/Overview-Map)
* [Print Plugin](https://github.com/geosolutions-it/mapstore/wiki/Print-Plugin)
* [Print Snapshot](https://github.com/geosolutions-it/mapstore/wiki/PrintSnapshot)
* [Resource Status](https://github.com/geosolutions-it/MapStore/wiki/ResourceStatus-Plugin)
* [SpatialSelectorQueryForm](https://github.com/geosolutions-it/MapStore/wiki/SpatialSelectorQueryForm-Plugin)
* [Static Page Plugin](https://github.com/geosolutions-it/MapStore/wiki/Static-Page-Plugin)
* [Styler](https://github.com/geosolutions-it/mapstore/wiki/Styler-Plugin)
* [TabPanel WFS Grid](https://github.com/geosolutions-it/mapstore/wiki/TabPanelWFSGrid-Plugin)
* [Time Plugin](https://github.com/geosolutions-it/MapStore/wiki/Time-Plugin)
* [WFS Search](https://github.com/geosolutions-it/mapstore/wiki/WFS-Search)
* [WFS Grid](https://github.com/geosolutions-it/mapstore/wiki/WFSGrid-Plugin)
* [WMS GetFeature Info] (https://github.com/geosolutions-it/mapstore/wiki/WMS-Get-Feature-Info)
* [WMS GetFeature Info Menu] (https://github.com/geosolutions-it/mapstore/wiki/WMS-Get-Feature-Info-Menu)
* [WPS Manager](https://github.com/geosolutions-it/mapstore/wiki/WPS-Manager)
* [ZoomBox Plugin](https://github.com/geosolutions-it/MapStore/wiki/ZoomBox-Plugin)

## Widgets
* [Context Switcher](https://github.com/geosolutions-it/mapstore/wiki/Context-Switcher)
* [AdvancedScaleOverlay](https://github.com/geosolutions-it/mapstore/wiki/AdvancedScaleOverlay)
* [SpatialSelectorField](https://github.com/geosolutions-it/mapstore/wiki/SpatialSelectorField-Form-Widget-for-MapStore)

## Windows Installer
* [Windows Installer](https://github.com/geosolutions-it/mapstore/wiki/Windows-Installer)

## Tips and Tricks
### Map View in a Tab

MapStore automatically recognize if some parameters are present in the configuration to determine to render the viewer in a tab or not. For example if you use the MetadataExplorer tool you need this kind of visualization. If the `cswconfig` paramenter is present, the viewer will be automatically rendered in a tab.
To force the tab rendering add  `"tab":true` to the MapStore configuration. 

The Tab handle can be configure to display a custom title and a custom icon.  
The following example sets the title to "My Title" and a custom icon via css rule:  

    "portalConfig":{
        "title": "My Title",
        "iconCls": "flame-icon"
    }

The CSS style for the icon should define a background-image: 

    .flame-icon {
        background-image: url(../images/flame_icon.png);
    }


### Remove View Header
Many times the "View" header is not needed. To change the configuration of that panel, you can write that configuration inside the `portalConfig` parameter in configuration.

        "portalConfig":{
            "header":false,
        }


### Add and customize welcome screen

If you want you can add a welcome sceen during the viewer loading.  
This is very simple to do following these steps:

1. Go to the composer.html/viewer.html and uncomment the relative code to import the relavant script
2. MapStore provide for you a default welcome sceen. If you want to customize this please edit the relevant CSS inside the mapstore.css file. The welcome sceen CSS names are: 

         #loading-mask, #loading, #loading .loading-indicator

### Enable the Graticule Plugin

In order to enable the graticule plugin please add the followig property to the 'app' definitions inside the composer.html and/or viewer.html:

`showGraticule: true,` 

Follow aconfiguration example:

         app = new GeoExplorer.Composer({
                ...
                sources: sources,
		        showGraticule: true,
                ...
         }, mapIdentifier, authorization, fullScreen); 

Notice that this Plugin only work if the map projection is EPSG:4326. 

### Add a new submodule
In MapStore you can add a new submodule in order to integrate external functionalities. Doing this is very simple and you can follow the 'csw' module intergration located at:

        you@prompt:~$ cd mapstore/
        you@prompt:~$ cd mapcomposer/app/static/externals/csw

In order to add a new external submodule (you have also the possibility to use a Git submodule) you have to follow these steps:

1. Copy your submodule at the following path:

        you@prompt:~$ cd mapcomposer/app/static/externals

2. Then link the module dependencies to the 'mapcomposer' editing the 'buildjs.cfg' dependencies file  located at:

        you@prompt:~$ cd mapstore/mapcomposer

   Following the 'metadataexplorer' example in this file:

           [metadataexplorer.js]
           root = app/static/externals/csw

           include =
               src/CSWCatalogChooser.js
               src/CSWGrid.js
               src/CSWHttpProxy.js
               src/CSWPagingToolbar.js
               src/CSWPanel.js
               src/CSWRecord.js
               src/CSWRecordsReader.js
               src/CSWSearchTool.js
               src/eventHandlers.js
               lib/ResourceBundle/Bundle.js
               lib/ResourceBundle/PropertyReader.js

3. Add the new module dependencies to the Ant build script (images, css etc.) located at:

         you@prompt:~$ cd mapstore/

   Following the 'metadataexplorer' example in this file: 

        <!-- copy metadataexplorer css  -->
        <copy todir="${composerbuild}/${ant.project.name}/WEB-INF/app/static/externals/csw/css">
            <fileset dir="mapcomposer/app/static/externals/csw/css"/>
        </copy>
        <!-- copy metadataexplorer img -->
        <copy todir="${composerbuild}/${ant.project.name}/WEB-INF/app/static/externals/csw/img">
            <fileset dir="mapcomposer/app/static/externals/csw/img"/>
        </copy>
        <!-- copy metadataexplorer i18n -->
        <copy todir="${composerbuild}/${ant.project.name}/WEB-INF/app/static/externals/csw/i18n">
            <fileset dir="mapcomposer/app/static/externals/csw/i18n"/>
        </copy>