# Chapter 9: EventManager

Welcome back! In [Chapter 8: ApiManager](https://github.com/convertcom/php-sdk/wiki/ApiManager), we saw how the SDK acts like a messenger, talking to the Convert servers to fetch configuration data and send back tracking reports. This handles communication with the *outside* world.

But how do different parts *inside* the SDK talk to each other? For example, when the configuration data is fetched successfully, how does the rest of the SDK know "the data is here, we're ready to go!"?

## The Problem: Internal Announcements

Imagine a large office building (the SDK). Different departments (the Managers like [DataManager](https://github.com/convertcom/php-sdk/wiki/DataManager), [ApiManager](https://github.com/convertcom/php-sdk/wiki/ApiManager), etc.) are working on their tasks. When one department finishes something important, how do they notify other departments that might need to know?

* The Mail Room ([ApiManager](https://github.com/convertcom/php-sdk/wiki/ApiManager)) receives a big package (the project configuration). How does it announce this arrival?
* The Decision Desk ([BucketingManager](https://github.com/convertcom/php-sdk/wiki/BucketingManager)) assigns someone to a specific project (buckets a visitor). How can the Logging Department know about this decision?

They need a structured way to make announcements and for interested departments to listen to those announcements.

## What is `EventManager`? The Office Intercom System

Meet the `EventManager`! Think of it as the **internal intercom or announcement system** for the Convert SDK. It allows different parts of the SDK to broadcast messages (events) and other parts (or even you, the developer) to listen for specific messages.

It works on a simple **Publish/Subscribe** (or "Pub/Sub") model:

1. **Publishing (Firing Events):** When something significant happens, a component uses the `EventManager` to `fire` an event. For example:
    * The `Core` fires the `Ready` event when initialization is complete.
    * The `Core` fires `ConfigUpdated` when new configuration data is fetched.
    * The [Context](https://github.com/convertcom/php-sdk/wiki/Context) fires `Bucketing` when a visitor is assigned to a variation.
    * The [Context](https://github.com/convertcom/php-sdk/wiki/Context) fires `Conversion` when `trackConversion` is called.

2. **Subscribing (Listening with `on`):** Other components (or your code) can register interest in specific events using the `on` method. When that event fires, the listener's callback function is executed.

## How it's Used

**1. Subscribing to SDK Events:**

You can listen for internal events using `$convert->on()` (which wraps `$eventManager->on()`).

```php
use ConvertSdk\ConvertSDK;
use ConvertSdk\Enums\SystemEvents;

$convert = ConvertSDK::create(['sdkKey' => 'YOUR_SDK_KEY']);

// Listen for bucketing decisions
$convert->on(SystemEvents::Bucketing->value, function ($data, $err) {
    if ($err) {
        error_log('Bucketing error: ' . print_r($err, true));
        return;
    }
    echo "Bucketing decision: " . print_r($data, true) . "\n";
});

// Listen for conversion tracking
$convert->on(SystemEvents::Conversion->value, function ($data, $err) {
    if ($err) {
        error_log('Conversion error: ' . print_r($err, true));
        return;
    }
    echo "Conversion tracked: " . print_r($data, true) . "\n";
});

// Now when you use the SDK, these listeners fire:
$context = $convert->createContext('user123');
$context->runExperience('some-experience'); // Triggers Bucketing listener
$context->trackConversion('signup');         // Triggers Conversion listener
```

**2. Available Events:**

The SDK uses the `SystemEvents` backed enum for event names:

| Event | Value | Triggered By |
|-------|-------|-------------|
| `SystemEvents::Ready` | `'ready'` | SDK initialization complete |
| `SystemEvents::ConfigUpdated` | `'config.updated'` | Configuration refreshed |
| `SystemEvents::Bucketing` | `'bucketing'` | Visitor bucketed into a variation |
| `SystemEvents::Conversion` | `'conversion'` | Conversion tracked |
| `SystemEvents::Segments` | `'segments'` | Segments evaluated |
| `SystemEvents::LocationActivated` | `'location.activated'` | Location rules matched |
| `SystemEvents::LocationDeactivated` | `'location.deactivated'` | Location rules no longer matched |
| `SystemEvents::Audiences` | `'audiences'` | Audience rules evaluated |
| `SystemEvents::ApiQueueReleased` | `'api.queue.released'` | Tracking queue flushed |

## Under the Hood: The Intercom Mechanism

How does the `EventManager` manage announcements and listeners?

**1. Keeping Lists (`$listeners`):**
The `EventManager` maintains an internal array where keys are event names and values are arrays of callback functions.

```
// Internal state
[
    'ready' => [callable1, callable2],
    'bucketing' => [callableA],
    'conversion' => [callableX, callableY],
]
```

**2. Subscribing (`on`):**
When you call `$eventManager->on('ready', $callback)`, it adds `$callback` to the array for the `'ready'` key.

**3. Firing (`fire`):**
When code calls `$eventManager->fire('ready', $args)`, the `EventManager` iterates through all callbacks registered for `'ready'` and calls each one.

**4. Deferred Events (like `Ready`):**
What if you register a listener for the `Ready` event *after* the SDK has already initialized? The `EventManager` handles this using the `$deferred` flag. When `fire('ready', $args, null, deferred: true)` is called, it stores the event data. Later, when `on('ready', $callback)` is called, the `on` method checks the deferred store and *immediately* fires the callback with the stored arguments.

```mermaid
sequenceDiagram
    participant UserCode as Your Code
    participant Core as Core
    participant EventMgr as EventManager

    UserCode->>Core: ConvertSDK::create()
    Core->>Core: Initialize, fetch config...
    Core->>+EventMgr: fire('ready', null, null, deferred: true)
    Note right of EventMgr: No listeners yet — store as deferred
    EventMgr-->>-Core: Done
    Core-->>UserCode: Return Core instance
    UserCode->>+EventMgr: on('ready', callback)
    Note right of EventMgr: 'ready' already fired (deferred) — execute immediately
    EventMgr->>UserCode: Execute callback()
    EventMgr-->>-UserCode: Done
```

## Code Dive: EventManager Implementation

Let's look at simplified snippets from `EventManager.php`.

**1. The Constructor**

Initializes storage for listeners and deferred events.

```php
// File: packages/Event/src/EventManager.php (Simplified)

namespace ConvertSdk\Event;

use ConvertSdk\Enums\SystemEvents;

final class EventManager implements EventManagerInterface
{
    /** @var array<string, array<callable>> */
    private array $listeners = [];

    /** @var array<string, array{args: mixed, err: mixed}> */
    private array $deferred = [];

    private ?\Closure $mapper;

    public function __construct(
        private readonly ?LogManagerInterface $loggerManager = null,
        ?callable $mapper = null,
    ) {
        $this->mapper = $mapper ? \Closure::fromCallable($mapper) : null;
    }
}
```

* `$listeners` stores arrays of callbacks keyed by event name.
* `$deferred` stores events that fired before listeners were registered.
* `$mapper` is an optional function to transform event arguments.

**2. Subscribing to Events (`on`)**

Adds a callback to the listener list, with deferred event handling.

```php
// File: packages/Event/src/EventManager.php (Simplified)

// Inside EventManager class:
    public function on(SystemEvents|string $event, callable $fn): void
    {
        $eventName = $event instanceof SystemEvents ? $event->value : $event;

        // Add callback to listeners array
        $this->listeners[$eventName] ??= [];
        $this->listeners[$eventName][] = $fn;

        // === Handle Deferred Events ===
        // If this event already fired as deferred, execute immediately
        if (isset($this->deferred[$eventName])) {
            $deferredData = $this->deferred[$eventName];
            $this->fire($eventName, $deferredData['args'], $deferredData['err']);
        }
    }
```

* Ensures an array exists for the event name.
* Pushes the callback onto that array.
* Checks the `$deferred` store — if the event already fired, it immediately calls `fire` again for this new listener.

**3. Firing Events (`fire`)**

Notifies all registered listeners for a specific event.

```php
// File: packages/Event/src/EventManager.php (Simplified)

// Inside EventManager class:
    public function fire(
        SystemEvents|string $event,
        mixed $args = null,
        mixed $err = null,
        bool $deferred = false
    ): void {
        $eventName = $event instanceof SystemEvents ? $event->value : $event;

        // Get listeners for this event
        $listeners = $this->listeners[$eventName] ?? [];

        // Call each listener
        foreach ($listeners as $fn) {
            try {
                $mappedArgs = $this->mapper ? ($this->mapper)($args) : $args;
                $fn($mappedArgs, $err);
            } catch (\Throwable $e) {
                $this->loggerManager?->error('EventManager listener error', $e);
            }
        }

        // Store as deferred if flag is set and not already stored
        if ($deferred && !isset($this->deferred[$eventName])) {
            $this->deferred[$eventName] = ['args' => $args, 'err' => $err];
        }
    }
```

* Retrieves and iterates through registered listeners.
* Applies the optional `$mapper` to arguments before passing them.
* Wraps each call in `try/catch` so a failing listener doesn't crash the SDK.
* Stores the event in `$deferred` if the flag is set.

**4. Removing Listeners (`removeListeners`)**

```php
// Inside EventManager class:
    public function removeListeners(SystemEvents|string $event): void
    {
        $eventName = $event instanceof SystemEvents ? $event->value : $event;
        unset($this->listeners[$eventName]);
    }
```

## Conclusion

The `EventManager` is the SDK's internal communication backbone, implementing a simple publish/subscribe pattern. It allows different components to signal important occurrences (`fire`) and others to react to them (`on`) without direct dependencies.

You've learned:

1. Why an internal event system is needed for communication between SDK modules.
2. The "intercom" or "pub/sub" analogy for `EventManager`.
3. How components `fire` events (like `Ready`, `Bucketing`, `Conversion`).
4. How components (or your code) can listen using `on`.
5. How deferred events ensure listeners added late are still notified (important for `Ready`).
6. That PHP uses `SystemEvents` backed enum instead of string constants.

We've now explored all the major managers and core components. To wrap things up, let's look at the `SegmentsManager` — a component for evaluating visitor segments.

Let's continue to [Chapter 10: SegmentsManager](https://github.com/convertcom/php-sdk/wiki/SegmentsManager)!
