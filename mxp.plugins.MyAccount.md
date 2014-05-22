## Needed Files

In order to use this plugin you need to include this files in the build.cfg:

* `src/mxp/plugins/MyAccount.js`

**NOTE: In the default configuration this is already done.**

## Plugin description

This plugin allow shows account information of logged user.

# Configuration Example

You can configure it adding this plugin with this configuration:

```
    {
        "ptype": "mxp_myaccount",
        "loginManager": "loginTool",
        "actionTarget":{
          "target": "north.tbar",
          "index": 1
        }
    }
```

The basic parameters are:

* **pluginId**: Id of this plugin (to be referenced by other plugins)