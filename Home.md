# What is Subscriddit?
It's a little app that adds the functionality of subscribe to submissions on Reddit, so you get notified when new comments are posted on any of your subscribed threads.
It's started as an extension for browsers, but that's mean that will work only when the browser is running on, and also that's mean the notifications would be show only on desktop (not through phone option).

## Actual system
The approach changed, and right now it works as an app that works as a server to interact through the main extension. But, the server app (the core of Subscriddit) has an API to work on so anyone could implement this using another extension (your own one or a third party), even scripts or whatever. The important part is: it's a little server free to use through others methods.

[Here you can see the 'journey' that got me to the actual system.](/) What I tried and why not worked.

## How does it work
The `server`, the heart of Subscriddit its and small application that run checking for new comments on the submissions saved on a lightweight database. Those submissions are added through a `client` petition. The server detects new comments on those submissions and send a notification to the available and enabled `clients`.

There is an official Subscriddit client: it's an extension for browsers that interact with the server.

## The 'client' side
The `client` get the basic submission data to work on (submission ID, number of comments, title and subreddit). Then it can interact with the server with that info ready. Also, it is added a timestamp (named `checked`) of that moment when the `client` got that info. That's all the info the `server` needs to accept a request to subscribe to that submission.

## The 'server' side
It handles petitions from the `client`, those are:
 - Request status of a submission (if you are subscribed to it or not)
 - Request all subscriptions in database since a given time
 - Request to add a subscription (make a record in the database with that submission info)
 - Request to unsubscribe from a subscription (removes a submission from the database)
 - Update server settings (timings, priorities, port number, notifications options, etc)

## Server connection
It does use WebSocket to communicate the `client` with the `server`. But also can be through HTTP requests (REST), it has to be enabled (it's disabled by default).

Notifications are sent to all active WebSocket clients connected. Also, can be sent through IFTTT WebHooks (and get notified on Telegram, as an example).

# Subscriddit API
You can check how it does work [over here](https://github.com/thepante/subscriddit/wiki/API) and implement it with your own ideas, why not, or even better: contributing to fix/improve it.