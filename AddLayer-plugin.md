This plugin provides an easy way to publish new layers in MapStore programmatically.
The AddLayer can be used both to add a new layerRecord (using teh 'addLayer' method) to the LayerTree and to directly add a WMS layer into the map (using the 'addToMap' method).

## **Configuration**

The complete plugin configuration is:

                {
			"ptype": "gxp_addlayer",
			"showCapabilitiesGrid": true,
			"useEvents": false,
			"showReport": false,
			"directAddLayer": false,
			"id": "addlayer",
                        "directAddLayerProps":{
		           "params":{
			       "styles": "",
			       "format": "image/png8",
			       "transparent": true
		           },
		           "options":{
			       "displayInLayerSwitcher": true,
			       "singleTile": false,
			       "ratio": 1,
			       "opacity": 1,
			       "buffer": 1
		           }
	                 }
		}

* `ptype`: the plugin name : `gxp_addlayer`
* `ptype`: the plugin name : `gxp_addlayer`
* `ptype`: the plugin name : `gxp_addlayer`
* `ptype`: the plugin name : `gxp_addlayer`
* `ptype`: the plugin name : `gxp_addlayer`
* `ptype`: the plugin name : `gxp_addlayer`