# Adding websockets to Hanami

[Websockets](https://en.wikipedia.org/wiki/WebSocket) are not natively supported by [Hanami](http://hanamirb.org/). Fortunately, [Hanami](http://hanamirb.org/) is built conforming to the [Rack web server interface](https://rack.github.io/). This allows us to write our own [Middleware](https://en.wikipedia.org/wiki/Middleware) that can (in a way) add websocket support to [Hanami](http://hanamirb.org/).
# Requirements

- [A Hanami project](https://guides.hanamirb.org/introduction/getting-started/)
- [Iodine](https://github.com/boazsegev/iodine)

## Iodine

### What is Iodine?

All we need to know is that Iodine is a fast and powerful HTTP + Websockets server with native Pub/Sub that is also built conforming to the [Rack web server interface](https://rack.github.io/). The author of Iodine is **awesome**.

Installing Iodine is extremely easy, as you will see soon.

### What does this mean?

This means that Iodine and Hanami are compatible, implying that we can use Iodine **with** Hanami. This effectively provides us with a means of implementing our own middleware that handles websocket requests.

You will see soon why all of this Rack stuff matters.

# Rack in a nutshell

Rack defines a very simple interface. Rack compliant code must have the following three characteristics:

1. It must respond to `call`
2. The call method must accept a **single** argument 
    - This argument is typically called `env`, and it bundles all of the data about the request
3. The call method must return an array of **three** elements, in order:
    - `status` for the HTTP status code
    - `headers`
    - `body` for the actual content of the response

### This is an example of Rack compliant code:

```
class HelloWorld
  def call(env)
    [ 200, { "Content-Type" => "text/plain" }, ["Hello World"] ]
  end
end
```
You will see this come into play soon when we write our websocket Middleware.

# Middleware in a nutshell

### This is what your typical interaction looks like between Client and Rack application, ie. Client and Hanami.
![Screen Shot 2019-08-21 at 3 10 46 PM](https://user-images.githubusercontent.com/28407708/63472298-7b6c3080-c426-11e9-91c1-6c10c4cf4afd.png)

### This is what your typical interaction looks like with Middleware introduced.
![Screen Shot 2019-08-21 at 3 11 00 PM](https://user-images.githubusercontent.com/28407708/63472302-7d35f400-c426-11e9-9098-7bef897fb18c.png)

### Why?

By introducing Middleware into this flow we insert **ourselves** into the pipeline. This allows us to make decisions along the way, before the request reaches our Hanami (Rack) application.

We might want to make a decision based on the type of request being received (a websocket upgrade perhaps?).

# Let's write some code

### Install Iodine

First we need to install [Iodine](); this is as simple as adding Iodine to your Gemfile and running `bundle install`.

[Here is an example Gemfile](https://github.com/daelynj/Homerow-Brawl-Server/blob/master/Gemfile) with [Iodine](https://github.com/boazsegev/iodine)

### Important to note!

From this point onwards you must execute your Hanami application from the command line by typing `iodine` or `bundler exec iodine`.

You can specify things like:

- port: `iodine -p 4003`
- threads / workers: `iodine -t 16 -w 4`

## Implement the Middleware

Based off of [Hanami's documentation for adding middleware](https://guides.hanamirb.org/projects/rack-middleware/) we need to do just that. Unfortunately this documentation doesn't go very far, so we will work through the rest.

1. Create a folder in your project's `/lib/` folder named `/lib/middleware`.
    - This isn't necessary but why not be organized.
2. Create a file in `/lib/middleware`, we'll call it `connection.rb`
```
module Websocket
  class Connection
    # we will add things here don't worry!
  end
end
```
3. Add this file as Middleware in your `/config/environment.rb` file like this:
```
require_relative '../lib/middleware/connection'

Hanami.configure do
  middleware.use Websocket::Connection

  ...
  # lots of stuff down here
  ...
end
```

### Important to note!

The `middleware.use` and `.use` methods create an **ordered nested chain**.

This is important to note, by example:

Any User Authentication Middleware should probably be placed before the websocket middleware to guarantee that only authenticated users are able to open a connection and send / receive data.

### Writing the Middleware

Remember, we are writing Rack compliant code, so we need our middleware to look like this:
```
module Websocket
  class Connection
    def initialize(app)
      @app = app
    end

    def call(env)
      @app.call(env)
    end
  end
end
```
### What is this doing? 

Well, when your Hanami application is spun up, the Middleware will be injected into the pipeline and will be given a reference to the Rack handler for your Hanami app that we will call `app`.

Remember this also has to conform to the Rack spec.

All future requests that pass through your Middleware will use your `#call` method; remember your call method has to take `env` as a parameter.

Now with `@app.call(env)` what we are saying is "continue on through to our Hanami application."

### Why?

You must see by now that we have injected ourselves into the pipeline and can start interacting with the request!

### env

Let's take a look at the `env` parameters from a regular HTTP GET request real quick.
```
=> {"rack.upgrade?"=>nil,
    "rack.upgrade"=>nil,
    ...
    "REQUEST_METHOD"=>"GET",
    ...}
```
Now let's take a look at the `env` parameters from a websocket request.
```
=> {"rack.upgrade?"=>:websocket, 
    "rack.upgrade"=>nil, 
    ...
    "REQUEST_METHOD"=>"GET",
    ...
    "HTTP_UPGRADE"=>"websocket",
    "HTTP_SEC_WEBSOCKET_VERSION"=>"13",
    "HTTP_SEC_WEBSOCKET_KEY"=>"vOzvoMWKMH49R6NB9VViBA==", 
    "HTTP_SEC_WEBSOCKET_EXTENSIONS"=>"permessage-deflate; client_max_window_bits"
    ...}
```
Woah websocket stuff!

At this point, if we weren't using Iodine, you would not be able to do any of this.

## Now what?

Well, now we can use this new information. Let's write some more code.
1. Create a file in `/lib/middleware` called `controller.rb`
```
module Websocket
  class Controller
    # we will add things here don't worry!
  end
end
```
2. Now let's make some modifications to `/lib/middleware/connection.rb`
```
require './lib/middleware/websocket/controller'

module Websocket
  class Connection
    def initialize(app)
      @app = app
      @controller = Controller.new
    end

    def call(env)
      if env['rack.upgrade?'.freeze] == :websocket
        env['rack.upgrade'.freeze] = @controller
        return [200, {}, []]
      end

      @app.call(env)
    end
  end
end
```
What we have basically done is highjack incoming websocket upgrades and attach our `Controller` class to the requests.

We are saying:
* "if this is a websocket request, use this `Controller` and return `200 OK`" (per the Rack spec)
* "otherwise, continue on to the Hanami app `@app.call(env)`

We have effectively routed incoming websocket upgrades elsewhere!

## Finally, implement the Controller

This is another place where Iodine comes in magnificently.

All subsequent websocket traffic from a given connection will be routed to the `Controller`.

Iodine provides a handful of methods for websockets also found in its documentation in a handful of places.

They are as follows:
```
module Websocket
  class Controller
    def on_open(connection)
      # this will get hit after you attach your Controller to a request
    end

    def on_message(connection, data)
      # this will get hit when your client sends a message via the websocket
    end

    def on_drained(connection)
      # this will get hit when the the connection.write buffer becomes empty
    end

    def on_shutdown(connection)
      # this will get hit when you close down the websocket connection from the server
    end

    def on_close(connection)
      # this will get hit when a websocket connection gets closed from the client
    end
  end
end
```
From this point forward you are free to do whatever you would like to do with your new websocket Middleware.

The [Homerow Brawl Server](https://github.com/daelynj/Homerow-Brawl-Server) is an example of what has been achieved here.

## You need to know

You are going to have to look at Iodine documentation to utilize the `connection` parameter above to start influencing your websocket connections. [This can be found here](https://www.rubydoc.info/github/boazsegev/iodine/master/Iodine/Connection)

# What now?

Given the above information, we can really start to use Iodine in magnificent ways.

Right away we can see by the [connection documentation](https://www.rubydoc.info/github/boazsegev/iodine/master/Iodine/Connection) that you can access the same `env` as before that we were interacting with in the `connection.rb` file.

It's important to note that most (or all) of the HTTP data is still available through the `connection.env` variable. And since the `env` variable is a writable Hash, it could also be used to store a connection's specific state.

Example use of the Iodine `connection` parameter:

In the [Homerow Brawl Server](https://github.com/daelynj/Homerow-Brawl-Server/blob/master/lib/middleware/websocket/controller.rb) `controller.rb` file and subsequent files, we do a few things with this.

1. We grab the URL path info of an incoming connection:

`room_id = connection.env['PATH_INFO']`

2. We `subscribe` that connection to the room it's trying to join:

`connection.subscribe "#{room.id}"`

3. We `write` a message to that connection:

`connection.write('hello!')`

4. We `publish` a message to the whole room:

`connection.publish "#{room_id}", "#{'hello!'}"`

# Credits

Thank you to the Author of Iodine, [boazsegev](https://github.com/boazsegev) on GitHub, who was a great help providing insight on many of the issues I faced while developing the [Homerow Brawl Server](https://github.com/daelynj/Homerow-Brawl-Server).

## Sources

Linked all throughout this write-up.

extras:
[https://thoughtbot.com/upcase/videos/rack](https://thoughtbot.com/upcase/videos/rack)