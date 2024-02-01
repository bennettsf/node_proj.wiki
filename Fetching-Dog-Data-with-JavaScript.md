# Using Dog API Endpoints to Fetch Dog Data

## Part 1

1. I began by creating a new file in my node_proj/dogAPI directory called `dogBreedList.js` which will be the main file I run with node to start the server.
2. After setting up my express server and using ``fetch('https://dogapi.dog/api/v2/breeds')`` to access the dog breeds API, I parsed the data to json, placed the breed names in an array, and was able to ``console.log()`` the list of breed names:

![breeds](https://i.imgur.com/aVuM1CV.png)

## Part 2

1. I implemented the following error handling to the above JavaScript file with a try/catch statement wrapping the fetch statement as well as a response check below it: 
```
if (!response.ok) {
     throw new Error('Network response was not okay: ' + response.status);
}
```
2. I was able to produce a string of HTML elements that I sent to the page with ``res.send()``:

![htmlstuff](https://i.imgur.com/cfzHvP6.png)

## Part 3

