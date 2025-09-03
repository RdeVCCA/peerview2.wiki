On cPanel some work has to be done to get everything set up.

In cPanel, there is an option to set up a Node.js app. This is what we use to run the server script (the JS file that sets up the server).

Upon clicking on it, you can make a new Node.js app. This involves
- selecting the Node.js version (this project is using 22.16.0 even when the recommended one is 18.20.8, this is because Node 18 has reached End of Life)
- specifying where your server script is in the filesystem
- where your deployment folder is

If the deployment folder has a `package.json`, you get clickable buttons to perform `npm install` and run `npm run` scripts defined in your `package.json`. 

> [!CAUTION]
> For this project, **DO NOT** start the server by running `npm run start` in cPanel! This has been known to not work and has the potential to cause massive problems (like spawning processes until it hits the processes limit). Instead, just deploy using Github Actions and restart the server. The `npm run` commands should **ONLY be used LOCALLY**.

In more detail, what this actually does is that it makes a Node.js process using something called "Phusion Passenger". It's basically an app that lets you run Python, Node.js and Ruby servers. It's stated in Passenger documentation (https://www.phusionpassenger.com/library/indepth/nodejs/reverse_port_binding.html) that Passenger will hook onto the first `listen()` called on a `http.Server` object. This means that Passenger will automatically make sure your test code with `app.listen(whatever_port, () => {})` also works in production.