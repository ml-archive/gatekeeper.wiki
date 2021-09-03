# GatekeeperKeyMaker

Reponsible for generating a cache key for a specific `Request`

``` swift
public protocol GatekeeperKeyMaker 
```

## Requirements

### make(for:​)

``` swift
func make(for req: Request) -> EventLoopFuture<String>
```
