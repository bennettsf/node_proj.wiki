## Implementing Regular Expressions in Express Route Paths

[Here is the code I used for conditional routing](https://github.com/bennettsf/node_proj/blob/master/express_conditional_routing.js)

1. I began by creating a new file in my node_proj directory called `express_regex.js` which will be the main file I run with node to start the server.
2. Then I setup my express server with the following code: 

    `import express from 'express'`

    `const app = express()`

    `app.set('port', process.env.PORT || 3000);`

3. Then I set up a single route handler using regex, `/user(name)?`. This will ensure that using either `/user` and `/username` will achieve the same response.

4. Lastly, I add a listener to tell me when the server has started successfully upon using the `node express_regex.js` CLI command.

Using regular expressions in route paths allows for more flexible and dynamic route matching patterns and has many other uses such as URL validation.

Here's a GIF of the regex route in action:

![conditionalGIF](https://i.imgur.com/cQ3Blpc.gif)