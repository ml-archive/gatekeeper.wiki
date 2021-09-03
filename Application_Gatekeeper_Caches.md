# Application.Gatekeeper.Caches

``` swift
public struct Caches 
```

## Initializers

### `init(_:)`

``` swift
public init(_ gatekeeper: Application.Gatekeeper) 
```

## Properties

### `cache`

``` swift
public var cache: Cache 
```

## Methods

### `use(_:)`

``` swift
public func use(_ makeCache: @escaping (Application) -> Cache) 
```

### `use(_:)`

``` swift
public func use(_ provider: Provider) 
```
