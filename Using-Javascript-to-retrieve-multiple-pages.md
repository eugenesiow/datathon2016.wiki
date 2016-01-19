This tutorial continues from the previous where we have scraped data.sparkfun.com for a list of names and ids of things. We now want to get the latest update for each thing in that list using javascript. This is a fast and easy to setup method although we might sometimes run into cross-site-scripting (X-Origin) errors.

##The Javascript Code

The javascript code and environment to run it can be found on jsfiddle [here](https://jsfiddle.net/eugenesiow/q1dfha47/). Remember to paste the array that you retrieved from your previous tutorial into the `var things`.

```javascript
$(document).ready(function() {
	var things = ;//paste the array that you retrieved from the previous tutorial here

  for(var i in things) {
  	(function(i) { //this is a javascript closure which ensures that our success callback retrieves the correct id and name from the things array.
    	$.ajax({
            url: 'https://data.sparkfun.com/output/'+things[i].id+'/latest.json', 
            crossDomain: true, //this is to prevent X-origin errors
            dataType: "json",
            success: function(data){
              var result = {'name':things[i].name,'id':things[i].id,'content':data[0]};
              $('#results').append(JSON.stringify(result));
              $('#results').append('<br>');
            }
      });
  	})(i);
  }
});
```

##The HTML code

```html
<div id="results"></div>
```

##What is Next?

In the next workshop, we will learn how to clean and prepare data.