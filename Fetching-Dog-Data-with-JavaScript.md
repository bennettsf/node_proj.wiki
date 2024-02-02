# Using Dog API Endpoints to Fetch Dog Data

## Part 1: [Basic Fetch Request](https://github.com/bennettsf/node_proj/blob/master/dogAPI/dogBreedList.js)

1. I began by creating a new file in my node_proj/dogAPI directory called `dogBreedList.js` which will be the main file I run with node to start the server.
2. After setting up my express server and using ``fetch('https://dogapi.dog/api/v2/breeds')`` to access the dog breeds API, I parsed the data to json, placed the breed names in an array, and was able to ``console.log()`` the list of breed names:

![breeds](https://i.imgur.com/aVuM1CV.png)

## Part 2: Handling Responses

1. I implemented the following error handling to the above JavaScript file with a try/catch statement wrapping the fetch statement as well as a response check below it: 
```
if (!response.ok) {
     throw new Error('Network response was not okay: ' + response.status);
}
```
2. I was able to produce a string of HTML elements that I sent to the page with ``res.send()``:

![htmlstuff](https://i.imgur.com/cfzHvP6.png)

## Part 3: Displaying Detailed Breed Information

1. Similar to the first two, I begin with a simple fetch/json call, however I setup a dynamic address `/dogbreeds/:dogid` and use `req.params['dogid']` to capture the client typed URL.

2. Using the URL, I can compare it with available IDs of dog breeds in our fetch request using a forEach loop. 

3. if the ID exists, I create an HTML string of the available json data and send it to the page using `res.send()`

![breedID](https://i.imgur.com/UtSvEEz.gif)
