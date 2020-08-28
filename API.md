# Client side labor
The `server` works with data that the `client` collected. So the `client` has to catch this info:
 - `id` - Submission unique ID
 - `num_comments` - Number of comments at the time
 - `sub` - Subreddit name
 - `title` - Submission's title
 - `checked` - A timestamp of when that info got collected

Which looks like this:
```javascript
{
  id: String,
  num_comments: Number,
  sub: String,
  title: String,
  checked: Number
}
```

The server doesn't require all the data on every request, but only to make a new subscription.

# Available server requests and responses
Each request to the server would give a response. Excepting a `subscriptions` request, the rest would give a `status` response.
### `status` response
```javascript
{ status: Boolean }
```
It's the actual subscription status (after processing the request). So if you send a request to remove a subscription: you should get a response of `status` with value `false` because that is its status after removing it.

### `subscriptions` response
```javascript
{ subscriptions: Array }
```

It gives you back the subscriptions which are made since the given timestamp. For example, if you send *as timestamp* the value `0`, you would get all the subscription in database. As for example, here is a response with only two subscriptions:
```javascript
{
  "subscriptions": [
    {
      "id": String,
      "num_comments": Number,
      "sub": String,
      "title": String,
      "checked": Number,
      "time": Number
    },
    {
      "id": String,
      "num_comments": Number,
      "sub": String,
      "title": String,
      "checked": Number,
      "time": Number
    }
  ]
}
```
Notice how there's a *new* value for the client (because it's added by the server) which is the `time`. That new key is the timestamp of the moment of subscription.

## Make a new subscription
To subscribe to a submission you have to send to the server its data under an `add` key:
```javascript
{
  add: {
    id: String,
    num_comments: Number,
    sub: String,
    title: String,
    checked: Number
  }
}
```

## Remove a subscription
To unsubscribe from a submission you have to send to the server an `id` as value for a `remove` key:
```javascript
{ remove: String }
```

## Get status of a submission
To check the subscription status of a thread, you have to send an `id` as value for a `status` key:
```javascript
{ status: String }
```

## Get subscriptions
To get subscriptions info from the server, you have to send a `subscriptions` key with a timestamp as value. Such timestamp should be the time since you want to get the subscriptions from:
```javascript
{ subscriptions: Number }
```

# Examples
## Making a new subscription
We send the submission info under `add` key:

```javascript
{
  add: {
    id: "gs5mmy",
    num_comments: 16,
    sub: "r/goldenretriever",
    title: "A young Lou, probably being told what not to do in the house.",
    checked: 1598570080
  }
}
```
We would get a `status` response:
```javascript
{ status: true }
```
It is `True` because the process got successfully so the response to the question "I'm subscribed to it?" its now "true".

## Checking a status
If we want to know the status of subscription to a submission, we send its `id`:
```javascript
{ status: "gs5mmy" }
```
Which if we are subscribed to it, the response would be:
```javascript
{ status: true }
```
Note how both uses a `status` key but the client value should be an `id` while the server response is a boolean answering the question of *"I'm subscribed to this one?"*. It does not gives you back the `id` because the `client` knows about which submission is talking about.

# Additional available 'origin' key
The requests can be sent with an additional `origin` key to keep a note about from *where* internally the `client` is asking that info. If that key is present, the `server` would give back the response with that info too.

Why that? In browsers extensions for example, you can handle the communication between `content.js` and `background.js` in different ways. One of them is sending a message from the `background` to a specific tab. That tab number id could be the `origin` value (this is the way the Subscriddit extension works). So when the `background` got the response from the server, it knows where to send the message back.

That's the approach in the Subscriddit extension, but could be different (without the need of keep an "origin" info). That's up to the `client` developer choice or needs.

For example, the Subscriddit extension sends this request to check a subscription status:
```javascript
{ status: "gs5mmy", origin: 7 }
```
That means that the tab with id `7` it's the one asking the `background` to request the status of that submission. The response would be:
```javascript
{ status: true, origin: 7 }
```
So now `background` knows that has to send the response from the server to the tab with id `7`.

# HTTP server specific
Instead of WebSocket you can interact with the server through plain HTTP requests. The information the `server` requires for adding a new subscription it's the same. The responses from the server are the same too. The difference is the protocol used.

For adding a subscription it has to be sent using a `POST` method, but for the rest we use `GET` requests even for the `remove` one (I know, sounds *dirty* to remove something using GET but for simplicity I decided to keep it like that).

So except for `add`, we use the `GET` method. For example to get a status: `GET /status/id`.

### Make a new subscription
To subscribe to a submission you have to send to the server its data under an `add` key:
```http
POST http://localhost:3000/
Content-Type: application/json
```
With its body:
```javascript
{
  add: {
    id: String,
    num_comments: Number,
    sub: String,
    title: String,
    checked: Number
  }
}
```

### Remove a subscription
```http
GET http://localhost:3000/remove/gs5mmy
```

### Get status of a submission
```http
GET http://localhost:3000/status/gs5mmy
```

### Get subscriptions
```http
GET http://localhost:3000/subscriptions/1598570080

```

# Handling notifications
## Through WebSocket
The notifications would be sent to all active connected WS clients. A notification object look like this:
```javascript
{
  title: String,
  author: String,
  content: String,
  link: String
}
```
 - `title` - submission's title
 - `author` - comment author username
 - `content` - comment itself, its content as plain string
 - `link` - permalink to that comment

## Through IFTTT
We can use IFTTT WebHooks to send the notification. The notification can be sent *pre-formated* or without format.
 - pre-formated: (default) sends a string with HTML tags ready to render its content
 - without format: sends each value to use as the `client` wants to

### Pre-formated
We can set up IFTTT to send it to a Telegram chat (as an example). With pre-formated option it will receive all the notification data (title, author, content, link).

The notification would be sent in a string containing this structure:
```html
<a href="permalink">title</a>
<br>content<br>
<code>---</code>
<br>
<code>author</code>
```

### Without format
This option cannot send all the data because of IFTTT limitations to get values, I don't know why it is like this, but it is... So it's limited to 3 values, which are:
```javascript
{
  value1: title,
  value2: content,
  value3: permalink
}
```
I hope to found a workaround about this. Because this way we are losing the `author` key. That's bad, we lose `client` side freedom to interpret that data.