# Overview

Allow login/logout through the OpenSDI session service. Also, allow GeoStore interaction using an authentication token instead of simple Basic Authentication.

### Proposed By

Mauro Bartolomeoli (mbarto)

## Assigned to Release

TBD, tentatively 1.7

## State

Choose one of: **Under Discussion**, In Progress, Completed, Rejected, Deferred

# Motivation

Currently login and all GeoStore / OpenSDI interactions are done using basic authentication.
Since we have a session service inside OpenSDI, we should use it to allow:
 * creating a session token upon login
 * use the token to interact with OpenSDI / GeoStore
 * remove the token on logout

The session token could also be used for GeoServer authkey authentication.

# Proposal

## SessionLogin plugin
A new plugin will be implemented.
This plugin will implement login / logout operations through the OpenSDI session service.
Upon login the session token will be stored into the application userDetails object.
The token will be used to authenticate following OpenSDI / GeoStore requests.
The token will be recognized by WMSSource as an authkey for GeoServer authentication.


### Launching a MapStore application in debug mode
To launch a specific application in debug mode, simply launch the command (from the root MapStore folder):

```no-highlight
ant debug -Dapplication=application_name
```

The application_name is the name of the folder containing the application files.

### Building a MapStore application
To build a specific application war, simply launch the command (from the root MapStore folder):

```no-highlight
ant war -Dapplication=application_name
```

The application_name is the name of the folder containing the application files.

# Feedback

This section should contain feedback provided by members who may have a problem with the proposal.

Tobia Di Pisa:
- Why we need the config.js file? We can't manage this internally in MapStore (i.e. defining an external templates configuration that can be used inside the core config.js)?
- I think that the buildjs.cfg should overrides single dependency blocks.

Mauro Bartolomeoli:
 I am going to investigate if both requests (that make sense) are quite simple to implement for a first release.

Lorenzo Pini:  
  The static files loading order can be changed from "MapStore first" to "Application first".  
For example, the application may want to override some original files with others with the same name.  
To enable this behaviour, the config.js of the application must be modified to check for static files into the application folder first:
```no-highlight
middleware.unshift(require("ringo/middleware/static").middleware({base: module.resolve("static")}));
```
Note the "unshift" instead of the "push"

# Backwards Compatibility



# Voting

Mauro Bartolomeoli:+1:  

Lorenzo Natali :+1: 

Lorenzo Pini: :+1:

Tobia Di Pisa:+1: