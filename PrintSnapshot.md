The *PrintSnapshot* plugin makes it possible to produce an image containing the Map overlays. This uses 'canvas' through the 'canvg' JS library in MapStore. The dynamic rendering ServiceBox is used from this plugin in order to produce the resulting image.  

In order to enable the 'PrintSnapshot' in your MapStore instance read the instructions below.

1. Open the 'buildjs.cfg' file and check if the dependency below is present (inside the GXP block):
     
        plugins/PrintSnapshot.js

2. Below a possible configuration of the 'PrintSnapshot' plugin to use in your MapStore configuration:

          {
			  "ptype":"gxp_printsnapshot",
			  "service": "http://localhost:8080/servicebox/",
			  "customParams":{
				"outputFilename":"mapstore-print"
			  },
			  "actionTarget":{
				"target":"paneltbar",
				"index":5
			  }
          }

 * `ptype`: ptype of the plugin
 * `actionTarget`: the tool location inside the MapStore GUI.
 * `outputFilename`: the resulting file name (the snapshot).


