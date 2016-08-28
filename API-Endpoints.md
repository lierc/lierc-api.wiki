## Authentication
###`POST /auth`

```
email=example@example.com&pass=mypassword
```

Successful auth will return a `200`. A bad login will return `401` with a reason in the `error` field.

###`POST /register`
```
email=example@example.com&pass=mypassword
```

Successful registration will return a `200`. A bad registration will return a `401` with a reason in the `error` field.

###`POST /logout`

Logs a session out.

## Authenticated endpoints

All of these endpoints require a valid cookie, which can be acquired from the above two endpoints.

###`GET /auth`
Returns the current logged in user.

###`GET /connection`

Returns a list of configured connections
```json
[
  {
    "Config": {
      "Host": "irc.freenode.com",
      "Port": 6667,
      "Ssl": false,
      "Nick": "leego",
      "User":"leego",
      "Pass":"",
      "Channels":["#test1234"]
    },
    "id": "YA2cgcQemvN201SrBngYV"
  }
]
```

###`POST /connection`
Create a new connection.

Send raw `application/json` in body:
```json
{
  "Host": "irc.freenode.com",
  "Port": 6667,
  "Ssl": false,
  "Nick": "leego",
  "User":"leego",
  "Pass":"",
  "Channels":["#test1234"]
}
```

Response
```json
{
  "status": "ok",
  "id": "bdPHQIMVAydoKraFMXT6h"
}
```

###`GET /events`
Get an stream of Server-Sent-Events for all connections.

```json
{
  "Message": {
    "Command":"PING",
    "Time":1471197094,
    "Raw":"PING blolol.irc",
    "Params":["blolol.irc"],
    "Prefix":{"User":"","Server":"","Name":""}
  },
  "MessageId": 5321,
  "ConnectionID": "YA2cgcQemvN201SrBngYV"
}
```

###`GET /connection/:id`
Get information about a configured connection. Note that the `Channel` list and `Nick` _may differ from the values in Config_. This is because a user may have manually joined a channel, or had their nick changed, which would not update their saved configuration.

```json
{
  "Channels": {
    "#go-nuts":{
      "Topic":{
        "Topic":"A nice topic string",
        "User":"danderson!~dave@atlas.natulte.net",
        "Time":1455065505
      },
      "Nicks": {
        "nickname": true
      }
    }
  },
  "Config": {
    "Host": "irc.freenode.com",
    "Port": 6667,
    "Ssl": false,
    "Nick": "leego",
    "User":"leego",
    "Pass":"",
    "Channels":["#test1234"]
  },
  "Nick":"leego",
  "Id": "YA2cgcQemvN201SrBngYV"
}
```

###`DELETE /connection/:id`
Destroy a configured connection.

###`POST /connection/:id`
Send a line to the IRC server. `Content-Type` of `application/irc` if you want to be funny.

###`GET /connection/:id/channel/:channel/events/:message`
Fetch an array of logged events, starting at message ID `:message`. 100 messages will be returned, in the same format as listed above for the `/events` stream.

###`GET /connection/:id/channel/:channel/events`
The same as the above, but returns the 100 newest events. A good place to start for an empty backlog.

###`GET /preference`
A list of preferences for the current user

###`GET /preference/:preference`
Get value for a specific preference

###`POST /preference/:preference`
Store `POST` body as value for `:preference`.

###`GET /unread`

###`GET /privates`