# Chapter 8: ApiManager

Welcome back! In [Chapter 7: RuleManager](https://github.com/convertcom/php-sdk/wiki/RuleManager), we saw how the SDK acts like a bouncer, checking if visitors meet specific criteria before they can participate in an experiment. We've covered how the SDK manages visitors, experiments, features, data, bucketing, and rules internally.

But how does the SDK get the initial setup information (like the details of your experiments and those rules) from Convert's servers? And how does it report back what happened (like which variation a visitor saw, or if they completed a goal)?

## The Problem: Talking to the Outside World

Imagine the Convert SDK running in your PHP application is like a local branch office. It needs to:

1. **Get Instructions:** Receive the latest operational plan (your project configuration, including experiments, features, audiences) from headquarters (Convert servers).
2. **Send Reports:** Send status updates (tracking events like "visitor A saw variation B", "visitor C completed goal X") back to headquarters so you can see the results in your Convert dashboard.

How does this local branch office (the SDK) communicate reliably with headquarters (Convert servers)?

## What is `ApiManager`? The SDK's Messenger

Meet the `ApiManager`! Think of it as the **dedicated messenger or communication link** between the Convert SDK running in your PHP application and the Convert backend servers.

Its primary jobs are:

1. **Fetching the Project Plan (`getConfig`):** When the SDK starts up ([Chapter 1: ConvertSDK / Core](https://github.com/convertcom/php-sdk/wiki/Core)), if you provided an `sdkKey`, the `ApiManager` contacts the Convert CDN and downloads the project configuration data.
2. **Sending Tracking Reports (`enqueue`, `releaseQueue`):** When the SDK makes a decision (like assigning a visitor to a variation) or tracks a conversion, the [DataManager](https://github.com/convertcom/php-sdk/wiki/DataManager) tells the `ApiManager` about it. The `ApiManager` collects these events into a queue and sends them in a single batch.

In short, `ApiManager` handles all the "talking" the SDK needs to do with the external Convert platform.

## How it's Used (Mostly Behind the Scenes)

Like several other managers, you **rarely interact directly** with the `ApiManager`. It's mainly used internally:

* **By `Core`:** During initialization, the `Core` class uses the `ApiManager` to fetch the project configuration.
* **By `DataManager`:** When bucketing decisions or conversions are recorded, the `DataManager` tells the `ApiManager` to queue a tracking event.

```php
// Simplified conceptual code inside DataManager._retrieveBucketing()
// After bucketing logic determines chosenVariationId...

// Store the decision locally
$this->putData($visitorId, ['bucketing' => [/* ... */]]);

// Tell ApiManager to queue a tracking event
if ($enableTracking) {
    $this->apiManager->enqueue($visitorId, $eventData, $segments);
}
```

## PHP-Specific: No Timeouts, Shutdown Handler Flush

The JavaScript SDK uses `setTimeout` to periodically flush queued events. **The PHP SDK does not use timeouts at all.** Here's why:

* PHP requests complete in ~50-200ms — timers would never fire.
* Instead, `register_shutdown_function` flushes all queued events when the PHP script ends.
* Under PHP-FPM, `fastcgi_finish_request()` is called first, so the HTTP response is sent to the client *before* the flush happens — no added latency for the user.

This means events accumulate during a single request and are sent in one batch at the very end.

## Under the Hood: How Communication Works

**1. Fetching Configuration (`getConfig`)**

* The `ApiManager` sends an HTTP GET request to the Convert CDN endpoint.
* **Target:** `https://cdn-4.convertexperiments.com/api/v1/config/{accountId}/{projectId}`
* **HTTP Client:** Uses a PSR-18 compatible client (auto-discovered via `php-http/discovery`).
* **Response:** A JSON object containing all project details (experiences, features, audiences, goals, etc.).
* **Result:** The data is passed back to `Core`, which gives it to the [DataManager](https://github.com/convertcom/php-sdk/wiki/DataManager).

```mermaid
sequenceDiagram
    participant Core as Core
    participant ApiMgr as ApiManager
    participant ConvertAPI as Convert Config CDN

    Core->>+ApiMgr: getConfig()
    Note over ApiMgr: Prepare PSR-18 HTTP GET request
    ApiMgr->>+ConvertAPI: GET /api/v1/config/{accountId}/{projectId}
    ConvertAPI-->>-ApiMgr: Respond with Project JSON data
    ApiMgr-->>-Core: Return Project JSON data
```

**2. Sending Tracking Events (`enqueue` and `releaseQueue`)**

* **Step 1: Enqueue.** When `DataManager` calls `$apiManager->enqueue($visitorId, $eventData)`, the `ApiManager` adds the event to an internal `$requestsQueue` array. No network request is made yet.

* **Step 2: Check Batch Size.** After adding the event, `ApiManager` checks if the queue has reached the `batchSize` limit (default: 10). If so, it calls `releaseQueue('size')` immediately.

* **Step 3: Shutdown Flush.** If the batch size isn't reached during the request, the `register_shutdown_function` registered by `ConvertSDK::create()` calls `$core->flush()`, which triggers `$apiManager->releaseQueue('shutdown')`.

* **Step 4: Release Queue.** When `releaseQueue` is called:
    * It copies the current queue contents into a tracking payload.
    * It resets the queue for any future events.
    * It sends the payload as an HTTP POST to the Convert tracking endpoint.
    * **Retry logic:** On 5xx or network errors, it retries up to 2 times with backoff delays of 100ms and 300ms. It does NOT retry on 4xx (client errors).

```mermaid
sequenceDiagram
    participant DataMgr as DataManager
    participant ApiMgr as ApiManager
    participant ConvertAPI as Convert Track API

    DataMgr->>+ApiMgr: enqueue('visitor1', event1)
    Note over ApiMgr: Add event1 to queue. Size = 1.
    DataMgr->>+ApiMgr: enqueue('visitor2', event2)
    Note over ApiMgr: Add event2 to queue. Size = 2.
    Note over ApiMgr: Request ends → shutdown handler fires
    ApiMgr->>ApiMgr: releaseQueue('shutdown')
    Note over ApiMgr: Copy queue items. Reset queue.
    ApiMgr->>+ConvertAPI: POST /track/{sdkKey} (payload)
    ConvertAPI-->>-ApiMgr: HTTP 200 OK
    Note over ApiMgr: Fire SystemEvents::ApiQueueReleased
```

## Code Dive: ApiManager Implementation

Let's look at simplified snippets from `ApiManager.php`.

**1. The Constructor**

Sets up endpoints, batching parameters, and the PSR-18 HTTP client.

```php
// File: packages/Api/src/ApiManager.php (Simplified)

namespace ConvertSdk;

use Psr\Http\Client\ClientInterface;
use Psr\Http\Message\RequestFactoryInterface;
use Psr\Http\Message\StreamFactoryInterface;

class ApiManager implements ApiManagerInterface
{
    private const DEFAULT_BATCH_SIZE = 10;
    private const MAX_RETRIES = 2;
    private const RETRY_DELAYS_US = [100_000, 300_000]; // microseconds

    private array $requestsQueue = [];
    private bool $trackingEnabled = true;
    private ?ConfigResponseData $configData = null;

    public function __construct(
        ?Config $config = null,
        ?EventManagerInterface $eventManager = null,
        ?LogManagerInterface $loggerManager = null,
        ?ClientInterface $httpClient = null,
        ?RequestFactoryInterface $requestFactory = null,
        ?StreamFactoryInterface $streamFactory = null,
    ) {
        // Store dependencies
        // Read config endpoints and batch size
        // Auto-discover PSR-18 client if not provided
    }
}
```

* Uses PSR-18 `ClientInterface` for HTTP communication.
* `MAX_RETRIES` and `RETRY_DELAYS_US` define the retry strategy.
* No timer ID or timeout mechanism — unlike the JS SDK.

**2. Enqueuing Tracking Events (`enqueue`)**

Adds an event to the queue and checks batch size.

```php
// File: packages/Api/src/ApiManager.php (Simplified)

// Inside ApiManager class:
    public function enqueue(
        string $visitorId,
        VisitorTrackingEvents $eventRequest,
        ?VisitorSegments $segments = null
    ): void {
        // Add event to internal queue
        $this->requestsQueue[] = [
            'visitorId' => $visitorId,
            'events' => $eventRequest,
            'segments' => $segments,
        ];

        // If queue is full, release immediately
        if ($this->trackingEnabled && count($this->requestsQueue) >= self::DEFAULT_BATCH_SIZE) {
            $this->releaseQueue('size');
        }
        // No timer/timeout — shutdown handler will flush remaining events
    }
```

* Events are added to a simple PHP array.
* When the batch size is reached, `releaseQueue` fires immediately.
* There is no `startQueue()` or timeout mechanism — the shutdown handler handles the final flush.

**3. Releasing the Queue (`releaseQueue`)**

Sends batched events with retry logic.

```php
// File: packages/Api/src/ApiManager.php (Simplified)

// Inside ApiManager class:
    public function releaseQueue(?string $reason = null): void
    {
        if (empty($this->requestsQueue) || !$this->trackingEnabled) {
            return;
        }

        // Copy and reset queue
        $queueItems = $this->requestsQueue;
        $this->requestsQueue = [];

        // Build tracking payload
        $payload = $this->buildTrackingPayload($queueItems);

        // Send with retry logic
        $lastException = null;
        for ($attempt = 0; $attempt <= self::MAX_RETRIES; $attempt++) {
            try {
                $response = $this->request('POST', $this->trackPath, $payload);
                $statusCode = $response['status'];

                if ($statusCode >= 200 && $statusCode < 300) {
                    // Success — fire event and return
                    $this->eventManager?->fire(SystemEvents::ApiQueueReleased);
                    return;
                }
                if ($statusCode >= 400 && $statusCode < 500) {
                    break; // Client error — do not retry
                }
            } catch (\Throwable $e) {
                $lastException = $e;
            }

            // Backoff before retry
            if ($attempt < self::MAX_RETRIES) {
                usleep(self::RETRY_DELAYS_US[$attempt]);
            }
        }

        // All retries exhausted — log error
        $this->loggerManager?->error('ApiManager.releaseQueue() failed', [
            'reason' => $reason,
            'exception' => $lastException,
        ]);
    }
```

* Copies the queue and resets it *before* sending (so new events go to a fresh queue).
* Retries on 5xx/network errors with 100ms and 300ms backoff.
* Does NOT retry on 4xx client errors.
* Fires `SystemEvents::ApiQueueReleased` on success.

## Conclusion

The `ApiManager` is the vital communication link between the Convert SDK running in your PHP application and the Convert backend servers. It acts as the messenger, responsible for:

1. **Fetching** the project configuration when the SDK initializes (if using an `sdkKey`).
2. **Collecting and batching** tracking events during a PHP request.
3. **Sending** these batched events with retry logic at request end via shutdown handler.

Key PHP differences from the JS SDK:
* **No timers or timeouts** — queue flushing uses `register_shutdown_function` instead of `setTimeout`.
* **PSR-18 HTTP client** — uses standards-based HTTP communication instead of browser `fetch`/`XMLHttpRequest`.
* **Retry with backoff** — automatic retries on 5xx/network errors (100ms, 300ms delays).
* **No `startQueue()`/`stopQueue()`** — these JS-isms were removed as they served no purpose in PHP's request-scoped execution model.

We've now seen how most of the core managers interact and rely on each other. But how do these components signal to each other when something important happens? For internal communication, the SDK uses an event system.

Let's explore this internal notification system in the next chapter: [Chapter 9: EventManager](https://github.com/convertcom/php-sdk/wiki/EventManager)!
