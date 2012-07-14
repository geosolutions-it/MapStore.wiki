Class: Google.Shortener 

location: MSMUtil.js

requires: Ext Js

Access Google service to shorten urls.
See also [Google Documentation](https://developers.google.com/url-shortener/v1/getting_started).

Usage example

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