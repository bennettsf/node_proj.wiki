## Handling Query Strings in Express

[Here is the code I used for dynamic route paths](https://github.com/bennettsf/node_proj/blob/master/express_query_strings.js)

1. I began by creating a new file in my node_proj directory called `express_query_strings.js` which will be the main file I run with node to start the server.
2. Then I setup my express server with the following code: 

    `import express from 'express'`

    `const app = express()`

    `app.set('port', process.env.PORT || 3000);`

3. Then I set up a single GET route `/get`. We are allowed to create a query in the URL after '/get' now.

4. We can then grab the query string(s) of whatever gets passed in the URL by calling `req.query`. In this instance, I'm just printing them to the console to test functionality.

5. Lastly, I add a listener to tell me when the server has started successfully upon using the `node express_query_strings.js` CLI command.

Query strings are a way to pass data to the server through the URL and are usually appended to the end of the URL They consist of key-value pairs separated by "&" and prefixed with "?".

Here's a GIF of the query in action:

!![image](https://i.imgur.com/geQDYOr.gif)