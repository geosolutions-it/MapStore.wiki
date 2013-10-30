**WMS Get Feature Info** is a plugin that adds an OpenLayers WMSGetFeatureInfo button to the toolbar.

Enabling this tool and clicking on the map the user can get information on all WMS active layers.

The configuration is:

 * **ptype**:`"gxp_wmsgetfeatureinfo"`
 * **toggleGroup**: _String_ -  the name of the button group mutually exclusive  
 * **closePrevious**: _boolean_ - if `true` just one popup at time will be shown (only for click). default: `true`
 * **useTabPanel**: _boolean_ - get the feature info of the layer in tabs insead of accordion panels (only for click),default: `false`
 * **loadingMask**: _boolean_ - show the loading mask while loading get feature info.only for click) (default:`true`)
 * **actionTarget**: _Object_ - info about where to place the tool
  * **target** _String_ - the id of the component (default: `paneltbar`)
  * **index** _int_  - the position inside the target component.
 * **authentication**: authentication credentials to be used on GetFeatureInfo request (useful in debug mode)
  * **user**: user name
  * **password**: user password

Example:


    {
        "ptype":"gxp_wmsgetfeatureinfo",
        "toggleGroup":"toolGroup",
        "closePrevious": true,
        "useTabPanel": false,
        "loadingMask": true,
        "actionTarget":{
            "target":"paneltbar",
            "index":20
        }
    }