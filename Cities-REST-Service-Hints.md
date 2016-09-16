# Hints for getting your RESTful Node.js service working
In this lab you are asked to create a REST service that will return a list of cities that begin with a given prefix.  It should function in the same way as the <a href="https://students.cs.byu.edu/~clement/CS360/ajax/getcity.cgi?q=P">service </a> you used for the jquery lab:
```
[
{"city":"Price"},
{"city":"Providence"},
{"city":"Provo"}
]
```
You ought to break this lab up into the following pieces:

1. Create a basic server using <a href="http://expressjs.com/">express</a> that will do static files
1. Create a route for the getcity service
1. Read the file to get the list of cities
1. Find the cities that have the prefix given in the URL
1. Send the JSON response back

If you are working with the AWS EC2 MEAN Bitnami image, you already have node. If you are working on another server, then you will need to get <a href="https://nodejs.org">Node.js installed</a> and operating on your server, along with express (another server will also work, but it will probably be easier if you use AWS, and the TAs can help with AWS).

The following steps may help you in implementing your node.js service using express: 

1. Create a basic server using <a href="http://expressjs.com/">express</a> that will do static files
  <ol>
  1. Once you've got node and express installed on your server, it is very simple to get a basic server running. Change to the directory/folder you want to put your node lab folder in and then run the following commands: **If you're doing this right and you're working from your github classroom repository, the `express [foldername] -ejs` command was already run for you. So, your `git clone` would replace that.**

            ```
                  express [foldername] -ejs
                  cd [foldername]
                  npm install
            ```
  1. Those steps will run an express command to create the standard express directory set up, with most of the folders you'd need in a typical project. You can now start your server with the command:

            ```
                npm start
            ```
  1. Once you've started it, you can see what's currently being served by going to:

            ```
                [ServerURL]:3000/
            ```
  1. Alright, so now you have a basic server... but what is it serving? Well, your server is defined in app.js, but that's pretty complicated and doesn't need to really be messed with for this simple introduction - the main things we'll be using are the public, routes, and views folders. 

1. Now you'll want to adjust your routes so that your weather front-end is what is served when [SERVERURL]:3000/ is called
  <ol>
  1. First, open up 'routes' and then 'index.js'
  1. This page utilizes the express router set of functions, and so you'll need to edit the '/' route
  1. So, copy your weather.html file to the '[labfoldername]/public' folder
  1. Then, replace the res.render line with:

          ```
             res.sendFile('weather.html', { root:  'public' });
          ```

1. Create a route for the getcity service
  <ol>
  1. Now you need to create a new route for a GET request.
  1. After your GET home page route, add 
        ```
          router.get('/getcity',function(req,res,next) {
            console.log("In getcity route");
          });
        ```
      
  1. Start your server with <strong>npm start</strong> and then go to [SERVERURL]:3000/getcity and you should get the console.log in your terminal

  
**Note: All following steps will be inside that getcity GET route**

1. Read the file to get the list of cities
    <ol>
    1. Now you'll need to add another module to help with reading the file. So, add:
          ```
            var fs = require('fs');
          ```
          Right after you require express.
    1. Once you've got that, you'll need to flesh out your getcity route to serve the file. But, first, download the <a href="http://bioresearch.byu.edu/cs260/node/cities.dat.txt">"cities.dat.txt"</a> file. Put that inside your 'routes' folder for ease of access.
    1. Once you've got those you can use the following to read the data in the file:
          ```
          fs.readFile(__dirname + '/cities.dat.txt',function(err,data) {
            if(err) throw err;
            var cities = data.toString().split("\n");
            for(var i = 0; i < cities.length; i++) {
              console.log(cities[i]);
            }
          });
          ```
  
1. Find the cities that have the prefix given in the URL
    <ol>
    1. Now you need to be able to search for specific cities that being with a certain prefix. So, we'll use a <a href="http://www.w3schools.com/jsref/jsref_obj_regexp.asp">regular expression</a> to do that using the '^' character.
          ```
          var myRe = new RegExp("^" + req.query.q);
          console.log(myRe);
          ```
        
    1. Next you'll want to use that RegEx to search the array of cities that is returned from reading the file. So, inside your for loop, change it to:
          ```
          var result = cities[i].search(myRe);
          if(result != -1) {
            console.log(cities[i]);
          }
          ```
  
1. Send the JSON response back
  <ol>
  1. Now you need to store those cities inside a JSON array to send back like so:

        ```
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
        
  1. Run that to make sure it works, then you can take off your console.logs and add this line at the end (after your for loop is done) to finish it off:
          ```res.status(200).json(jsonresult);```
  
1. Finally, test it with your weather.html (if you haven't this entire time), by simply changing the url from Dr. Clement's service to yours (which can simply be '../getcity?q=' if your weather.html is in the public folder).
  