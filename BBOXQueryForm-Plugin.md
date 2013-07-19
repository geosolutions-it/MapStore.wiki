## Needed Files

In order to use the BBOXQueryForm plugin in MapStore you need to be sure that the files below are included in the buildjs.cfg file:

* `openlayers-ext/lib/OpenLayers/Control/SetBox.js `
* `openlayers/lib/OpenLayers/Handler/RegularPolygon.js `
* `gxp/src/script/widgets/form/BBOXFieldset.js `
* `gxp/src/script/widgets/FilterBuilder.js `
* `gxp/src/script/plugins/QueryForm.js `
* `gxp/src/script/plugins/BBOXQueryForm.js `

**NOTE: In the default configuration this is already done.**

**IMPORTANT!!! The plugin requires the use of WMS version 1.1.1**.

##Plugin Description

The BBOX Query Form plugin allows performing queries on feature layers. Using this plugin you can create alphanumeric queries on feature attributes and/or spatial query on a specific region of ​​interest.
You can also perform spatial queries by drawing a **Polygon** or **Circle**.


##Configuration Example

Besides the plugin configuration, the following script import must be uncommented in the composer.html file:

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
			     "lonMax": 20037508.34,   
			     "lonMin": -20037508.34,
			     "latMax": 20037508.34,   
			     "latMin": -20037508.34  
		        }	
                    }			
		}
            ...
	]
        ...
```

 * `ptype`: ptype of the plugin
 * `featureManager`: The id of the :class:`gxp.plugins.FeatureManager` to use with this tool
 * `outputTarget`: plugin identifier
 * `actions`: By default, this tool creates a "Query" action to trigger the output of this tool's form. Set to null if you want to include the form permanently in your layout.
 * `id`: plugin identifier
 * `outputConfig`: specific configuration for the BBOXFieldSet widget
   * `layerName`: name of the layer to use for the box selection (default AOI)
   * `decimalPrecision`: number of decimal digits used for coordinates (default 5)
   * `outputSRS`: coordinate system EPSG code to use for output coordinates (default EPSG:4326)
   * `infoSRS`: flag, display the coordinate system used, with a link to the coordinate system description 
   * `infoEPSGURL`: link to the coordinate system description page (default null)
   * `epsgWinWidth`: width of the popup window for the coordinate system description (default null)
   * `epsgWinHeight`: height of the popup window for the coordinate system description (default null)
   * `spatialFilterOptions`: object with spatial limits for the AOI selection (lonMax, lonMin, latMax, latMin)
   * `displayAOIInLayerSwitcher`: displays the box selection layer in display switcher (default false)
   * `selectStyle`: OpenLayers style object for the box selection layer :class:`OpenLayers.StyleMap`

**NOTE: Enabling proj4js library extent coordinates can be approximated differently. So you have the possibility to define the 'useDefinedExtent' setted to 'true' for the FeatureManager plugin configuration. In this way you can use your defined MaxExtent for WFS queries such as that eventually defined in the JSON 'map' configuration**