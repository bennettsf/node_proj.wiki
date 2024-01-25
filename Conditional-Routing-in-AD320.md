## Implementing Conditional Routing in an Express NodeJS Server

[Here is the code I used for conditional routing](https://github.com/bennettsf/node_proj/blob/master/express_conditional_routing.js)

1. I began by creating a new file in my node_proj directory called `express_conditional_routing.js` which will be the main file I run with node to start the server.
2. Then I setup my express server with the following code: 

    `import express from 'express'`

    `const app = express()`

    `app.set('port', process.env.PORT || 3000);`

3. Then I set up two different route handlers for the route `/foo`

4. Lastly, I add a listener to tell me when the server has started successfully upon using the `node express_conditional_routing.js` CLI command.

The first route will use the function `next()` to use the next route of `/foo` but only after a random check using `Math.round(Math.random())` within an if statement. This will give roughly a 50/50 chance of changing the route to the next one as shown in `express_conditional_routing.js`.

Here's a GIF of the conditional route in action:

![conditionalGIF](https://i.imgur.com/zeEyu32.gif)