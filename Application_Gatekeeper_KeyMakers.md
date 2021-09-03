# Application.Gatekeeper.KeyMakers

``` swift
public struct KeyMakers 
```

## Initializers

### `init(_:)`

``` swift
public init(_ gatekeeper: Application.Gatekeeper) 
```

## Properties

### `keyMaker`

``` swift
public var keyMaker: GatekeeperKeyMaker 
```

## Methods

### `use(_:)`

``` swift
public func use(_ makeKeyMaker: @escaping (Application) -> GatekeeperKeyMaker) 
```

### `use(_:)`

``` swift
public func use(_ provider: Provider) 
```
