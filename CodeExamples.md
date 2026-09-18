# PHP SDK — Code Examples

Complete PHP code examples for all SDK methods.

## Creating a User Context

A `Context` ties all SDK actions to a specific visitor. A unique `visitorId` is required for deterministic bucketing.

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

As long as the `visitorId` and experience configuration remain the same, bucketing stays consistent. To ensure consistency even when configuration changes, provide a persistent DataStore (see [Configuration](Configuration#persistent-datastore)).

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
| `enableTracking` | `?bool` | Whether to enqueue the bucketing tracking event (default: `true`). `false` suppresses **only** the event — the decision is still written to the data store, so bucketing stays sticky for later calls |
| `environment` | `?string` | Override environment for this call |
| `typeCasting` | `?bool` | Auto-convert feature variable values to the variable's defined type (default: `true`). Read on the feature path only |
| `experienceKeys` | `?array` | Limit feature evaluation to specific experiences. Read on the feature path only, and honoured by both `runFeature()` and `runFeatures()` |
| `ignoreLocationProperties` | `?bool` | Skip location matching for this call — no location properties need be supplied and none are consulted (default: `false`); audience and environment gating are unaffected; only the boolean `true` bypasses — any other value, including the string `'true'`, is ignored |
| `forceVariationId` | `?string` | Force a specific variation instead of bucketing the visitor — **not** preview: environment, location, and audience gating still apply. Preview bypasses every gate and resolves before any bucketing; this steers selection inside normal gating |

All four run methods — `runExperience()`, `runExperiences()`, `runFeature()`, and `runFeatures()` — honour the same per-call control set. `Context` forwards the whole `BucketingAttributes` object on every one of them — through `ExperienceManager` or `FeatureManager` to `DataManager`, where the controls are read — so `enableTracking`, `ignoreLocationProperties`, and `forceVariationId` behave identically whether you are running an experience or a feature. `typeCasting` and `experienceKeys` are the two exceptions: only the feature path reads them, and they are inert on `runExperience()` and `runExperiences()`.

`forceVariationId` is scoped to the experience it names: it binds only if the id resolves to a variation on *that* experience, and is otherwise ignored so normal selection proceeds — so on a run-all call, a single id binds on at most one experience and is inert on the rest. It also overrides a conflicting stored decision: a previously persisted variation does not win over an explicit force.

---

## Running Experiences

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

### Full Experience Example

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

### Location-Scoped Bucketing

Pass `BucketingAttributes` to scope bucketing to a specific location:

```php
use OpenAPI\Client\BucketingAttributes;

$variation = $context->runExperience('checkout-flow', new BucketingAttributes([
    'locationProperties' => ['page' => '/checkout'],
]));
```

---

## Running Features

Features are resolved through variations of relevant experiences.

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
    'experienceKeys' => ['specific-experience-key'],
]));
```

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `$attributes` | `BucketingAttributes\|null` | No | See [BucketingAttributes](#bucketingattributes) above |

**Returns:** `BucketedFeature[]`

`experienceKeys` narrows which **experiences** are bucketed, not which features come back. Every
declared feature is still present in the result, and a feature carried only by an excluded
experience is returned with status `Disabled` rather than omitted. `null` and an empty array both
mean "every experience" — `[]` is not "match nothing". Keys that match no experience in the
config are ignored, so a list of only unknown keys buckets nothing and every feature comes back
`Disabled`; the order of the keys is irrelevant, since `DataManager::getEntities()` resolves them
against the config list. `runFeature()` applies the same experience filter, narrowed further to
the one feature key you name.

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

### Full Feature Example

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

### Resolve All Features with Iteration

```php
$features = $context->runFeatures();

foreach ($features as $feature) {
    echo "{$feature->featureKey}: {$feature->status->value}\n";
    foreach ($feature->variables as $key => $value) {
        echo "  {$key} = {$value}\n";
    }
}
```

---

## Experiment Preview

Force a context to decide a specific variation of a specific experience, bypassing every normal gate — audiences, segments, locations, environment, experience and variation status, traffic allocation, stored decisions, and the bucketing hash. This is how you render a QA preview of a variation a real visitor would not be bucketed into.

### setPreview()

```php
$context = $sdk->createContext('qa-visitor');

// Force the experience whose id is 100200 to decide variation 300400
$context->setPreview('100200', '300400');

