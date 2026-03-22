# Chapter 11: Config / Types

Welcome to the final chapter! In previous chapters, we explored how all the managers work together to run experiments and feature flags. But how does the SDK know the exact *structure* of the data it receives from the Convert API? And how can *you* tell the SDK how to behave?

## The Problem: The Need for Blueprints and Instructions

Imagine trying to assemble a complex piece of furniture with only a bag of parts and no instructions. You need:

1. **A Parts List / Blueprint:** To know what each part is and how it fits with others.
2. **Assembly Instructions:** To know how to put the parts together and what settings you can adjust.

The Convert SDK needs the same things:

1. **Blueprints (Types):** Precise definitions for all data structures — Experiences, Features, Goals, Variations, etc.
2. **Instructions (Config):** A way for you to provide initial setup instructions.

## What are "Types"? The SDK's Data Dictionary

Think of **Types** as the **detailed blueprints or the official dictionary** for all the data used within the SDK.

### PHP Enums

The PHP SDK uses PHP 8.1 backed enums for type-safe values:

```php
namespace ConvertSdk\Enums;

// System events for the EventManager
enum SystemEvents: string
{
    case Ready = 'ready';
    case ConfigUpdated = 'config.updated';
    case Bucketing = 'bucketing';
    case Conversion = 'conversion';
    case Segments = 'segments';
    case LocationActivated = 'location.activated';
    case LocationDeactivated = 'location.deactivated';
    case Audiences = 'audiences';
    case ApiQueueReleased = 'api.queue.released';
}

// Feature status (used in BucketedFeature)
enum FeatureStatus: string
{
    case Enabled = 'enabled';
    case Disabled = 'disabled';
}

// Error types from rule evaluation
enum RuleError: string
{
    case NoDataFound = 'convert.com_no_data_found';
    case NeedMoreData = 'convert.com_need_more_data';
}

// Error types from bucketing
enum BucketingError: string
{
    case VariationNotDecided = 'convert.com_variation_not_decided';
}

// Goal data keys for conversion tracking
enum GoalDataKey: string
{
    case Amount = 'amount';
    case TransactionId = 'transactionId';
    case ProductsCount = 'productsCount';
    case CustomDimension1 = 'customDimension1';
    case CustomDimension2 = 'customDimension2';
    // ... through CustomDimension5
}
```

### Readonly DTOs

The PHP SDK uses readonly classes for return types, ensuring immutability:

```php
namespace ConvertSdk\DTO;

// Returned by Context->runExperience()
readonly class BucketedVariation
{
    public function __construct(
        public string $experienceId,
        public string $experienceKey,
        public string $variationId,
        public string $variationKey,
        public array $changes,
    ) {}
}

// Returned by Context->runFeature()
readonly class BucketedFeature
{
    public function __construct(
        public string $featureId,
        public string $featureKey,
        public FeatureStatus $status,
        public array $variables,
    ) {}
}

// Used with Context->trackConversion()
readonly class ConversionAttributes
{
    public function __construct(
        public ?array $ruleData = null,
        public ?array $conversionData = null,
        public ?array $conversionSetting = null,
    ) {}
}

// Used within ConversionAttributes->conversionData
readonly class GoalData
{
    public function __construct(
        public GoalDataKey $key,
        public int|float|string $value,
    ) {}
}
```

### Auto-Generated Types

The `ConfigResponseData`, `ConfigExperience`, `ConfigFeature`, and other configuration types are auto-generated from the Convert API OpenAPI specification. These are provided by the `OpenAPI\Client` package and ensure the SDK's understanding of data structures matches the Convert servers exactly.

## What is the "Config" Array? Your Instructions to the SDK

The **Config** array provides the initial setup instructions you give to the SDK when you create it.

```php
use ConvertSdk\ConvertSDK;

// THIS is the Config array!
$config = [
    'sdkKey' => 'YOUR_SDK_KEY',
    'environment' => 'production',
    'dataRefreshInterval' => 300000, // in milliseconds (5 minutes)
    'logger' => [
        'logLevel' => \ConvertSdk\Enums\LogLevel::Debug,
        'customLoggers' => [$psrLogger], // array of PSR-3 LoggerInterface instances
    ],
    'cache' => $psrCache,            // PSR-16 CacheInterface
];

$convert = ConvertSDK::create($config);
```

### Configuration Options

