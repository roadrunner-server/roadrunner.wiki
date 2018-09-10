In order to run your PHP application you must create worker enterpoint and configure RoadRunner to use it.

```bash
composer require spiral/roadrunner
```

Simpliest enterpoint with PSR-7 server API might looks like:

```php
<?php
/**
 * @var Goridge\RelayInterface $relay
 */
use Spiral\Goridge;
use Spiral\RoadRunner;

ini_set('display_errors', 'stderr');
require 'vendor/autoload.php';

$worker = new RoadRunner\Worker(new Goridge\StreamRelay(STDIN, STDOUT));
$psr7 = new RoadRunner\PSR7Client($worker);

while ($req = $psr7->acceptRequest()) {
    try {
        $resp = new \Zend\Diactoros\Response();
        $resp->getBody()->write("hello world");

        $psr7->respond($resp);
    } catch (\Throwable $e) {
        $psr7->getWorker()->error((string)$e);
    }
}
```

Such worker will expect communication with parent RoadRunner server over standard pipes, update `.rr` config to enable it:

```yaml
# http service configuration.
http:
  enable:     true
  address:    0.0.0.0:8080
  maxRequest: 200
  uploads:
    forbid: [".php", ".exe", ".bat"]

  workers:
    command:  "php psr-worker.php"
    pool:
      numWorkers: 4
      maxJobs:  0
      allocateTimeout: 60
      destroyTimeout:  30
```

You can start the application now by downloading the RR binary file and running `rr serve`