// When 'homepage-redesign' is the key of experience 100200, the forced
// variation is returned regardless of targeting or bucketing
$variation = $context->runExperience('homepage-redesign');
```

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `$experienceId` | `string` | Yes | The experience id to preview (numeric string) |
| `$variationId` | `string` | Yes | The variation id to force (numeric string) |

**Returns:** `void`

Resolution happens **eagerly**, inside `setPreview()` — not lazily on the next `runExperience()` call — so whether the context is in preview mode is decided once.

### Zero-trace guarantee

Once a preview target resolves, the context is **zero-trace for its entire lifetime**: no tracking events are enqueued and no visitor state is persisted for **any** experience, feature, or conversion run through it — not just the previewed one. Other experiences still evaluate and return normally, so the page stays coherent; nothing is recorded. Suppression happens at enqueue time, so the shutdown flush has nothing of this context's to send either.

Zero-trace is scoped to the `Context` instance. Other contexts created from the same SDK are unaffected and keep tracking normally.

The previewed decision is a forced value, not a bucketing outcome, so no `SystemEvents::Bucketing` event fires for it either.

### Inert on bad input

An unknown experience or variation id makes `setPreview()` a no-op — the context behaves fully normally, with bucketing and tracking intact. A warning is logged naming the id.

A preview target that is absent from the config the SDK currently holds (a draft, a paused experience, or one from another environment) is fetched on demand via a single-experience config request (`?exp={experienceId}`, with `_conv_low_cache=1` forced) and memoized for **60 seconds** under a `preview_{experienceId}` cache key — never the normal config cache key. The resolved experience lives on that `Context` instance only; it never leaks into the shared config other contexts read.

Calling `setPreview()` again overwrites the previous target (last write wins) — one preview target per context.

### Preview links

The canonical link format is `convert_preview={experienceId}.{variationId}`. Your application extracts the raw query-string value and parses it with `PreviewParam` — the SDK never reads superglobals itself:

```php
use ConvertSdk\Preview\PreviewParam;

$parsed = PreviewParam::parse($_GET['convert_preview'] ?? '');

if ($parsed !== null) {
    $context->setPreview($parsed['experienceId'], $parsed['variationId']);
}
```

`PreviewParam::parse()` returns `['experienceId' => string, 'variationId' => string]` for a well-formed value, or `null` when it is malformed. Both ids must be non-negative integer strings, dot-separated, with no surrounding whitespace or trailing characters.

Query parameters don't survive navigation, so back the parameter with a short-lived cookie — see [QA & Preview](qa-and-preview) for the full server-side pattern, and [Configuration → QA Debug Token](Configuration#qa-debug-token) for the separate `debugToken` option that loads every draft and paused experience at once.

---

## Tracking Conversions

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
| `$attributes` | `ConversionAttributes\|null` | No | Conversion attributes (see [Return Types](ReturnTypes)) |

**Returns:** `RuleError|bool|null` — `null` on success, `false` if goal not found or rule failed, `RuleError` enum on rule mismatch.

### Simple Conversion (No Revenue)

```php
$result = $context->trackConversion('signup-completed');
```

### Goal Rule Matching

If a goal has targeting rules, pass `ruleData` to evaluate them:

```php
use ConvertSdk\DTO\ConversionAttributes;

$context->trackConversion('checkout-goal', new ConversionAttributes(
    ruleData: ['page_type' => 'checkout', 'cart_value' => 100],
));
```

### Revenue Reporting

```php
use ConvertSdk\DTO\ConversionAttributes;
use ConvertSdk\DTO\GoalData;
use ConvertSdk\Enums\GoalDataKey;

$context->trackConversion('purchase-completed', new ConversionAttributes(
    conversionData: [
        new GoalData(GoalDataKey::Amount, 99.99),
        new GoalData(GoalDataKey::ProductsCount, 3),
        new GoalData(GoalDataKey::TransactionId, 'txn-abc-123'),
    ],
));
```

When `conversionData` is present, the SDK sends **two events**: a conversion event and a transaction event (with the goal data).

### Force Multiple Transactions

By default, each goal fires **once per visitor**. For recurring transactions (e.g., subscription renewals), override deduplication:

```php
use ConvertSdk\DTO\ConversionAttributes;
use ConvertSdk\DTO\GoalData;
use ConvertSdk\Enums\GoalDataKey;
use ConvertSdk\Enums\ConversionSettingKey;

$context->trackConversion('subscription-renewal', new ConversionAttributes(
    conversionData: [
        new GoalData(GoalDataKey::Amount, 29.99),
        new GoalData(GoalDataKey::TransactionId, 'renewal-456'),
    ],
    conversionSetting: [
        ConversionSettingKey::ForceMultipleTransactions->value => true,
    ],
));
```

#### Behavior Matrix

| Scenario | Conversion Event | Transaction Event |
|---|---|---|
| First trigger, no goal data | Sent | Not sent |
| First trigger, with goal data | Sent | Sent |
| Repeat trigger, no force | Not sent | Not sent |
| Repeat trigger, force=true, no goal data | Not sent | Not sent |
| Repeat trigger, force=true, with goal data | Not sent | Sent |

---

## Segments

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

## Visitor Properties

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

### Inline Update via BucketingAttributes

Visitor properties can also be updated inline when calling any experience/feature method:

```php
use OpenAPI\Client\BucketingAttributes;

