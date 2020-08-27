# What is Subscriddit?
It's a little app that adds the functionality of subscribe to submissions on Reddit, so you get notified when new comments are posted on any of your subscribed threads. Even works without having a Reddit account (doesn't rely on user identification/information).

## Actual system
This started as an extension for browsers, but that's mean that it only works when the browser is running on, and also that the notifications would be available only in the same device.

The approach changed, right now it is an app that works as a server to interact through (mainly) an extension. But, the server app (the heart of Subscriddit) has an API to work on so anyone could implement this using another extension (your own or a third party one), even scripts or whatever you can implement on your device (which isn't required to be the same where the `server` is running on). The important part is that this is a little server which is free to implement through others methods.

## How does it work
The `server`, the heart of Subscriddit its and small application that run checking for new comments on the submissions saved on a lightweight database. Those submissions are added through a `client` petition. The server detects new comments on those submissions and send a notification to the available `clients`.

There is a Subscriddit client which is an extension for browsers that interact with the server. But you can implement your own method (see the API).

## The 'client' side
The `client` get the basic submission data to work on (submission ID, number of comments, subreddit and title). Also, it adds a record of the time of when the client got that data (see the API to know why). With that info, the `client` can interact with the `server`. That's all the `server` needs to accept a request to subscribe to a submission.

## The 'server' side
It handles petitions from the `client`, whose can be:
 - Request status of a submission (if you are subscribed to it or not)
 - Request all subscriptions in database since a given time
 - Request to add a subscription (make a record in the database with that submission info)
 - Request to unsubscribe from a subscription (removes a submission info from the database)
 - Update server settings (timings, priorities, port number, notifications options, etc)

## Server connection
It does use WebSocket to communicate the `client` with the `server`. But also can work through HTTP petitions, an option which has to be enabled (it's disabled by default).

Notifications are sent to all active connected WebSocket clients. Also, can be sent through IFTTT WebHooks (to get notified as a message on Telegram, for example).

# Subscriddit API
You can check how it does work [over here](https://github.com/thepante/subscriddit/wiki/API) and implement it with your own ideas, or why not?: contributing to fix/improve it.