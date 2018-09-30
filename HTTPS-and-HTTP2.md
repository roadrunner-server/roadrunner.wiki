You can enable HTTPS and HTTP2 support for adding `ssl` section into `http` config.

```yaml
http:
  # http host to listen.
  address:   0.0.0.0:8080

  ssl:
    # custom https port (default 443)
    port:     443

    # force redirect to https connection
    redirect: true

    # ssl cert
    cert:     server.crt

    # ssl private key
    key:      server.key
```

### Redirecting HTTP to HTTPS
You can enable automatic redirecting from `http://` to `https://` by setting `redirect` value to true (disabled by default).

### HTTP/2 Push Resources
RoadRunner support (HTTP/2 push)[https://en.wikipedia.org/wiki/HTTP/2_Server_Push] using virtual header provided by PHP response.

```php
$response->withAddedHeader('http2-push', '/test.js');
```

You can push multiple resources at once. Note that the resources path must be related to public application directory and must include / at the beginning.

> Please note, HTTP2 push only works under HTTPS with `static` service enabled.

