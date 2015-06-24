## General Information

MapStore allows configuring some security aspects, to integrate it with existing infrastructures or using its own. In this section we will se how to configure the different options, together with the [GeoStore](https://github.com/geosolutions-it/geostore) and [OpenSDI-Manager](https://github.com/geosolutions-it/OpenSDI-Manager2) components.

## Authentication 
Both Composer and Manager allow authentication, using a Login/Logout plugin. The Manager has the plugin enabled by default, while in Composer it has to be included explicitly.

Currently, two different login protocols are supported by the existing plugins:
 * GeoStore user details service
 * OpenSDI-Manager session service

These can be combined with two different authentication systems to communicate with MapStore services
 * Basic Authentication
 * Bearer Token

### Basic configuration
Basic authentication configuration can be done editing the localConfig.js file.
```
var localConfig = {
   geoStoreBase: "http://myserver.com/geostore/rest/",
   adminUrl: "http://myserver.com/admin/",
   authenticationMethod: "token",
   sessionLogin: true,
   ...
};
```

 * **geoStoreBase:** url to commuicate with GeoStore
 * **adminUrl:** url to commuicate with OpenSDI-Manager
 * **authenticationMethod:** (basic / token) configures the authentication headers to be sent to recognized services (basically GeoStore and OpenSDI-Manager)

_Only for Manager:_ (Composer uses different plugins for different login types)
 * **sessionLogin:** (true / false) if true OpenSDI-Manager session login will be used, if false GeoStore user details service 

## Common Scenarios
In this section We will see how some basic scenario can be configured, both in Composer and Manager.

### GeoStore Login with Basic Authentication
This is the default configuration, but the less secure: username and password are sent with any request on the net, almost unencrypted.

GeoStore and OpenSDI-Manager can be used in their default configuration.

To enable this scenario in MapStore, edit localConfig.js:

```
var localConfig = {
   geoStoreBase: "http://myserver.com/geostore/rest/",
   adminUrl: "http://myserver.com/admin/",
   authenticationMethod: "basic",
   sessionLogin: false,
   ...
};
```

To enable this kind of login in Composer you can either:
 * use the automatic login template: http://myserver.com/composer/loginpage
 * configure a geostore login plugin:

```
{
    "ptype" : "gxp_geostore_login",
    "actionTarget": "paneltbar",
    "loginText": "MapStore Login",
    "reloadOnLogin": true
}
```