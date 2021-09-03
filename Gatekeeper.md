# Gatekeeper

``` swift
public struct Gatekeeper 
```

## Initializers

### `init(cache:config:identifier:)`

``` swift
public init(cache: Cache, config: GatekeeperConfig, identifier: GatekeeperKeyMaker) 
```

## Methods

### `gatekeep(on:throwing:)`

``` swift
public func gatekeep(
        on req: Request,
        throwing error: Error = Abort(.tooManyRequests, reason: "Slow down. You sent too many requests.")
    ) -> EventLoopFuture<Void> 
```
