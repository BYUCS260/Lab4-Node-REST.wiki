# Hints for getting your RESTful Node.js service working

In this lab you are asked to create a REST service that will return a list of cities that begin with a given prefix.  It should function in the same way as the <a href="http://bioresearch.byu.edu/cs260/jquery/getcity.cgi?q=P">service </a> you used for  <a href="https://github.com/BYUCS260/Vue-REST">"Avtivity V0: Vue-Rest"</a>:
```
[
{"city":"Price"},
{"city":"Providence"},
{"city":"Provo"}
]
```
You ought to break this lab up into the following pieces:

1. Create a basic server using <a href="http://expressjs.com/">express</a> that will do static files **This is done for you by the express generator, and is included in the code your github classroom repository has**
1. Create a route for the getcity service
1. Read the file to get the list of cities
1. Find the cities that have the prefix given in the URL
1. Send the JSON response back

If you dont have node.js working from the learning activities, then you will need to get <a href="https://nodejs.org">Node.js installed</a> and operating on your server, along with express.

The following steps may help you in implementing your node.js service using express: 

1. Create a basic server using <a href="http://expressjs.com/">express</a> that will do static files
1. Once you've got node and express installed on your server, it is very simple to get a basic server running. Change to the directory/folder you want to put your node lab folder in and then run the following commands: **If you're doing this right and you're working from your github classroom repository, the `express [foldername] -ejs` command was already run for you. So, your `git clone` would replace that.**

```bash
      express [foldername] -ejs
      cd [foldername]
      npm install
```
If you get an error when you run "express poki", you may need to change your node version.  Try moving to the Long Term Support version (16.13.0) with
<pre>
nvm install 16.13.0
</pre>
3. Those steps will run an express command to create the standard express directory set up, with most of the folders you'd need in a typical project. You can now start your server with the command:
```
    export PORT=3000
    npm start
```
4. Once you've started it, you can see what's currently being served by going to:
```
    [ServerURL]:3000/
```
5. Alright, so now you have a basic server... but what is it serving? Well, your server is defined in app.js, but that's pretty complicated and doesn't need to really be messed with for this simple introduction - the main things we'll be using are the public, routes, and views folders. 

Now you'll want to adjust your routes so that your front-end is what is served when [SERVERURL]:3000/ is called.
First, open up 'routes' and then 'index.js'
This page utilizes the express router set of functions, and so you'll need to edit the '/' route
So, copy your index.html and script.js file from <a href="https://github.com/BYUCS260/Vue-REST">"Activity V3: Vue with REST Calls"</a> to the '[foldername]/public' folder
Then, replace the res.render line with:

```javascript
    res.sendFile('index.html', { root:  'public' });
```

##### Create a route for the getcity service

Now you need to create a new route for a GET request.
After your GET home page route, add 

```javascript
  router.get('/getcity',function(req,res,next) {
    console.log("In getcity route");
  });
```
      
Start your server with <strong>npm start</strong> and then go to [SERVERURL]:3000/getcity and you should get the console.log in your terminal

  
**Note: All following steps will be inside that getcity GET route**

#### Read the file to get the list of cities

Now you'll need to add another module to help with reading the file. So, add:

```javascript
  var fs = require('fs');
```

Right after you require express.
Once you've got that, you'll need to flesh out your getcity route to serve the file. But, first, download the <a href="http://bioresearch.byu.edu/cs260/node/cities.dat.txt">"cities.dat.txt"</a> file. Put that inside your 'routes' folder for ease of access.
Once you've got those you can use the following to read the data in the file:

```javascript
fs.readFile(__dirname + '/cities.dat.txt',function(err,data) {
  if(err) throw err;
  var cities = data.toString().split("\n");
  for(var i = 0; i < cities.length; i++) {
    console.log(cities[i]);
  }
});
```
  
#### Find the cities that have the prefix given in the URL

Now you need to be able to search for specific cities that being with a certain prefix. So, we'll use a <a href="http://www.w3schools.com/jsref/jsref_obj_regexp.asp">regular expression</a> to do that using the '^' character.

```javascript
var myRe = new RegExp("^" + req.query.q);
console.log(myRe);
```
        
Next you'll want to use that RegEx to search the array of cities that is returned from reading the file. So, inside your for loop, change it to:
          
```javascript
var result = cities[i].search(myRe);
if(result != -1) {
  console.log(cities[i]);
}
```
  
#### Send the JSON response back
Now you need to store those cities inside a JSON array to send back like so:

```javascript
var jsonresult = [];
for(var i = 0; i < cities.length; i++) {
  var result = cities[i].search(myRe); 
  if(result != -1) {
    console.log(cities[i]);
    jsonresult.push({city:cities[i]});
  } 
}   
console.log(jsonresult);
```
        
  Run that to make sure it works, then you can take off your console.logs and add this line at the end (after your for loop is done) to finish it off:
          
```
res.status(200).json(jsonresult);
```
  
Finally, test it with the index.html and script.js from <a href="https://github.com/BYUCS260/Vue-REST">"Avtivity V0: Vue-Rest"</a>  (if you haven't this entire time), by simply changing the url from the previous REST service to yours (which can simply be 'getcity?q=' if your index.html is in the public folder).

``` 
var url = "getcity.cgi?q=" + this.prefix;
fetch(url) ...
```
