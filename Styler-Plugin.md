The Styler plugin makes it possible to edit styles. This uses the REST config module of GeoServer so, the styler plugin will only work with the GeoServer (with REST module enabled).

In order to use the Styler in your MapStore instance read the instructions below.

1. Open the 'buildjs.cfg' file and check if the dependency below is present (inside the GXP block):
     
     ColorManager.js
     plugins/Styler.js

2. Below a possible configuration of the Styler plugin to user in your MapStore configuration:

        {
			"ptype": "gxp_styler",
			"actionTarget": "paneltbar",
			"sameOriginStyling": false,
			"width": 500,
			"index": 29
		}

 * `ptype`: ptype of the plugin
 * `actionTarget`: the styler's tool location inside the MapStore GUI.
 * `sameOriginStyling`: Only allow editing of styles for layers whose sources have a URL that matches the origin of this applicaiton (default to 'true').

