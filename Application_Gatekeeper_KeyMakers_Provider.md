# Application.Gatekeeper.KeyMakers.Provider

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

### `hostname`

A provider that the request hostname to generate a cache key.

``` swift
public static var hostname: Self 
```