$variation = $context->runExperience('experience-key', new BucketingAttributes([
    'visitorProperties' => ['weather' => 'rainy'],
    'updateVisitorProperties' => true,
]));
```

---

## Config Entity Lookup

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

## Releasing Queues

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

You do **not** need to call `releaseQueues()` manually in typical PHP-FPM request lifecycles. Manual release is useful for long-running processes or when you need immediate delivery.

---

## Events

The SDK emits events that you can subscribe to for logging, analytics integrations, or debugging.

### Subscribing to Events

Use the `on()` method on the SDK instance. The callback receives two arguments: `$args` (event data) and `$err` (exception or null).

> **`Core::on()` takes a `string`, not the enum.** Its signature is `on(string $event, callable $fn): void`, and PHP does not coerce a backed enum to its backing type — passing `SystemEvents::Ready` throws a `TypeError`. Always unwrap it with `->value` (or pass the literal `'ready'`).

```php
use ConvertSdk\ConvertSDK;
use ConvertSdk\Enums\SystemEvents;

$sdk = ConvertSDK::create([
    'sdkKey' => 'your-sdk-key',
]);

// Ready event
$sdk->on(SystemEvents::Ready->value, function (mixed $args, mixed $err): void {
    if ($err !== null) {
        error_log('SDK initialization failed: ' . $err->getMessage());
        return;
    }
    echo "SDK is ready\n";
});

// Bucketing event (e.g., for analytics integration)
$sdk->on(SystemEvents::Bucketing->value, function (mixed $args, mixed $err): void {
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
$sdk->on(SystemEvents::Conversion->value, function (mixed $args, mixed $err): void {
    if ($err !== null) {
        error_log('Conversion error: ' . $err->getMessage());
        return;
    }

    $visitorId = $args['visitorId'] ?? null;
    $goalKey = $args['goalKey'] ?? null;
    error_log("Conversion: visitor={$visitorId} goal={$goalKey}");
});

// Config updated event
$sdk->on(SystemEvents::ConfigUpdated->value, function (mixed $args, mixed $err): void {
    if ($err !== null) {
        error_log('Config update error: ' . $err->getMessage());
        return;
    }
    echo "Configuration has been refreshed\n";
});
```

> **Note:** Events registered with `on()` that are flagged as deferred (e.g., `Ready`) will fire immediately if the event already occurred before the listener was registered.

### Available Events

| Enum Case | String Value | Triggered By | Callback Data |
|-----------|-------------|--------------|---------------|
| `SystemEvents::Ready` | `ready` | SDK initialization complete | `[]` (empty array), with error as second arg on failure |
| `SystemEvents::ConfigUpdated` | `config.updated` | Configuration refreshed | `[]` |
| `SystemEvents::Bucketing` | `bucketing` | Running experience(s) | `['visitorId' => string, 'experienceKey' => ?string, 'variationKey' => ?string]` |
| | | Running feature(s) | `['visitorId' => string, 'experienceKey' => ?string, 'featureKey' => ?string, 'status' => ?string]` |
| `SystemEvents::Conversion` | `conversion` | Tracking a conversion | `['visitorId' => string, 'goalKey' => string]` |
| `SystemEvents::LocationActivated` | `location.activated` | Location rules matched | `['visitorId' => string, 'location' => ['id' => ?string, 'key' => ?string, 'name' => ?string]]` |
| `SystemEvents::LocationDeactivated` | `location.deactivated` | Location rules no longer matched | Same shape as `location.activated` |
| `SystemEvents::ApiQueueReleased` | `api.queue.released` | Tracking batch POSTed — success **and** failure | Success: `['reason' => ?string, 'result' => mixed, 'visitors' => array]`. Failure: `['reason' => ?string, 'error' => string]` plus the exception as the second callback arg |

**Defined but never emitted.** These cases exist on the enum for cross-SDK parity, but nothing in the PHP SDK fires them — subscribing to one is a no-op:

| Enum Case | String Value |
|---|---|
| `SystemEvents::Segments` | `segments` |
| `SystemEvents::Audiences` | `audiences` |
| `SystemEvents::DataStoreQueueReleased` | `datastore.queue.released` |

`Ready`, `ConfigUpdated`, `Bucketing`, `Conversion`, `LocationActivated`, and `LocationDeactivated` are fired as **deferred** events — a listener registered after the event already occurred still fires immediately. `ApiQueueReleased` is not deferred.
