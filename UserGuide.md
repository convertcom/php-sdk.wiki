# User Guide

This guide covers everything you need to install, configure, and use the Convert PHP Fullstack SDK. It serves as a practical API reference complementing the [architectural deep-dive chapters](https://github.com/convertcom/php-sdk/wiki/Home) and the [Data Model Reference](https://github.com/convertcom/php-sdk/wiki/DataModel).

> **Scope:** This SDK is designed for **Fullstack projects** (server-side A/B testing, feature flags, and feature rollouts). It supports `a/b_fullstack` and `feature_rollout` experience types with `fullStackFeature` variation changes only.

## Table of Contents

1. [Requirements](#1-requirements)
2. [Installation](#2-installation)
3. [Initialization](#3-initialization)
4. [SDK Configuration Options](#4-sdk-configuration-options)
5. [Creating a User Context](#5-creating-a-user-context)
6. [Running Experiences](#6-running-experiences)
7. [Running Features](#7-running-features)
8. [Tracking Conversions](#8-tracking-conversions)
9. [Segments](#9-segments)
10. [Visitor Properties](#10-visitor-properties)
11. [Config Entity Lookup](#11-config-entity-lookup)
12. [Releasing Queues](#12-releasing-queues)
13. [Events](#13-events)
14. [Persistent DataStore](#14-persistent-datastore)
15. [Common Errors](#15-common-errors)

---

## 1. Requirements

- **PHP 8.2** or later
- A PSR-18 HTTP client (e.g., `guzzlehttp/guzzle ^7`)
- A PSR-17 HTTP factory (auto-discovered via `php-http/discovery`)

### PSR Standards

| Standard | Purpose | Required |
|----------|---------|----------|
| PSR-3 (`psr/log ^3.0`) | Logging interface | Bundled |
| PSR-16 (`psr/simple-cache ^3.0`) | Simple cache (config + visitor data) | Bundled |
| PSR-18 | HTTP client | User must install one |
| PSR-17 | HTTP message factories | User must install one |

### Fullstack Project Constraints

Fullstack projects differ from web-based projects. Key constraints:

#### General

All entities must have a unique identifier `key` (a `string`) when defined in the Convert web interface.

#### Audiences

The SDK does not manage persistence directly. You can provide your own DataStore (PSR-16 cache) to make user bucketing persistent. All audiences in a Fullstack project should be of type `transient`, where conditions are checked each time the visitor encounters the experience.

#### Segments

Segments represent audiences of type `segmentation`. Conditions are checked on every page view until they are met. In Fullstack projects, segments do not persist unless you provide a DataStore.

#### Rules

Rules are limited to the following types:

| Rule Type | Allowed Matching Types |
|-----------|----------------------|
| `generic_bool_key_value` | `equals` |
| `generic_numeric_key_value` | `equalsNumber`, `less`, `lessEqual` |
| `generic_text_key_value` | `matches`, `regexMatches`, `contains`, `endsWith`, `startsWith` |

Each rule must have a unique `key` (a `string`).

#### Experiences

Experiences are limited to:

| Type | Description |
|------|-------------|
| `a/b_fullstack` | A standard A/B experience |
| `feature_rollout` | An experience with only one non-original variation |

#### Features

Features support the following variable types:

| Type | Description |
|------|-------------|
| `boolean` | True/false |
| `integer` | Whole number |
| `string` | Text |
| `json` | JSON object or array |

#### Environments

All matching rules apply only to entities within the same `environment`. The default environments are `staging` and `production`.

---

## 2. Installation

```bash
composer require convertcom/php-sdk
```

### Dependencies

The SDK requires the following packages (pulled in automatically via Composer):

| Package | Version | Purpose |
|---------|---------|---------|
| `psr/log` | `^3.0` | PSR-3 logging interface |
| `psr/simple-cache` | `^3.0` | PSR-16 simple cache interface |
| `php-http/discovery` | `^1.19` | Auto-discovers PSR-18 HTTP client and PSR-17 factories |

You must also install a PSR-18 HTTP client. For example:

```bash
composer require guzzlehttp/guzzle
```

---

## 3. Initialization

> **Key difference from the JavaScript SDK:** The PHP SDK is fully **synchronous**. There is no `onReady()` Promise. The SDK is ready to use immediately after `ConvertSDK::create()` returns. Use `isReady()` to verify initialization succeeded.

### Using SDK Key

The SDK fetches the project configuration from Convert's CDN and caches it using the provided PSR-16 cache.

```php
use ConvertSdk\ConvertSDK;

$sdk = ConvertSDK::create([
    'sdkKey' => 'your-sdk-key',
    'sdkKeySecret' => 'xxx',  // required when using an authenticated SDK key
    'environment' => 'staging',
    'dataRefreshInterval' => 300000, // in milliseconds (5 minutes)
]);

if ($sdk->isReady()) {
    // SDK is ready — create a user context and run experiences
    $context = $sdk->createContext('visitor-123');
}
```

### Using Static Configuration

Provide a project configuration array directly. The config data can be fetched from `https://cdn-4.convertexperiments.com/api/v1/config/{account_id}/{project_id}`.

```php
use ConvertSdk\ConvertSDK;

$sdk = ConvertSDK::create([
    'data' => [/* your static project configuration array */],
    'environment' => 'staging',
]);

if ($sdk->isReady()) {
    $context = $sdk->createContext('visitor-123');
}
```

> **Note:** `ConvertSDK` is a static factory. Use `ConvertSDK::create()` — the constructor is private and cannot be called directly.

---

## 4. SDK Configuration Options

```php
use ConvertSdk\ConvertSDK;

$sdk = ConvertSDK::create([
    'sdkKey' => '',              // either this or 'data' is required
    'sdkKeySecret' => '',        // required when using an authenticated SDK key
    'environment' => 'production',
    'dataRefreshInterval' => 300000, // config cache TTL in ms (5 minutes)
    'data' => [],                // static project configuration (alternative to sdkKey)
    'logger' => [                 // optional logging configuration
        'logLevel' => \ConvertSdk\Enums\LogLevel::Debug,
        'customLoggers' => [$psrLogger],  // array of PSR-3 LoggerInterface instances
    ],
    'cache' => $psrCache,        // optional PSR-16 CacheInterface instance (e.g., Redis, Memcached)
    'dataStore' => null,         // optional visitor data store (defaults to the PSR-16 cache above)
    'bucketing' => [
        'hash_seed' => 9999,         // MurmurHash seed
        'max_traffic' => 10000,      // max hash value (100% traffic)
        'excludeExperienceIdHash' => false, // exclude experience ID from hash input
    ],
    'events' => [
        'batch_size' => 10,          // max events per network batch
    ],
    'network' => [
        'tracking' => true,          // set false to disable tracking events
        'cacheLevel' => 'default',   // 'low' for short-lived cache (dev only)
        'source' => 'php-sdk',       // SDK source identifier
    ],
    'rules' => [
        'keys_case_sensitive' => true,
        'comparisonProcessor' => null, // allows 3rd party comparison processor
        'negation' => '!',            // negation character for rule matching
    ],
    'api' => [
        'endpoint' => [
            'config' => 'https://cdn-4.convertexperiments.com/api/v1',
            'track' => 'https://[project_id].metrics.convertexperiments.com/v1',
        ],
    ],
]);
```

### PSR Standards Integration

| Config Key | PSR Standard | Interface | Default |
|------------|-------------|-----------|---------|
| `logger.customLoggers[]` | PSR-3 | `Psr\Log\LoggerInterface` | Empty array (no custom loggers) |
| `cache` | PSR-16 | `Psr\SimpleCache\CacheInterface` | `ConvertSdk\Cache\ArrayCache` (in-memory) |

The `cache` option serves a **dual purpose**: it stores both the fetched project configuration (with TTL) and visitor bucketing data for cross-request persistence. See [Persistent DataStore](#14-persistent-datastore) for details.

---

## 5. Creating a User Context

A `Context` ties all SDK actions to a specific visitor. A unique `visitorId` is required for deterministic bucketing. See [Context (Chapter 2)](https://github.com/convertcom/php-sdk/wiki/Context) for architectural details.

```php
use ConvertSdk\Interfaces\ContextInterface;

$context = $sdk->createContext(
    'visitor-unique-id',
    [
        'country' => 'US',
        'language' => 'en',
    ]
);
```

As long as the `visitorId` and experience configuration remain the same, bucketing stays consistent. To ensure consistency even when configuration changes, provide a [Persistent DataStore](#14-persistent-datastore).

### BucketingAttributes

Every context method that runs experiences or features accepts an optional `BucketingAttributes` object:

```php
use OpenAPI\Client\BucketingAttributes;

$attributes = new BucketingAttributes([
    'locationProperties' => ['url' => '/pricing'],
    'visitorProperties' => ['plan' => 'pro'],
    'updateVisitorProperties' => true,
    'enableTracking' => true,
    'environment' => 'staging',
    'typeCasting' => true,
    'experienceKeys' => ['specific-experience-key'],
]);
```

| Property | Type | Description |
|----------|------|-------------|
| `locationProperties` | `?array` | Key-value pairs used for evaluating experience locations |
| `visitorProperties` | `?array` | Key-value pairs used for evaluating experience audiences (overwrites same keys from context creation) |
| `updateVisitorProperties` | `?bool` | Whether to permanently update in-memory visitor properties |
| `enableTracking` | `?bool` | Whether to track bucketing events immediately (default: `true`) |
| `environment` | `?string` | Override environment for this call |
| `typeCasting` | `?bool` | Auto-convert feature variable values to the variable's defined type (default: `true`) |
| `experienceKeys` | `?array` | Limit feature evaluation to specific experiences only |

---

## 6. Running Experiences

### Run All Active Experiences

Loops through each active experience, evaluates targeting rules, and returns the selected variation for each.

```php
use ConvertSdk\DTO\BucketedVariation;
use OpenAPI\Client\BucketingAttributes;

/** @var BucketedVariation[] $variations */
$variations = $context->runExperiences();

// With attributes:
$variations = $context->runExperiences(new BucketingAttributes([
    'locationProperties' => ['url' => '/pricing'],
    'visitorProperties' => ['plan' => 'pro'],
    'enableTracking' => true,
]));
```

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `$attributes` | `BucketingAttributes\|null` | No | See [BucketingAttributes](#bucketingattributes) above |

**Returns:** `BucketedVariation[]`

### Run a Single Experience

Evaluates a single experience by its key.

```php
use ConvertSdk\DTO\BucketedVariation;
use OpenAPI\Client\BucketingAttributes;

/** @var BucketedVariation|null $variation */
$variation = $context->runExperience('experience-key');

// With attributes:
$variation = $context->runExperience('experience-key', new BucketingAttributes([
    'locationProperties' => ['url' => '/'],
    'visitorProperties' => ['country' => 'US'],
]));
```

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `$experienceKey` | `string` | Yes | The experience's unique key |
| `$attributes` | `BucketingAttributes\|null` | No | See [BucketingAttributes](#bucketingattributes) above |

**Returns:** `BucketedVariation|null` — `null` when the visitor is not bucketed (rule mismatch, inactive experience, etc.)

### BucketedVariation DTO

`BucketedVariation` is a `readonly` class with public properties:

| Property | Type | Description |
|----------|------|-------------|
| `experienceId` | `string` | The experience ID |
| `experienceKey` | `string` | The experience key |
| `variationId` | `string` | The variation ID |
| `variationKey` | `string` | The variation key |
| `changes` | `array` | The variation changes (feature change data) |

**Full example:**

```php
use ConvertSdk\ConvertSDK;
use ConvertSdk\DTO\BucketedVariation;

$sdk = ConvertSDK::create([
    'sdkKey' => 'your-sdk-key',
]);

if ($sdk->isReady()) {
    $context = $sdk->createContext('visitor-unique-id');

    /** @var BucketedVariation|null $variation */
    $variation = $context->runExperience('experience-key');

    if ($variation !== null) {
        echo $variation->experienceKey; // 'experience-key'
        echo $variation->variationKey;  // e.g. 'variation-1'
    }
}
```

---

## 7. Running Features

Features are resolved through variations of relevant experiences. See [Data Model > How Features Are Resolved](https://github.com/convertcom/php-sdk/wiki/DataModel#how-features-are-resolved) for the full resolution chain.

### Run All Features

Returns all features with their status and variable values for the visitor.

```php
use ConvertSdk\DTO\BucketedFeature;
use OpenAPI\Client\BucketingAttributes;

/** @var BucketedFeature[] $features */
$features = $context->runFeatures();

// With attributes:
$features = $context->runFeatures(new BucketingAttributes([
    'locationProperties' => ['url' => '/dashboard'],
    'visitorProperties' => ['tier' => 'premium'],
    'typeCasting' => true,
]));
```

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `$attributes` | `BucketingAttributes\|null` | No | See [BucketingAttributes](#bucketingattributes) above |

**Returns:** `BucketedFeature[]`

### Run a Single Feature

Returns a single feature's status and variable values for the visitor.

```php
use ConvertSdk\DTO\BucketedFeature;
use ConvertSdk\Enums\FeatureStatus;
use OpenAPI\Client\BucketingAttributes;

/** @var BucketedFeature|null $feature */
$feature = $context->runFeature('feature-key');

// With attributes and experience filter:
$feature = $context->runFeature('feature-key', new BucketingAttributes([
    'locationProperties' => ['url' => '/settings'],
    'visitorProperties' => ['role' => 'admin'],
    'typeCasting' => true,
    'experienceKeys' => ['specific-experience-key'],
]));
```

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `$key` | `string` | Yes | The feature's unique key |
| `$attributes` | `BucketingAttributes\|null` | No | See [BucketingAttributes](#bucketingattributes) above |

**Returns:** `BucketedFeature|null`

### BucketedFeature DTO

`BucketedFeature` is a `readonly` class with public properties:

| Property | Type | Description |
|----------|------|-------------|
| `featureId` | `string` | The feature ID |
| `featureKey` | `string` | The feature key |
| `status` | `FeatureStatus` | The feature status — a backed PHP enum (`FeatureStatus::Enabled` or `FeatureStatus::Disabled`) |
| `variables` | `array` | The feature variables with their resolved values |

**Full example:**

```php
use ConvertSdk\ConvertSDK;
use ConvertSdk\DTO\BucketedFeature;
use ConvertSdk\Enums\FeatureStatus;

$sdk = ConvertSDK::create([
    'sdkKey' => 'your-sdk-key',
]);

if ($sdk->isReady()) {
    $context = $sdk->createContext('visitor-unique-id');

    /** @var BucketedFeature|null $feature */
    $feature = $context->runFeature('feature-key');

    if ($feature !== null && $feature->status === FeatureStatus::Enabled) {
        echo 'Feature is enabled';
        print_r($feature->variables);
    }
}
```

---

## 8. Tracking Conversions

Sends a conversion event for a goal. The decision is made against the goal's configured triggering rules.

```php
use ConvertSdk\DTO\ConversionAttributes;
use ConvertSdk\DTO\GoalData;
use ConvertSdk\Enums\GoalDataKey;

$context->trackConversion('goal-key', new ConversionAttributes(
    ruleData: [
        'action' => 'buy',
    ],
    conversionData: [
        new GoalData(GoalDataKey::Amount, 10.3),
        new GoalData(GoalDataKey::ProductsCount, 2),
        new GoalData(GoalDataKey::TransactionId, 'transaction-unique-id'),
    ],
    conversionSetting: [
        'forceMultipleTransactions' => false,
    ],
));
```

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `$goalKey` | `string` | Yes | The goal's unique key |
| `$attributes` | `ConversionAttributes\|null` | No | Conversion attributes (see below) |

### ConversionAttributes DTO

`ConversionAttributes` is a `readonly` class:

| Property | Type | Description |
|----------|------|-------------|
| `ruleData` | `?array` | Key-value pairs used for goal rule matching |
| `conversionData` | `?array<GoalData>` | Transaction data entries (see below) |
| `conversionSetting` | `?array` | Tracking settings: `forceMultipleTransactions` (bool) — whether to accumulate revenue for the same visitor |

### GoalData DTO

`GoalData` is a `readonly` class:

| Property | Type | Description |
|----------|------|-------------|
| `key` | `GoalDataKey` | A backed PHP enum — one of: `Amount`, `ProductsCount`, `TransactionId`, `CustomDimension1`..`CustomDimension5` |
| `value` | `int\|float\|string` | The value for this key |

**Returns:** `RuleError|bool|null` — `null` on success, `false` if goal not found or rule failed, `RuleError` enum on rule mismatch.

---

## 9. Segments

### Run Custom Segments

Evaluates segment rules and updates custom segments in the user context.

```php
$context->runCustomSegments(['segment-key-1', 'segment-key-2'], [
    'ruleData' => ['enabled' => true],
]);
```

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `$segmentKeys` | `string[]` | Yes | List of segment keys to evaluate |
| `$attributes` | `?array` | No | Associative array with `ruleData` key-value pairs for segment matching |

**Returns:** `?array` — The matched custom segments, or `null` if none matched.

### Set Default Segments

Permanently updates the visitor's default segments for reporting. Only the following properties are included in Convert Reports:

- `browser`
- `devices`
- `source`
- `campaign`
- `visitorType`
- `country`

```php
$context->setDefaultSegments([
    'country' => 'US',
    'browser' => 'chrome',
    'devices' => 'desktop',
]);
```

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `$segments` | `array` | Yes | Key-value pairs merged with the initial visitor properties |

**Returns:** `void`

---

## 10. Visitor Properties

### Set a Single Attribute

```php
$context->setAttribute('weather', 'rainy');
```

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `$key` | `string` | Yes | The attribute key |
| `$value` | `mixed` | Yes | The attribute value |

**Returns:** `void`

### Set Multiple Attributes

Merges with existing attributes.

```php
$context->setAttributes([
    'weather' => 'rainy',
    'plan' => 'enterprise',
]);
```

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `$attributes` | `array` | Yes | Key-value pairs merged with existing visitor properties |

**Returns:** `void`

### Update Visitor Properties

Permanently updates all visitor properties used in audience evaluation via the data store.

```php
$context->updateVisitorProperties('visitor-unique-id', [
    'weather' => 'rainy',
    'plan' => 'enterprise',
]);
```

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `$visitorId` | `string` | Yes | The visitor ID |
| `$visitorProperties` | `array` | Yes | Key-value pairs merged with the stored visitor properties |

**Returns:** `void`

Visitor properties can also be updated inline when calling any experience/feature method by setting `updateVisitorProperties` to `true` in `BucketingAttributes`:

```php
use OpenAPI\Client\BucketingAttributes;

$variation = $context->runExperience('experience-key', new BucketingAttributes([
    'visitorProperties' => ['weather' => 'rainy'],
    'updateVisitorProperties' => true,
]));
```

---

## 11. Config Entity Lookup

### Get Config Entity by Key

Find a single entity in the project configuration by its `key`.

```php
use ConvertSdk\Enums\EntityType;

$experience = $context->getConfigEntity('experience-key', EntityType::Experience->value);
```

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `$key` | `string` | Yes | Entity key |
| `$entityType` | `string` | Yes | An `EntityType` enum value — one of: `audience`, `location`, `segment`, `feature`, `goal`, `experience`, `variation` |

**Returns:** `array` — The matching entity data.

### Get Config Entity by ID

Find a single entity in the project configuration by its numeric `id`.

```php
use ConvertSdk\Enums\EntityType;

$variation = $context->runExperience('experience-key');
if ($variation !== null) {
    $changes = $variation->changes;
    foreach ($changes as $change) {
        if (isset($change['data']['feature_id'])) {
            $feature = $context->getConfigEntityById(
                (string) $change['data']['feature_id'],
                EntityType::Feature->value
            );
        }
    }
}
```

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `$id` | `string` | Yes | Entity ID (as string) |
| `$entityType` | `string` | Yes | Same values as `getConfigEntity` above |

**Returns:** `array` — The matching entity data.

---

## 12. Releasing Queues

The SDK batches tracking events and sends them in network requests (configured via `events.batch_size`). You can manually flush all pending queues at any time.

> **Key difference from the JavaScript SDK:** `releaseQueues()` is **synchronous** and returns `void`, not a `Promise`. The PHP SDK also registers a `register_shutdown_function` handler that automatically flushes queues when the PHP process ends.

### Manual Release

```php
// From context
$context->releaseQueues();

// With a reason (for debugging)
$context->releaseQueues('page-exit');

// From SDK instance
$sdk->flush();
```

**Context `releaseQueues()` Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `$reason` | `?string` | No | Custom message for debugging |

**Returns:** `void`

### Automatic Shutdown Handler

The SDK registers a shutdown function during `ConvertSDK::create()`:

```php
register_shutdown_function(static function () use ($apiManager): void {
    if (function_exists('fastcgi_finish_request')) {
        fastcgi_finish_request(); // Send response to client before flushing
    }
    $apiManager->releaseQueue('shutdown');
});
```

This ensures that:
1. In PHP-FPM environments, the response is sent to the client first (`fastcgi_finish_request()`), then queued events are flushed without blocking the response.
2. In CLI or other SAPI environments, queues are flushed when the script exits.

You do **not** need to call `releaseQueues()` manually in typical PHP-FPM request lifecycles — the shutdown handler takes care of it. Manual release is useful for long-running processes or when you need immediate delivery.

---

## 13. Events

The SDK emits events that you can subscribe to for logging, analytics integrations, or debugging.

### Available Events

All events are defined as cases on the `SystemEvents` backed enum:

| Enum Case | String Value | Triggered By | Callback Data |
|-----------|-------------|--------------|---------------|
| `SystemEvents::Ready` | `ready` | SDK initialization complete | `[]` (empty array), with error as second arg on failure |
| `SystemEvents::Bucketing` | `bucketing` | Running experience(s) | `['visitorId' => string, 'experienceKey' => string, 'variationKey' => string]` |
| | | Running feature(s) | `['visitorId' => string, 'experienceKey' => string, 'featureKey' => string, 'status' => string]` |
| `SystemEvents::Conversion` | `conversion` | Tracking a conversion | `['visitorId' => string, 'goalKey' => string]` |
| `SystemEvents::LocationActivated` | `location.activated` | Location rules matched | Location data |
| `SystemEvents::LocationDeactivated` | `location.deactivated` | Location rules no longer matched | Location data |
| `SystemEvents::ConfigUpdated` | `config.updated` | Configuration refreshed | `[]` |
| `SystemEvents::Segments` | `segments` | Segments evaluated | Segment data |
| `SystemEvents::Audiences` | `audiences` | Audiences evaluated | Audience data |

### Subscribing to Events

Use the `on()` method on the SDK instance. The callback receives two arguments: `$args` (event data) and `$err` (exception or null).

```php
use ConvertSdk\ConvertSDK;
use ConvertSdk\Enums\EntityType;
use ConvertSdk\Enums\SystemEvents;

$sdk = ConvertSDK::create([
    'sdkKey' => 'your-sdk-key',
]);

// Ready event
$sdk->on(SystemEvents::Ready, function (mixed $args, mixed $err): void {
    if ($err !== null) {
        error_log('SDK initialization failed: ' . $err->getMessage());
        return;
    }
    echo "SDK is ready\n";
});

// Bucketing event (e.g., for analytics integration)
$sdk->on(SystemEvents::Bucketing, function (mixed $args, mixed $err): void {
    if ($err !== null) {
        error_log('Bucketing error: ' . $err->getMessage());
        return;
    }

    $visitorId = $args['visitorId'] ?? null;
    $experienceKey = $args['experienceKey'] ?? null;
    $variationKey = $args['variationKey'] ?? null;
    $featureKey = $args['featureKey'] ?? null;

    // Log or send to analytics
    error_log("Bucketed: visitor={$visitorId} experience={$experienceKey} variation={$variationKey}");
});

// Conversion event
$sdk->on(SystemEvents::Conversion, function (mixed $args, mixed $err): void {
    if ($err !== null) {
        error_log('Conversion error: ' . $err->getMessage());
        return;
    }

    $visitorId = $args['visitorId'] ?? null;
    $goalKey = $args['goalKey'] ?? null;
    error_log("Conversion: visitor={$visitorId} goal={$goalKey}");
});

// Config updated event
$sdk->on(SystemEvents::ConfigUpdated, function (mixed $args, mixed $err): void {
    if ($err !== null) {
        error_log('Config update error: ' . $err->getMessage());
        return;
    }
    echo "Configuration has been refreshed\n";
});
```

> **Note:** Events registered with `on()` that are flagged as deferred (e.g., `Ready`) will fire immediately if the event already occurred before the listener was registered. See [EventManager (Chapter 9)](https://github.com/convertcom/php-sdk/wiki/EventManager) for how the pub/sub system works internally.

---

## 14. Persistent DataStore

The PHP SDK uses a PSR-16 (`Psr\SimpleCache\CacheInterface`) cache for **dual purposes**:

1. **Config caching** — Stores the fetched project configuration with a TTL (controlled by `dataRefreshInterval`), avoiding redundant HTTP requests within the cache window.
2. **Visitor data persistence** — Stores visitor bucketing data, segments, and properties across requests when a persistent cache backend is used.

By default, the SDK uses `ConvertSdk\Cache\ArrayCache`, an in-memory implementation. This means bucketing decisions are lost between PHP requests. To persist data across requests, provide a PSR-16 cache backed by Redis, Memcached, or another persistent store.

### Using a Persistent Cache (Redis Example)

```php
use ConvertSdk\ConvertSDK;
use Symfony\Component\Cache\Adapter\RedisAdapter;
use Symfony\Component\Cache\Psr16Cache;

// Create a PSR-16 cache backed by Redis
$redisConnection = RedisAdapter::createConnection('redis://localhost:6379');
$psr6Cache = new RedisAdapter($redisConnection);
$cache = new Psr16Cache($psr6Cache);

$sdk = ConvertSDK::create([
    'sdkKey' => 'your-sdk-key',
    'cache' => $cache,  // PSR-16 CacheInterface
]);
```

### Using Memcached

```php
use Symfony\Component\Cache\Adapter\MemcachedAdapter;
use Symfony\Component\Cache\Psr16Cache;

$memcached = MemcachedAdapter::createConnection('memcached://localhost:11211');
$psr6Cache = new MemcachedAdapter($memcached);
$cache = new Psr16Cache($psr6Cache);

$sdk = ConvertSDK::create([
    'sdkKey' => 'your-sdk-key',
    'cache' => $cache,
]);
```

### Custom DataStore

If you need a separate store for visitor data (distinct from the config cache), pass the `dataStore` option. It must implement `Psr\SimpleCache\CacheInterface`:

```php
$sdk = ConvertSDK::create([
    'sdkKey' => 'your-sdk-key',
    'cache' => $configCache,      // Used for config caching
    'dataStore' => $visitorCache,  // Used for visitor data persistence
]);
```

When `dataStore` is not provided, the `cache` instance is used for both purposes.

### How Cross-Request Persistence Works

Without a persistent cache, each PHP request creates a fresh in-memory `ArrayCache`. Bucketing decisions are recalculated every request, which is deterministic (same visitor ID produces same bucketing) but incurs repeated computation.

With a persistent cache (Redis, Memcached, etc.):
- The first request calculates bucketing and stores results in the cache.
- Subsequent requests for the same visitor read from the cache, skipping bucketing computation.
- If the project configuration changes, the cached config expires based on `dataRefreshInterval`, and a fresh config is fetched automatically.

This is analogous to the JavaScript SDK's DataStore, but uses the standard PSR-16 interface instead of a custom `get`/`set` contract.

---

## 15. Common Errors

### SDK Initialization Failed

- **Cause:** Incorrect `sdkKey`, network issues, or no PSR-18 HTTP client installed
- **Solution:** Verify the `sdkKey` and ensure network connectivity. If using an authenticated key, ensure `sdkKeySecret` is also provided. Install a PSR-18 HTTP client (e.g., `composer require guzzlehttp/guzzle`).

### No PSR-18 HTTP Client Found

- **Cause:** `php-http/discovery` cannot find a PSR-18 HTTP client implementation
- **Solution:** Install one: `composer require guzzlehttp/guzzle` or any other PSR-18 compatible client.
- **Error message:** `No PSR-18 HTTP client found. Install one (e.g., guzzlehttp/guzzle ^7) or pass an explicit httpClient.`

### User Context Creation Failed

- **Cause:** Missing or empty `visitorId`, or SDK not initialized
- **Solution:** Ensure a valid, non-empty `visitorId` string is provided to `createContext()`. Check that `isReady()` returns `true` before creating contexts.

### Experience Not Found

- **Cause:** Incorrect `experienceKey` or experience not defined in the project
- **Solution:** Verify the `experienceKey` matches exactly. Ensure the experience is `active` (not `draft` or `paused`) and belongs to the correct `environment`.

### Feature Not Found

- **Cause:** Incorrect `featureKey` or feature not linked to any experience
- **Solution:** Verify the `featureKey`. Ensure at least one active experience has a variation with a `fullStackFeature` change linked to this feature.

### Visitor Not Bucketed (RuleError)

- **Cause:** The visitor's properties or location don't match the experience's audience/location rules
- **Solution:** Check that the `visitorProperties` and `locationProperties` in `BucketingAttributes` match the rules configured in Convert. The `RuleError` enum has two cases:
  - `RuleError::NoDataFound` — no matching data for the rule
  - `RuleError::NeedMoreData` — insufficient data provided to evaluate the rule

### Tracking Events Not Appearing

- **Cause:** Tracking is disabled, events are still queued, or the SDK key is invalid
- **Solution:** Ensure `network.tracking` is not `false` in the config. Call `releaseQueues()` or `flush()` to send pending events. Verify the SDK key. The shutdown handler should flush automatically in PHP-FPM, but in CLI scripts you may need to call `flush()` explicitly.

### Config Validation Failed

- **Cause:** The fetched or provided project configuration is malformed
- **Solution:** If using static `data`, verify the structure matches the Convert Serving API format. If using `sdkKey`, the CDN response may be temporarily invalid — the SDK will throw a `ConfigValidationException`.
