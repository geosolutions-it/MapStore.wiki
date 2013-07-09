## Needed Files

In order to use the FeatureGrid plugin in MapStore you need to be sure that the files below are included in the buildjs.cfg file:

* `gxp/src/script/plugins/FeatureManager.js `
* `gxp/src/script/plugins/ClickableFeatures.js `
* `gxp/src/script/widgets/grid/FeatureGrid.js `
* `gxp/src/script/plugins/FeatureGrid.js `

in addition to those required for [BBOX QueryForm](https://github.com/geosolutions-it/mapstore/wiki/BBOXQueryForm-Plugin)

**NOTE: In the default configuration this is already done.**

**IMPORTANT!!! The plugin requires the use of WMS version 1.1.1**.

##Plugin Description

Plugin for displaying vector features in a grid with paging. You have also the possibility to export data in CSV format.

##Configuration Example

Below the plugin configuration, the following script import must be uncommented in the composer.html file:

    <!-- Externals OpenLayers libraries --> 
    <script type="text/javascript" src="script/OpenLayersExt.js"></script>

Then you have to specify a valid plugin configuration, such as:
```javascript
        ...
	"customPanels":[
        ...
        {
            "xtype": "panel",
            "title": "FeatureGrid",      
            "border": false,
            "id": "south",
            "region": "south",
            "layout": "fit",
            "height": 330,
            "collapsed": false,
            "collapsible": true,
            "header": true
        },
		{
            "xtype": "panel",
            "title": "Query Panel",         
            "border": false,
            "id": "east",
            "width": 400,
            "height": 500,
            "region": "east",
            "layout": "fit",
            "collapsed": false,
            "collapsible": true,
            "header": true
        }
        ...
    ],	
    ...
	"customTools":[
               ...
               {
                    "ptype": "gxp_featuremanager",
                    "id": "featuremanager"
		}, {
                    "ptype": "gxp_featuregrid",
                    "featureManager": "featuremanager",
                    "outputConfig": {
                        "id": "featuregrid",
                        "title": "Features"
                    },
                    "outputTarget": "south",
                    "showExportCSV": true
		}, {
                    "ptype": "gxp_bboxqueryform",
                    "featureManager": "featuremanager",
                    "outputTarget": "east",
                    "actions": null,
                    "id": "bboxquery",
                    "outputConfig":{
                        "outputSRS": "EPSG:900913",
                        "selectStyle":{
                            "strokeColor": "#FF0000",
                            "handlerFillColor": "#FFFFFF",
                            "fillColor": "#FFFFFF",
                            "fillOpacity":0,
                            "strokeWidth":2
                        },
                        "spatialFilterOptions": {
                            "lonMax": 7071444.07339,   
                            "lonMin": -3025581.61356,
                            "latMax": 11641505.29587,   
                            "latMin": 3188181.46493  
                        }
                    }			
		}
            ...
	]
        ...
```

### Configurations properties
* `"ptype"`: ptype of the plugin
* `"featureManager"`: The id of the :class:`gxp.plugins.FeatureManager` to use with this tool
* `"outputConfig"`:
    * `"id"` : id of the plugin
    * `"title"`: title of grid panel
* `"outputTarget"`: id of the panel where this grid is added
* `"showExportCSV"`: set to true to enable grid data in CSV format (default to false).