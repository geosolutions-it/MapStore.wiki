**WMS Get Feature Info Menu** is an alterantive to the WMSGetFeatureInfo tool in mapstore.
This tool extends the functionalities of the other tools allowing to choose a new option to query the selected layer on mouse hover.

The information can be displayed in a **Popup** (the default configuration), or in a **Panel** set by the user.

Enabling this tool and selecting a layer in the layer tree, the user will be able to inspect the informations about the selected layer moving the mouse over the map.

You can easly replace the old tool with this new one changing the ptype `gxp_wmsgetfeatureinfo` to `gxp_wmsgetfeatureinfo_menu` in the `Composer.js` and/or `Viewer.js` under `mapcomposer/app/static/script/GeoExplorer/` directory.

The configuration is the same of WMSGetFeatureInfo:

 * **ptype**:`"gxp_wmsgetfeatureinfo_menu"`
 * **toggleGroup**: _String_ -  the name of the button group mutually exclusive  
 * **closePrevious**: _boolean_ - if `true` just one popup at time will be shown (only for click). default: `true`
 * **useTabPanel**: _boolean_ - get the feature info of the layer in tabs insead of accordion panels (only for click),default: `false`
 * **infoPanelId**: _string_ - this is the identifier of the panel where you want to display the features info. If this property is omitted, or if it is left blank, the details are displayed in a pop-up, which is the default setting
 * **disableAfterClick**: _boolean_ - if `true` this property allows you to disable control after every click ,default: `false`
 * **loadingMask**: _boolean_ - show the loading mask while loading get feature info.only for click) 
 * **format** _String_ - Format to show feature info. ('grid' | 'html'). Default it's 'html'.(default:`true`) *note*: using the `grid` format, you will download also the geometry, so don't use this format for big geometries.
 * **actionTarget**: _Object_ - info about where to place the tool
  * **target** _String_ - the id of the component (default: `paneltbar`)
  * **index** _int_  - the position inside the target component.
  * **regex** _String_  - A regular expression to evaluate the server response, if matched, the content is displayed
 * **infoAction** _String_ - `click` ,  `hover`, `all` (default to `all`), select wich tools will be available in the menu  
 * **paginate** _Boolean_ - `true` or  `false` (default to `false`) Enable the pagination inside the WMSGetFeatureInfo window 
 * **outputGridConfig** _Object_ - Allow the customization of the grid format, adding custom rows with a template, changing display name of the properties, hide some other properties. 



Example (information displayed in a **Popup**):
```

    {
        "ptype":"gxp_wmsgetfeatureinfo_menu",
        "toggleGroup":"toolGroup",
        "closePrevious": true,
        "useTabPanel": false,
        "infoPanelId": "",
        "disableAfterClick": false,
        "loadingMask": true,
        "actionTarget":{
            "target":"paneltbar",
            "index":20
        },
        "regex":"<table[^>]*>([\\s\\S]*)<\\/table>"
    }
```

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
            "ptype":"gxp_wmsgetfeatureinfo_menu",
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

### Customize grid format to display custom fields, hide and display them
 
It's possible to configure WMSGetFeatureInfoMenu with outputGridConfig param.
Example:
```
"outputGridConfig":{
    "workspace:layer":{ //layer name
      "ignoreFields":["track_dir","orbit"], 
      "propertyNames":{"location_":"location"}, //header
      "extraFields":{"link":"<a href='http://www.geo-solutions.it/'>{location_}</a>"} 
    }
}
```
extraFields has a name and a template, template will recive feature.attributes as data.


     