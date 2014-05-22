## Needed Files

In order to use this plugin you need to include this files in the build.cfg:

* `src/mxp/plugins/TemplateManager.js`

**NOTE: In the default configuration this is already done.**

## Plugin description

This plugin allow manage GeoStore's template resources.

# Configuration Example

You can configure it adding this plugin with this configuration:

```
    {
        "ptype": "mxp_templatemanager",
        "loginManager": "loginTool",
        "actionTarget":{
          "target": "north.tbar",
          "index": 0
        }
    }
```

The basic parameters are:

* **loginManager**: Login plugin id to get the user information