| Option | Type | Description |
|--------|------|-------------|
| `sdkKey` | string | *Required if not providing `data`.* Your unique project identifier from Convert. |
| `data` | array\|ConfigResponseData | *Required if not providing `sdkKey`.* Provide project configuration directly. |
| `environment` | string | Target environment (e.g., `'staging'`, `'production'`). |
| `logger` | array | Logging configuration array with `logLevel` and `customLoggers` keys. See [Logger Configuration](#logger-configuration) below. |
| `cache` | CacheInterface | PSR-16 compatible cache. Used for config caching AND visitor data persistence. Defaults to `ArrayCache` (in-memory only). |
| `dataStore` | object | Custom data store for visitor data. Overrides `cache` for visitor data if provided. Must implement `get($key)` and `set($key, $value)`. |
| `dataRefreshInterval` | int | Cache TTL in milliseconds. Default: 300000 (5 minutes). |
| `events.batch_size` | int | Max events per tracking batch. Default: 10. |
| `network.tracking` | bool | Set `false` to disable tracking events. Default: `true`. |
| `network.source` | string | SDK source identifier. Default: `'php-sdk'`. Can be overridden by the `VERSION` environment variable. |
| `bucketing.hash_seed` | int | MurmurHash3 seed. Default: 9999. |
| `bucketing.max_traffic` | int | Max hash value (100% traffic). Default: 10000. |
| `bucketing.excludeExperienceIdHash` | bool | Exclude the experience ID from the hash input. Default: `false`. |
| `rules.negation` | string | Negation character for rule matching. Default: `'!'`. |

### PSR Standards

The PHP SDK leverages three PSR standards:

| PSR | Interface | Purpose | Default |
|-----|-----------|---------|---------|
| PSR-3 | `Psr\Log\LoggerInterface` | Logging (via `logger.customLoggers[]`) | No custom loggers; internal `NullLogger` base |
| PSR-16 | `Psr\SimpleCache\CacheInterface` | Config caching + visitor data | `ArrayCache` (in-memory) |
| PSR-18 | `Psr\Http\Client\ClientInterface` | HTTP communication | Auto-discovered via `php-http/discovery` |

**PSR-16 Dual Purpose:** The same `CacheInterface` instance serves two roles:
1. **Config caching:** Remote configuration cached for the TTL period.
2. **Visitor data store:** Bucketing decisions persist across HTTP requests, enabling cross-request conversion tracking.

If you provide a persistent cache (Redis, Memcached, etc.), both config and visitor data persist automatically. If you need different persistence for visitor data, pass a separate `dataStore` option.

### Logger Configuration

The `logger` config accepts an array with two keys:

| Key | Type | Description |
|-----|------|-------------|
| `logLevel` | `LogLevel` | The minimum log level. Default: `LogLevel::Debug`. One of: `Trace`, `Debug`, `Info`, `Warn`, `Error`, `Silent`. |
| `customLoggers` | `array` | An array of PSR-3 logger entries. Each entry is either a `LoggerInterface` instance or an array `['logger' => $loggerInstance, 'logLevel' => LogLevel::Info]` for per-logger level overrides. |

```php
use ConvertSdk\ConvertSDK;
use ConvertSdk\Enums\LogLevel;
use Monolog\Logger;
use Monolog\Handler\StreamHandler;

$monolog = new Logger('convert');
$monolog->pushHandler(new StreamHandler('php://stderr'));

$convert = ConvertSDK::create([
    'sdkKey' => 'YOUR_SDK_KEY',
    'logger' => [
        'logLevel' => LogLevel::Debug,
        'customLoggers' => [
            $monolog,  // uses the global logLevel
            // Or with per-logger level override:
            // ['logger' => $monolog, 'logLevel' => LogLevel::Warn],
        ],
    ],
]);
```

### Providing a Persistent Cache (Recommended)

For production use, provide a persistent PSR-16 cache:

```php
use ConvertSdk\ConvertSDK;
use Symfony\Component\Cache\Psr16Cache;
use Symfony\Component\Cache\Adapter\RedisAdapter;

// Create a Redis-backed PSR-16 cache
$redis = RedisAdapter::createConnection('redis://localhost');
$cache = new Psr16Cache(new RedisAdapter($redis));

$convert = ConvertSDK::create([
    'sdkKey' => 'YOUR_SDK_KEY',
    'cache' => $cache,
]);

// Now:
// - Config is cached in Redis (avoids CDN fetch on every request)
// - Visitor bucketing decisions persist in Redis
// - trackConversion() in a later request can attribute to earlier bucketing
```

Without a persistent cache, bucketing decisions exist only in memory for the current request. This means `trackConversion()` in a later request won't have bucketing attribution, and conversions will be orphaned.

## Conclusion

Configuration and Types are the foundation upon which the Convert PHP SDK is built.

* **Types** act as the **blueprints**, using PHP enums for type-safe values and readonly DTOs for immutable return types. Configuration types are auto-generated from the Convert API specification.
* The **Config** array is your **instruction manual**, allowing you to customize SDK behavior with settings like `sdkKey`, `cache`, `environment`, and more.
* **PSR standards** provide clean integration points: PSR-3 for logging, PSR-16 for caching and data persistence, and PSR-18 for HTTP communication.

This chapter concludes our journey through the core concepts and components of the Convert PHP SDK. You've learned about the main entry point ([ConvertSDK / Core](https://github.com/convertcom/php-sdk/wiki/Core)), visitor sessions ([Context](https://github.com/convertcom/php-sdk/wiki/Context)), managing tests ([ExperienceManager](https://github.com/convertcom/php-sdk/wiki/ExperienceManager)) and features ([FeatureManager](https://github.com/convertcom/php-sdk/wiki/FeatureManager)), data handling ([DataManager](https://github.com/convertcom/php-sdk/wiki/DataManager)), traffic splitting ([BucketingManager](https://github.com/convertcom/php-sdk/wiki/BucketingManager)), rule evaluation ([RuleManager](https://github.com/convertcom/php-sdk/wiki/RuleManager)), API communication ([ApiManager](https://github.com/convertcom/php-sdk/wiki/ApiManager)), internal notifications ([EventManager](https://github.com/convertcom/php-sdk/wiki/EventManager)), segments ([SegmentsManager](https://github.com/convertcom/php-sdk/wiki/SegmentsManager)), and the underlying structure and settings (Config / Types).

We hope this tour has given you a solid understanding of how the SDK works and how you can use it effectively in your PHP projects!
