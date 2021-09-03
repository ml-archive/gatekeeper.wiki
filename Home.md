# Types

  - [GatekeeperConfig.Interval](./GatekeeperConfig_Interval)
  - [Application.Gatekeeper](./Application_Gatekeeper)
  - [Application.Gatekeeper.Caches](./Application_Gatekeeper_Caches)
  - [Application.Gatekeeper.Caches.Provider](./Application_Gatekeeper_Caches_Provider)
  - [Application.Gatekeeper.KeyMakers](./Application_Gatekeeper_KeyMakers)
  - [Application.Gatekeeper.KeyMakers.Provider](./Application_Gatekeeper_KeyMakers_Provider)
  - [Gatekeeper](./Gatekeeper)
  - [GatekeeperConfig](./GatekeeperConfig)
  - [Gatekeeper.Entry](./Gatekeeper_Entry):
    A model representing a entry in the cache for a specific client
  - [GatekeeperMiddleware](./GatekeeperMiddleware):
    Middleware used to rate-limit a single route or a group of routes.
  - [GatekeeperHostnameKeyMaker](./GatekeeperHostnameKeyMaker):
    Uses the hostname of the client to create a cache key.

# Protocols

  - [GatekeeperKeyMaker](./GatekeeperKeyMaker):
    Reponsible for generating a cache key for a specific `Request`

# Extensions

  - [Application](./Application)
  - [Request](./Request)
