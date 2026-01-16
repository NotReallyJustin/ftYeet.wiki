**`Applicable Versions: v1.0`**

This page contains diagrams of how the `ftYeet` server handle authentication, URL requests, uploading, and downloading files.

All of `ftYeet`'s protocols are stateless. This drastically reduces latency when handling requests from `ftYeet` clients, allows us to tunnel the service under HTTPS, and makes it easier for us to scale `ftYeet` in `v2.0`. It also allows us to bypass situations where TCP connections to non-well known ports are blocked.

## Requesting URL
```
ftYeet Client                                 ftYeet Server at /request

Request URL ------------->
                           <------------- Respond with a valid URL to use
```