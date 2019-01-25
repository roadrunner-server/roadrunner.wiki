The solution in a form plug-an-play installation is available here: https://github.com/spiral/roadrunner/issues/96\
Thank you to @Alex-Bond

## Manual Setup

Reference: https://github.com/spiral/roadrunner/issues/60

A worker to serve apps based on the default Laravel skeleton:

```bash
composer req spiral/roadrunner symfony/psr-http-message-bridge
```

worker.php:
```php
<?php

require __DIR__ . "/vendor/autoload.php";

use Symfony\Bridge\PsrHttpMessage\Factory\DiactorosFactory;
use Symfony\Bridge\PsrHttpMessage\Factory\HttpFoundationFactory;

$relay = new Spiral\Goridge\StreamRelay(STDIN, STDOUT);
$psr7 = new Spiral\RoadRunner\PSR7Client(new Spiral\RoadRunner\Worker($relay));

$app = require_once __DIR__ . '/bootstrap/app.php';
$kernel = $app->make(Illuminate\Contracts\Http\Kernel::class);

while ($req = $psr7->acceptRequest()) {
    try {
        $httpFoundationFactory = new HttpFoundationFactory();
        $request = Illuminate\Http\Request::createFromBase($httpFoundationFactory->createRequest($req));

        $response = $kernel->handle($request);

        $psr7factory = new DiactorosFactory();
        $psr7response = $psr7factory->createResponse($response);
        $psr7->respond($psr7response);
    } catch (\Throwable $e) {
        $psr7->getWorker()->error((string)$e);
    }
}
```

Corresponding `.rr.yaml` config.

```yaml
http:
  address: 0.0.0.0:8080
  workers:
    command: "php test-laravel/worker.php"
    pool:
      numWorkers: 4

static:
  dir:   "test-laravel/public"
```