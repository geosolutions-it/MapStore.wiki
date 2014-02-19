### Introduction

This plugin allows you to display WFS features in a custom grid inside MapComposer like [WFSGrid-Plugin](https://github.com/geosolutions-it/mapstore/wiki/WFSGrid-Plugin) with the option to split multiple layers in separate tab. Also in this case you can add some action columns to the grid, that allow you to visualize and zoom to features.

### Needed Files

Include in buildjs these files:

* `gxp/src/script/plugins/WFSGrid.js`
* `gxp/src/script/plugins/TabPanelWFSGrid.js`

### Configurations properties

* `"ptype"`: `"gxp_tabpanelwfsgrids"`,
* `"wfsURL"`: _string_, URL of the WFS service,
* `"outpuTarget"`: _string_, plugin target (plugin general configuration),
* `"srsName"` : _string_, srs in the form, for example "EPSG:4326",
* `"panels"` : _object_, object that contains the configuration of the panels,
  * `"panel_name"` :  _string_, unique name of the panel that contains the tabpanels,
    * `"tab_name"` :  _string_, name to show in a panel
    * `"paging"` : _boolean_, if set to `"true"` enable the pagination of the features in the grid, default to `"true"`,
    * `"pageSize"` : _int_, number of features to visualize for page, default to 10,
    * `"fields"` : _array object_, Explicitly configure grid store fields to use (columns array of the
Ext.Grid),
     * `"columns"` : _array object_, Explicitly configure grid columns to use (columns array of the Ext.Grid),
     * `"actionColumns"` : _array object_, Explicitly configure grid actioncolumn.

Possible **Action Column Type** are:

**checkDisplay**: allow to display the checked features in a map
* `"type"`: `"checkDisplay"`,
* `"layerName"`: _string_, highlight layer name,
* `"sourceSRS"`: _string_, source srs of wfs layer

**zoom**: allow to zoom to the feature in a map
* `"type"`: `"zoom"`,
* `"sourceSRS"`: _string_, source srs of wfs layer

## Important!!!
View this issue [Check WFS Grid zoom #323](https://github.com/geosolutions-it/MapStore/issues/323) to manage layers served by geoserver with SRS `EPSG:4326`

### Configuration Example
```javascript
    ...
    "customPanels":[
        {
            "xtype": "panel",
            "title": "WFSGrid TabPanel",
            "border": false,
            "layout": "fit",
            "id": "south",
            "region": "south",
            "height": 200,
            "split": true,
            "collapsible": true,
            "collapsed": false,
            "header": true,
            "items": [
                {
                  "xtype": "panel",
                  "layout": "fit",
                  "activeTab": 0,
                  "region": "center",
                  "id": "featurelist",
                  "autoScroll": true,
                  "border": false
                }
            ]
        }
    ]
    ...
    "customTools":[
    ...
        {
            "ptype": "gxp_tabpanelwfsgrids",
            "outputTarget": "featurelist",
            "srsName": "EPSG:4326",
            "wfsURL": "http://localhost:8080/geoserver/wfs",
            "panels": {
                "states_poi": {
                    "Stati": {
                        "featureType": "states",
                        "fields": [
                            {
                                "name": "state_name",
                                "mapping": "STATE_NAME"
                            },
                            {
                                "name": "state_fips",      
                                "mapping": "STATE_FIPS"
                            },
                            {
                                "name": "sub_region",      
                                "mapping": "SUB_REGION"
                            }
                        ],
                        "columns": [
                            {
                                "header": "State name",
                                "dataIndex": "state_name"
                            },
                            {
                                "header": "State fips",
                                "dataIndex": "state_fips"
                            },
                            {
                                "header": "Sub region",
                                "dataIndex": "sub_region"
                            }
                        ],
                        "title": "Stati",
                        "name": "Stati",
                        "pageSize": 5,
                        "paging": true,                        
                        "id": 1,
                        "actionColumns": [{
                            "type": "checkDisplay",
                            "layerName": "Highlight Layer1",
                            "sourceSRS": "EPSG:4326"
                        },
                        {
                            "type": "zoom",
                            "sourceSRS": "EPSG:4326"
                        }]
                    },
                    "Poi": {
                        "featureType": "poi",
                        "fields": [
                            {
                                "name": "name",
                                "mapping": "NAME"
                            },
                            {
                                "name": "thumbnail",      
                                "mapping": "THUMBNAIL"
                            },
                            {
                                "name": "mainpage",      
                                "mapping": "MAINPAGE"
                            }
                        ],
                        "columns": [
                            {
                                "header": "Name",
                                "dataIndex": "name"
                            },
                            {
                                "header": "Thumbnail",
                                "dataIndex": "thumbnail"
                            },
                            {
                                "header": "Mainpage",
                                "dataIndex": "mainpage"
                            }
                        ],
                        "title": "Poi",
                        "name": "Poi",
                        "pageSize": 5,
                        "paging": true,
                        "id": 2,
                        "actionColumns": [{
                            "type": "checkDisplay",
                            "layerName": "Highlight Layer2",
                            "sourceSRS": "EPSG:4326"
                        },
                        {
                            "type": "zoom",
                            "sourceSRS": "EPSG:4326"
                        }]
                    }
                }
            }
    ...
    ]
```