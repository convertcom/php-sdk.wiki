# Chapter 1: ConvertSDK / Core

Welcome to the Convert PHP SDK! This guide helps you understand how to use the SDK to run A/B tests, feature flags, and personalization in your PHP applications.

Let's start at the very beginning. Imagine you want to test two different headlines on your homepage to see which one attracts more user sign-ups. How do you manage this experiment, show the right headline to the right user, and track the results? That's where the Convert SDK comes in, and the first piece we need to understand is the main entry point.

## What is `ConvertSDK / Core`?

Think of the `ConvertSDK` class (which creates a `Core` instance) as the **conductor of an orchestra**. It's the main starting point you interact with when you first use the SDK.

Just like a conductor:

1. **Gets the Music Sheet (Configuration):** It takes your initial setup instructions (like your unique project key, called `sdkKey`) when it starts.
2. **Gathers the Musicians (Managers):** It creates and organizes all the specialized helper components (we call them "Managers," like the [DataManager](https://github.com/convertcom/php-sdk/wiki/DataManager) or [ExperienceManager](https://github.com/convertcom/php-sdk/wiki/ExperienceManager)) needed to run experiments.
3. **Starts the Performance (Initialization):** It fetches the necessary experiment data from Convert servers (if you provided an `sdkKey`) or uses data you provide directly.
4. **Directs the Sections (Provides Context):** It allows you to create specific "sessions" for each visitor to your site, ensuring they see the correct variations and their actions are tracked properly. We call these sessions [Context](https://github.com/convertcom/php-sdk/wiki/Context) objects.

In short, `ConvertSDK / Core` is the central hub that initializes everything and gives you the tools to interact with individual users.

## Getting Started: Initializing the SDK

Let's tackle our headline A/B test use case. The very first step is to tell the SDK who we are and let it set itself up.

1. **Install the SDK:** First, install the package via Composer.

    ```bash
    composer require convertcom/convertcom-php-sdk
    ```

2. **Create the SDK instance:** Use the static factory method `ConvertSDK::create()`, providing your unique `sdkKey`.

    ```php
    <?php
    // In your PHP file (e.g., index.php or a controller)
    use ConvertSdk\ConvertSDK;

    // Replace 'YOUR_SDK_KEY' with the actual key from your Convert project
    $config = [
        'sdkKey' => 'YOUR_SDK_KEY',
        // You can add other configuration options here
    ];

    $convert = ConvertSDK::create($config);
    ```

    * We define a `$config` array containing our `sdkKey`.
    * `ConvertSDK::create($config)` creates and returns the `Core` instance. This **synchronously** fetches your experiment data from Convert servers.

3. **Check readiness:** Unlike the JavaScript SDK, the PHP SDK initializes synchronously. There is no `onReady()` promise to await. Once `create()` returns, the SDK is ready.

    ```php
    if ($convert->isReady()) {
        echo "Convert SDK is ready!\n";
        // Now you can start creating contexts for visitors
    }
    ```

    * `$convert->isReady()` returns `true` when the SDK has successfully fetched and processed configuration data.

Now the SDK is initialized! It has fetched the details about your headline A/B test (and any other experiments you have active).

## Creating a Visitor Context

The `Core` object itself doesn't represent a single visitor. It's the overall manager. To work with a *specific* visitor (like someone who just landed on your homepage), you need to create a `Context` object for them.

```php
// Assuming '$convert' is your initialized SDK instance from the previous step

// Let's say a visitor arrives with ID 'user123'
$visitorId = 'user123';

// Optional: You might know some things about the visitor
$visitorAttributes = [
    'browser' => 'chrome',
    'device' => 'desktop',
    'country' => 'USA',
];

// Create a context for this specific visitor
$visitorContext = $convert->createContext($visitorId, $visitorAttributes);

if ($visitorContext !== null) {
    echo "Context created for visitor: $visitorId\n";
    // In the next chapter, we'll see how to use $visitorContext
    // to get experiment variations (like which headline to show).
} else {
    echo "SDK not ready yet, could not create context.\n";
}
```

* `$convert->createContext($visitorId, $visitorAttributes)` is the key method here. It takes a unique ID for the visitor and optional attributes.
* It returns a new [Context](https://github.com/convertcom/php-sdk/wiki/Context) object, tailor-made for that visitor. We explore this object in detail in the next chapter.

## What Happens Under the Hood?

When you call `ConvertSDK::create($config)`, a sequence of events unfolds internally:

1. **Configuration:** The SDK reads the `$config` array you provided. It sets defaults for any options you didn't specify.
2. **PSR Discovery:** The SDK auto-discovers PSR-18 HTTP client and PSR-17 request/stream factories using `php-http/discovery`.
3. **Manager Creation:** The factory creates instances of various specialized managers:
    * `LogManager`: Handles logging messages (wraps PSR-3 loggers registered via the `logger.customLoggers` config).
    * `EventManager`: Manages internal events (like `Ready`).
    * `ApiManager`: Handles communication with the Convert API (using PSR-18 HTTP client).
    * `DataManager`: Stores and provides access to the fetched experiment data.
    * `RuleManager`: Processes targeting rules (audiences, segments).
    * `BucketingManager`: Assigns visitors to specific variations.
    * `ExperienceManager`: Helps retrieve variation details for A/B tests.
    * `FeatureManager`: Helps manage feature flags.
    * `SegmentsManager`: Evaluates visitor segments.
4. **Data Persistence Wiring:** If you provided a PSR-16 `cache`, it is automatically wired as the visitor data store. This means bucketing decisions persist across HTTP requests without extra configuration.
5. **Initialization (`Core.__construct` → `initialize`):**
    * If an `sdkKey` is present, it tells the [ApiManager](https://github.com/convertcom/php-sdk/wiki/ApiManager) to fetch the configuration data from Convert's CDN.
    * If a `data` array is provided instead of an `sdkKey`, it uses that data immediately, skipping the fetch.
6. **Shutdown Handler:** `register_shutdown_function` is registered to automatically flush any pending tracking events when the PHP script ends. If running under PHP-FPM, it calls `fastcgi_finish_request()` first so the response is sent before flushing.
7. **Ready State:** The `isReady()` method returns `true`, and you can proceed.

Here's a simplified diagram of the initialization flow:

```mermaid
sequenceDiagram
    participant UserCode as Your Code
    participant SDK as ConvertSDK::create()
    participant Core as Core
    participant ApiMgr as ApiManager
    participant DataMgr as DataManager
    participant EventMgr as EventManager

    UserCode->>+SDK: ConvertSDK::create(['sdkKey' => '...'])
    SDK->>SDK: Auto-discover PSR-18 HTTP client
    SDK->>+ApiMgr: Create ApiManager instance
    SDK->>+DataMgr: Create DataManager instance
    SDK->>+EventMgr: Create EventManager instance
    Note right of SDK: Other managers also created...
    SDK->>+Core: new Core(config, managers...)
    Core->>Core: initialize(config)
    Core->>+ApiMgr: Fetch config from CDN
    ApiMgr-->>-Core: Return config data
    Core->>+DataMgr: Set received data
    DataMgr-->>-Core: Done
    Core->>+EventMgr: fire(SystemEvents::Ready)
    EventMgr-->>-Core: Done
    Note right of SDK: Register shutdown function for queue flush
    SDK-->>-UserCode: Return Core instance
    UserCode->>Core: isReady() → true
```

Let's look at snippets of the actual code involved:

**1. The `ConvertSDK::create()` Factory**

This is where the managers are created and passed to the `Core` constructor.

```php
// File: packages/Php-sdk/src/ConvertSDK.php (Simplified)

namespace ConvertSdk;

use Psr\Log\LoggerInterface;
use Psr\SimpleCache\CacheInterface;

final class ConvertSDK
{
    private function __construct() { } // Cannot instantiate directly

    public static function create(array $config = []): Core
    {
        // Validate: either sdkKey or data must be provided
        // ...

        // Resolve PSR dependencies
        $loggerConfig = is_array($config['logger'] ?? null) ? $config['logger'] : [];
        $logLevel = $loggerConfig['logLevel'] ?? LogLevel::Warn;
        $logManager = new LogManager(new NullLogger(), $logLevel);

        // Add custom loggers (each entry: a PSR-3 LoggerInterface or
        // an array {logger: LoggerInterface, logLevel?: LogLevel})
        foreach ($loggerConfig['customLoggers'] ?? [] as $entry) {
            if ($entry instanceof LoggerInterface) {
                $logManager->addClient($entry, $logLevel);
            } elseif (is_array($entry) && isset($entry['logger'])) {
                $logManager->addClient($entry['logger'], $entry['logLevel'] ?? $logLevel);
            }
        }

        $cache = $config['cache'] ?? new ArrayCache();
        $httpClient = HttpClientDiscovery::find(); // PSR-18

        // Create managers
        $eventManager = new EventManager($logManager);
        $apiManager = new ApiManager($configuration, $eventManager, $logManager, $httpClient);
        $bucketingManager = new BucketingManager(/* ... */);
        $ruleManager = new RuleManager(/* ... */);
        $dataManager = new DataManager($configuration, $bucketingManager, $ruleManager, $eventManager, $apiManager);
        // ... create other managers ...

        // Wire PSR-16 cache as visitor data store
        $dataManager->setDataStore($config['dataStore'] ?? $cache);

        // Build Core
        $core = new Core($configuration, $dataManager, $eventManager, /* all managers... */);

        // Register shutdown handler for queue flushing
        register_shutdown_function(static function () use ($apiManager): void {
            if (function_exists('fastcgi_finish_request')) {
                fastcgi_finish_request();
            }
            $apiManager->releaseQueue('shutdown');
        });

        return $core;
    }
}
```

* The private constructor prevents direct instantiation — you must use the static `create()` method.
* The `logger` config accepts an array with `logLevel` and `customLoggers` keys. Each custom logger is either a PSR-3 `LoggerInterface` or an array with `logger` and optional `logLevel` keys, allowing per-logger level overrides.
* PSR-18 HTTP client is auto-discovered via `php-http/discovery`.
* The PSR-16 cache is dual-purpose: config caching AND visitor data persistence.

**2. The `Core` Constructor and `initialize`**

The `Core` class receives the managers and kicks off initialization.

```php
// File: packages/Php-sdk/src/Core.php (Simplified)

namespace ConvertSdk;

final class Core implements CoreInterface
{
    public const DEFAULT_DATA_REFRESH_INTERVAL = 300; // 5 minutes in seconds

    public function __construct(
        private readonly Config $config,
        private readonly DataManagerInterface $dataManager,
        private readonly EventManagerInterface $eventManager,
        private readonly ExperienceManagerInterface $experienceManager,
        private readonly FeatureManagerInterface $featureManager,
        private readonly SegmentsManagerInterface $segmentsManager,
        private readonly ApiManagerInterface $apiManager,
        private readonly CacheInterface $cache,
        private readonly int $dataRefreshInterval = self::DEFAULT_DATA_REFRESH_INTERVAL,
        private readonly ?LogManagerInterface $loggerManager = null,
    ) {
        $this->initialize();
    }

    private function initialize(): void
    {
        if ($this->config->getSdkKey()) {
            $this->fetchConfig();
        } elseif ($this->config->getData()) {
            $this->dataManager->setConfigData($this->config->getData());
            $this->eventManager->fire(SystemEvents::Ready, deferred: true);
        }
    }
    // ... fetchConfig, createContext, etc. ...
}
```

* The constructor stores all managers using PHP 8.2 promoted readonly properties.
* `initialize()` checks if it should fetch from the API or use provided data.
* The `Ready` event is fired as `deferred: true` so late-arriving listeners still receive it.

**3. Fetching Configuration**

The `fetchConfig` method uses the [ApiManager](https://github.com/convertcom/php-sdk/wiki/ApiManager) to get data.

```php
// File: packages/Php-sdk/src/Core.php (Simplified)

// Inside the Core class:
    private function fetchConfig(): void
    {
        // Check cache first
        $cacheKey = 'convert_config_' . $this->config->getSdkKey();
        $cachedData = $this->cache->get($cacheKey);

        if ($cachedData !== null) {
            $this->dataManager->setConfigData($cachedData);
            $this->eventManager->fire(SystemEvents::Ready, deferred: true);
            return;
        }

        // Fetch from CDN
        $data = $this->apiManager->getConfig();

        if ($data) {
            $this->dataManager->setConfigData($data);
            $this->apiManager->setData($data);
            $this->cache->set($cacheKey, $data, $this->dataRefreshInterval);
            $this->eventManager->fire(SystemEvents::Ready, deferred: true);
        }
    }
```

* It checks the PSR-16 cache first for a previously fetched config.
* On cache miss, it fetches from the CDN via [ApiManager](https://github.com/convertcom/php-sdk/wiki/ApiManager).
* The fetched config is cached with a TTL of `dataRefreshInterval` seconds.
* Unlike the JS SDK, there is no `setTimeout` for periodic re-fetching — the cache TTL handles staleness.

## Conclusion

You've learned about the `ConvertSDK / Core`, the central hub for the PHP SDK. It acts like an orchestra conductor, initializing the system with your configuration, managing all the specialized helper modules (managers), fetching necessary data, and providing the crucial `createContext` method to handle individual visitor interactions.

We saw how to:

1. Install the SDK via Composer.
2. Create an instance using `ConvertSDK::create()` with your `sdkKey`.
3. Check readiness using `isReady()` (synchronous — no promises needed).
4. Use `createContext()` to get a visitor-specific object.

Now that we have our SDK initialized and know how to create a context for a visitor, the next logical step is to understand what we can *do* with that context.

Ready to dive deeper? Let's explore the [Context](https://github.com/convertcom/php-sdk/wiki/Context) object in the next chapter!
