## Introduction

This plugin allows you to interact with the catalogs that comply with the standard CSW - Catalog Service for the Web using the [Metadata Explorer](https://github.com/geosolutions-it/mapstore/wiki/Metadata-Explorer), an indipendent JavaScript component of MapStore.

## Needed Files

Include in buildjs this file:

* `gxp/src/script/plugins/MetadataExplorer.js`

## Configuration Example
This plugin can be configured as **outputTarget** that as **actionTarget**
### OutputTarget configuration
`
    "customPanels":[
        {
            "xtype": "panel",
            "title": "Metadata Explorer",
            "iconCls": "csw-viewer",             
            "border": false,
            "id": "south",
            "region": "south",
            "layout": "fit",
            "split":true,
            "height": 330,
            "collapsed": true,
            "collapsible": true,
            "ctCls": "south-panel",
            "header": true
        }
    ]`