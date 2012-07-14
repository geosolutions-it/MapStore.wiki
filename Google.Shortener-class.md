class: Google.Shortener 
location: MSMUtil.js

Access Google service to shorten urls.
See also [Google Documentation](https://developers.google.com/url-shortener/v1/getting_started).

Usage example

`var shortener = new Google.Shortener({ \n
		    appid: /* PUT HERE YOUR GOOGLE API KEY */ \n
		}).failure(function(response){
	           /* CALLBACK METHOD IF SOMETHING WENT WRONG */
	        });
		});
                // async method to shorten urls
		shortener.shorten(
		     /* YOUR VERY LONG URL */,
		     function(response){
		         /* response.id  contains your short URL */
		     });`