# Application.Gatekeeper.Caches.Provider

``` swift
public struct Provider 
```

## Initializers

### `init(_:)`

``` swift
public init(_ run: @escaping (Application) -> Void) 
```

## Properties

### `run`

``` swift
public let run: (Application) -> Void
```

### `` `default` ``

A provider that uses the default Vapor cache.

``` swift
public static var `default`: Self 
```
