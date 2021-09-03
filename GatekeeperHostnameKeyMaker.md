# GatekeeperHostnameKeyMaker

Uses the hostname of the client to create a cache key.

``` swift
public struct GatekeeperHostnameKeyMaker: GatekeeperKeyMaker 
```

## Inheritance

[`GatekeeperKeyMaker`](./GatekeeperKeyMaker)

## Methods

### `make(for:)`

``` swift
public func make(for req: Request) -> EventLoopFuture<String> 
```
