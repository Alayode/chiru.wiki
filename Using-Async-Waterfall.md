For more info on this module please go to this links below:
https://www.npmjs.com/package/async-waterfall
https://github.com/caolan/async

async is a utility module which provides straight-forward, powerful functions for working with asynchronous JavaScript. Although originally designed for use with Node.js and installable via npm install async, it can also be used directly in the browser.



I am using async.waterfall to manage multiple asynchronous operations. Here is how it works:

* Get the Show ID given the Show Name and pass it on to the next function.
* Get the show information using the Show ID from previous step and pass the new show object on to the next function.
* Convert the poster image to Base64, assign it to show.poster and pass the show object to the final callback function.

* Save the show object to database.
``JavaScript
  ``
function(){}
``




