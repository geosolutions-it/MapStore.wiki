**WMS Get Feature Info** is a plugin that adds an OpenLayers WMSGetFeatureInfo button to the toolbar.

Enabling this tool and clicking on the map the user can get information on all WMS active layers.

The information can be displayed in a **Popup** (the default configuration), or in a **Panel** set by the user

The configuration is:

 * **ptype**:`"gxp_wmsgetfeatureinfo"`
 * **toggleGroup**: _String_ -  the name of the button group mutually exclusive  
 * **closePrevious**: _boolean_ - if `true` just one popup at time will be shown (only for click). default: `true`
 * **useTabPanel**: _boolean_ - get the feature info of the layer in tabs insead of accordion panels (only for click),default: `false`
 * **infoPanelId**: _string_ - this is the identifier of the panel where you want to display the features info. If this property is omitted, or if it is left blank, the details are displayed in a pop-up, which is the default setting
 * **disableAfterClick**: _boolean_ - if `true` this property allows you to disable control after every click ,default: `false`
 * **loadingMask**: _boolean_ - show the loading mask while loading get feature info.only for click) (default:`true`)
 * **actionTarget**: _Object_ - info about where to place the tool
  * **target** _String_ - the id of the component (default: `paneltbar`)
  * **index** _int_  - the position inside the target component.
 * **authentication**: authentication credentials to be used on GetFeatureInfo request (useful in debug mode)
  * **user**: user name
  * **password**: user password

Example (information displayed in a **Popup**):


    {
        "ptype":"gxp_wmsgetfeatureinfo",
        "toggleGroup":"toolGroup",
        "closePrevious": true,
        "useTabPanel": false,
        "infoPanelId": "",
        "disableAfterClick": false,
        "loadingMask": true,
        "actionTarget":{
            "target":"paneltbar",
            "index":20
        }
    }

Example (information displayed in a **Panel**):

    "customPanels":[
        {
            "xtype": "panel",
            "iconCls": "getfeatureinfo-icon",
            "border": false,
            "id": "infoPanel",
            "region": "east",
            "layout": "fit",
            "split":true,
            "width": 400,
            "collapsed": true,
            "collapsible": true,
            "header": true
        }
    ]

    "customTools":[
        {
            "ptype":"gxp_wmsgetfeatureinfo",
            "toggleGroup":"toolGroup",
            "closePrevious": true,
            "useTabPanel": false,
            "infoPanelId": "infoPanel",
            "disableAfterClick": false,
            "loadingMask": true,
            "actionTarget":{
                "target":"paneltbar",
                "index":20
            }
        }
    ]