# GatekeeperMiddleware

Middleware used to rate-limit a single route or a group of routes.

``` swift
public struct GatekeeperMiddleware: Middleware 
```

## Inheritance

`Middleware`

## Initializers

### `init(config:keyMaker:error:)`

Initialize a new middleware for rate-limiting routes, by optionally overriding default configurations.

``` swift
public init(config: GatekeeperConfig? = nil, keyMaker: GatekeeperKeyMaker? = nil, error: Error? = nil) 
```

#### Parameters

  - config: Override `GatekeeperConfig` instead of using the default `app.gatekeeper.config`
  - keyMaker: Override `GatekeeperKeyMaker` instead of using the default `app.gatekeeper.keyMaker`
  - config: Override the `Error` thrown when the user is rate-limited instead of using the default error.

## Methods

### `respond(to:chainingTo:)`

``` swift
public func respond(to request: Request, chainingTo next: Responder) -> EventLoopFuture<Response> 
```
