<font color="red">**WARNING: don't use this class because of a related pending [issue](https://github.com/geosolutions-it/mapstore/issues/4).**</font>

Class: Google.Shortener 

location: MSMUtil.js

requires: Ext Js

Access Google service to shorten urls.
See also [Google Documentation](https://developers.google.com/url-shortener/v1/getting_started).

### Cross browser calls

This component makes cross browser calls because it relies on an external rest service. The current implementation uses the HttpProxy developed by GeoSolutions. Hence, you need to add Google url to proxy config file _proxy.properties_.

* Add _www.googleapis.com_ to _hostnameWhitelist_,
* Add _(.*google.*)_ (or another regexp) to _reqtypeWhitelist.fdh_,
* Redeploy _http_proxy_, if necessary.

### Usage examples

```javascript
var shortener = new Google.Shortener({ 
		    appid: /* PUT HERE YOUR GOOGLE API KEY */ 
		}).failure(function(response){
	           /* CALLBACK METHOD IF SOMETHING WENT WRONG */
	        });
		});
                // async method to shorten urls
		shortener.shorten(
		     /* YOUR VERY LONG URL */,
		     function(response){
		         /* response.id  contains your short URL */
		     });
```

### Correction Proposal on [issue](https://github.com/geosolutions-it/mapstore/issues/4):

Aparently the problem is on SSLException, http_proxy, in JDK 1.6 and since is not possible to update do JDK 1.7 the proposed correction should be:

1. Check if there is any workaround over the SSL validation and use it mantaining the SSL validation

or

2. Try to override the SSL validation in order to bypass the SSL validation
