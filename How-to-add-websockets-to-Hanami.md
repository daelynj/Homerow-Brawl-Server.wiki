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

## Rack in a nutshell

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

## Middleware in a nutshell

Add images here