## Handling Dynamic Route Parameters in Express

[Here is the code I used for dynamic route paths](https://github.com/bennettsf/node_proj/blob/master/express_dynamic_routes.js)

1. I began by creating a new file in my node_proj directory called `express_dynamic_routes.js` which will be the main file I run with node to start the server.
2. Then I setup my express server with the following code: 

    `import express from 'express'`

    `const app = express()`

    `app.set('port', process.env.PORT || 3000);`

3. Then I set up a single route handler using a dynamic parameter as denoted by a colon, `/user/:userName`. This will ensure that whatever is passed as the username will be stored in the request parameters to be used.

4. We can then grab the string of whatever gets passed as :userName in the URL. The userName is stored in `req.param["userName"]` which we can then output in the response (shown in the GIF below).

5. Lastly, I add a listener to tell me when the server has started successfully upon using the `node express_dynamic_routes.js` CLI command.

Dynamic route paths are used to handle variable data within the URL. An example would be a blog website where each blog post had a unique ID. The URL would look something like `/blog/:postID`.

Here's a GIF of the dynamic route in action:

!![image](https://i.imgur.com/AVHTTNH.gif)