# Using Dog API Endpoints to Fetch Dog Data: [https://github.com/bennettsf/node_proj/tree/master/dogAPI](https://github.com/bennettsf/node_proj/tree/master/dogAPI)

## Part 1: [Basic Fetch Request](https://github.com/bennettsf/node_proj/blob/master/dogAPI/dogBreedList.js)

1. I began by creating a new file in my node_proj/dogAPI directory called `dogBreedList.js` which will be the main file I run with node to start the server.
2. After setting up my express server and using ``fetch('https://dogapi.dog/api/v2/breeds')`` to access the dog breeds API, I parsed the data to json, placed the breed names in an array, and was able to ``console.log()`` the list of breed names:

![breeds](https://i.imgur.com/aVuM1CV.png)

## Part 2: [Handling Responses](https://github.com/bennettsf/node_proj/blob/master/dogAPI/dogBreedList.js)

1. I implemented the following error handling to the above JavaScript file with a try/catch statement wrapping the fetch statement as well as a response check below it: 
```
if (!response.ok) {
     throw new Error('Network response was not okay: ' + response.status);
}
```
2. I was able to produce a string of HTML elements that I sent to the page with ``res.send()``:

![htmlstuff](https://i.imgur.com/cfzHvP6.png)

## Part 3: [Displaying Detailed Breed Information](https://github.com/bennettsf/node_proj/blob/master/dogAPI/breedID.js)

1. Similar to the first two, I begin with a simple fetch/json call, however I setup a dynamic address `/dogbreeds/:dogid` and use `req.params['dogid']` to capture the client typed URL.

2. Using the URL, I can compare it with available IDs of dog breeds in our fetch request using a forEach loop. 

3. if the ID exists, I create an HTML string of the available json data and send it to the page using `res.send()`

![breedID](https://i.imgur.com/UtSvEEz.gif)

## Part 4: [Interactive Breed Selection](https://github.com/bennettsf/node_proj/blob/master/dogAPI/dogListSelect.html)

1. For this part, I decided to create my fetch requests within an HTML file as I felt it would be easier to create the elements I can could use as select options for the breed.

2. After fetching the API endpoint, I looped through each breed, creating a select option element for each one that will load when the page is reached.

3. Depending on which breed was chosen, I made a function to display the breed info as long as it was valid and part of the json data.

![breedSelect](https://i.imgur.com/suOUMli.gif)

## Part 5: Working With Dog [Groups](https://github.com/bennettsf/node_proj/blob/master/dogAPI/dogGroups.html) and [Facts](https://github.com/bennettsf/node_proj/blob/master/dogAPI/dogFacts.html)

1. I began by creating `dogFacts.html` which was easy to implement based off how the API works by retrieving a random dog fact every time the endpoint is accessed.

2. The setup uses a button that calls our anyc fetch function `fetchDogFact()`. Every time the button is pressed, a random dog fact appears:

![dogFacts](https://i.imgur.com/mACmz4U.gif)

3. Then I setup an html page to handle the dog groups API fetch. This one was a little harder to set up but I was able to produce a list of every dog group available as well as the breed IDs that align with each group:

![breedGroups](https://i.imgur.com/4WWihNH.gif)