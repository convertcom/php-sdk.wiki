# Chapter 5: DataManager

Welcome back! In the previous chapters, we explored the [Context](https://github.com/convertcom/php-sdk/wiki/Context) object for individual visitors, the [ExperienceManager](https://github.com/convertcom/php-sdk/wiki/ExperienceManager) for A/B tests, and the [FeatureManager](https://github.com/convertcom/php-sdk/wiki/FeatureManager) for feature flags. You might have noticed a pattern: when we asked the SDK to make a decision (like "which variation should user123 see?" or "is dark-mode enabled?"), the managers didn't just guess. They needed information!

But where does all this information live? How does the SDK know about your specific experiments, features, targeting rules, and which variation 'user123' was assigned to last time?

## The Problem: Where Does Everything Live?

Imagine you're building a complex application. You have user settings, product information, application configuration, and maybe temporary data about the user's current session. Where do you keep all this data so different parts of your application can access it when needed? You probably use a database or some central configuration store.

The Convert SDK faces a similar challenge. It needs a central place to:

1.  **Store Project Setup:** Keep track of all the experiences, features, audiences, goals, etc., defined in your Convert account for your specific project.
2.  **Fetch Updates:** Get the latest version of this project setup from the Convert API or use data you provide directly.
3.  **Remember Visitor Decisions:** If 'user123' is assigned to 'variation-B' of the headline test, the SDK needs to remember this so they see the same headline consistently.
4.  **Store Visitor Segments:** Keep track of visitor properties or segments that might affect targeting.
5.  **Provide Data Access:** Allow other managers (like [ExperienceManager](https://github.com/convertcom/php-sdk/wiki/ExperienceManager) and [FeatureManager](https://github.com/convertcom/php-sdk/wiki/FeatureManager)) to easily retrieve the specific information they need.

How does the SDK manage this central pool of information?

## What is `DataManager`? The Project's Librarian

Meet the `DataManager`! Think of it as the **central librarian or database interface** for your Convert SDK project. It's responsible for holding and managing *all* the essential information.

Its key responsibilities are:

*   **The Bookshelf (Project Configuration):** It holds the entire configuration downloaded from Convert (or provided by you), including details about all your experiences, features, audiences, goals, etc.
*   **The Index Cards (Visitor State):** It keeps track of visitor-specific information, most importantly:
    *   Which variation a visitor has been assigned to for each experience (bucketing decisions).
    *   Any relevant visitor segments or properties.
*   **Fetching New Books (Data Retrieval):** It works with the [ApiManager](https://github.com/convertcom/php-sdk/wiki/ApiManager) to fetch the latest project configuration from Convert's servers.
*   **Checking Books Out (Providing Data):** It offers methods for other managers to look up specific pieces of information (e.g., "get me the details for the 'headline-test' experience" or "find the goal with ID '12345'").
*   **Using a Filing System (Data Persistence):** It uses a `DataStoreManager` (which wraps a PSR-16 compatible cache you provide) to save and retrieve visitor bucketing information so that decisions persist across HTTP requests.

> **PHP vs. JavaScript:** In the JavaScript SDK, the `DataStoreManager` uses a queue-based mechanism (`enqueue`/`releaseQueue`) with timeouts and async storage flags. The PHP SDK takes a much simpler approach: `DataStoreManager` is a **clean passthrough wrapper** with just `get()` and `set()` methods. All writes go directly to the underlying data store -- no queues, no batching, no timeouts. This is possible because PHP requests complete in milliseconds, so there's no need for the asynchronous complexity that the browser environment requires.

In short, `DataManager` is the single source of truth within the SDK for both the overall project setup and the state of individual visitors.

## How it's Used (Mostly Behind the Scenes)

As a developer using the SDK, you will **very rarely interact directly** with the `DataManager`. It's primarily an internal component used by other managers.

Remember how `Context->runExperience()` delegated to `ExperienceManager->selectVariation()`? And how `ExperienceManager->selectVariation()` immediately delegated further? That final delegation step often lands here, at the `DataManager`.

Let's revisit the flow when you ask for an experience variation:

1.  You call `$visitorContext->runExperience('headline-test')`.
2.  The `Context` calls `$experienceManager->selectVariation(...)`.
3.  The `ExperienceManager` calls `$dataManager->getBucketing('user123', 'headline-test', ...)` to handle the entire process.

Similarly, when the `FeatureManager` needs to know if a feature is enabled (`runFeature`), it asks the `DataManager` to perform the necessary bucketing checks across relevant experiences (`getBucketing`).

Even fetching basic information relies on the `DataManager`:

```php
// Inside ExperienceManager (simplified conceptual code)

// Method to get details of one experience
public function getExperience(string $key): ?array
{
    // Asks DataManager to find the entity named $key in the 'experiences' list
    $experienceData = $this->dataManager->getEntity($key, 'experiences');
    return $experienceData;
}

// Method to get a list of all experiences
public function getList(): array
{
    // Asks DataManager for the entire list of 'experiences'
    $allExperiences = $this->dataManager->getEntitiesList('experiences');
    return $allExperiences;
}
```

*   The `ExperienceManager` doesn't store the experience data itself; it asks the `DataManager` for it using methods like `getEntity` and `getEntitiesList`.

So, while you don't call `DataManager` methods directly, understanding its role is key to understanding how the SDK manages data and makes decisions.

## Under the Hood: How `DataManager` Works

Let's peek inside the library.

**1. Storing Project Configuration:**

*   When the SDK initializes ([Chapter 1: ConvertSDK / Core](https://github.com/convertcom/php-sdk/wiki/Core)), the [ApiManager](https://github.com/convertcom/php-sdk/wiki/ApiManager) fetches the configuration data (a large JSON object) from Convert's servers (if using an `sdkKey`).
*   This data is passed to the `DataManager` and stored internally in the `$_data` property (a `ConfigResponseData` object).
*   The `DataManager` provides helper methods to navigate this large structure efficiently:
    *   `getEntitiesList('experiences')`: Returns the array of all experience objects.
    *   `getEntity('headline-test', 'experiences')`: Finds and returns the specific experience with the key 'headline-test'.
    *   `getEntityById('100567', 'goals')`: Finds and returns the goal with the ID '100567'.

**2. Storing Visitor State:**

*   Decisions like "user123 gets variation-B" need to be remembered.
*   The `DataManager` uses an internal, in-memory cache (a PHP associative array called `$_bucketedVisitors`) to store these decisions for the current request. The structure looks like: `['account-project-user123' => ['bucketing' => ['exp1_id' => 'varB_id'], 'segments' => [...]]]`
*   **Persistence via PSR-16 Cache:** To remember decisions across HTTP requests, the `DataManager` uses a `DataStoreManager`. This is a thin wrapper around a data store object you provide (typically a PSR-16 compatible cache like Redis, Memcached, or a file-based cache).
    *   When the SDK is created via `ConvertSDK::create()`, the PSR-16 cache is automatically wired as the visitor data store.
    *   When `DataManager` stores a decision (using `putData`), it updates its internal `$_bucketedVisitors` array *and* calls `$this->_dataStoreManager->set()` directly to persist it.
    *   When `DataManager` needs a decision (using `getData`), it checks the internal array first, then asks the `DataStoreManager` to retrieve it from the persistent store, and merges the results.

> **PHP Simplification:** Unlike the JavaScript SDK which uses `enqueue()` to batch writes and `releaseQueue()` with timeouts, the PHP SDK calls `$this->_dataStoreManager->set()` directly. There is no queue, no batching, no async storage flag. Each `putData()` call writes through to the underlying cache immediately. This is the right model for PHP's synchronous, request-scoped execution.

```mermaid
graph LR
    DM[DataManager]
    cache["Internal Cache ($_bucketedVisitors array)"]
    dsm["DataStoreManager (Clean Passthrough)"]
    Store[(PSR-16 Cache <br/> e.g., Redis, Memcached, File)]

    subgraph DataManager Scope
        DM -- Reads/Writes --> cache
        DM -- Reads/Writes --> dsm
    end

    subgraph External Persistence
        dsm -- "get() / set()" --> Store
    end

    style Store fill:#eee,stroke:#333,stroke-width:1px
```

**3. Orchestrating Bucketing (`getBucketing`):**

This is where the `DataManager` truly acts as the central coordinator. When `$experienceManager->selectVariation()` calls `$dataManager->getBucketing('user123', 'headline-test', $attributes)`:

1.  **Check Cache/Store:** `DataManager` first calls its `getData('user123')` method. This checks the internal `$_bucketedVisitors` array. If not found there, it asks the `DataStoreManager` (if configured) to check the persistent store (e.g., Redis) for a previously saved decision for 'headline-test' for 'user123'.
2.  **Return Cached Decision (If Found):** If a valid, previous decision is found, `DataManager` retrieves the corresponding variation details and returns them immediately. Fast path!
3.  **Fetch Experience Details:** If no decision is cached, `DataManager` retrieves the full definition of the 'headline-test' experience (variations, rules, traffic split) from its stored project configuration (`$this->_data`).
4.  **Check Targeting Rules:** It uses the [RuleManager](https://github.com/convertcom/php-sdk/wiki/RuleManager) to evaluate the experience's targeting rules (audiences, locations) against the visitor's properties (`visitorProperties`, `locationProperties`).
5.  **Rules Fail:** If the visitor doesn't meet the targeting criteria, `DataManager` returns a `RuleError`.
6.  **Perform Bucketing:** If the rules pass, `DataManager` calls the [BucketingManager](https://github.com/convertcom/php-sdk/wiki/BucketingManager). It provides the visitor ID ('user123') and the traffic allocation defined for the variations of 'headline-test'. The `BucketingManager` calculates which variation ID the visitor falls into.
7.  **Store New Decision:** `DataManager` receives the chosen variation ID from the `BucketingManager`. It then calls its `putData('user123', ['bucketing' => ['headline-test-id' => 'chosen-variation-id']])` method. This saves the decision to the internal cache (`$_bucketedVisitors`) and also calls `$this->_dataStoreManager->set()` directly to persist it.
8.  **Return New Decision:** Finally, `DataManager` retrieves the full details of the chosen variation and returns the `BucketedVariation` array.

Here's a sequence diagram illustrating this flow:

```mermaid
sequenceDiagram
    participant EM as ExperienceManager
    participant DM as DataManager
    participant Cache as Internal Cache ($_bucketedVisitors)
    participant Store as DataStoreManager (PSR-16)
    participant RM as RuleManager
    participant BM as BucketingManager

    EM->>+DM: getBucketing('user123', 'headline-test', ...)
    DM->>+Cache: Get decision for 'user123'/'headline-test'?
    Cache-->>-DM: Not found
    DM->>+Store: get($storeKey)
    Store-->>-DM: Not found
    DM->>DM: Get 'headline-test' definition (rules, variations)
    DM->>+RM: Check rules match visitor properties?
    RM-->>-DM: Rules Pass
    DM->>+BM: getBucketForVisitor($buckets, 'user123', ...)
    BM-->>-DM: variationId = 'variation-B-id'
    DM->>+Cache: Store: $_bucketedVisitors[$storeKey] = $updatedData
    Cache-->>-DM: OK
    DM->>+Store: set($storeKey, $updatedData)
    Store-->>-DM: OK
    DM->>DM: retrieveVariation($experienceId, $variationId)
    DM-->>-EM: Return BucketedVariation array for 'variation-B'

```

## Code Dive: DataManager Implementation

Let's look at simplified snippets from `DataManager.php`.

**1. The Constructor (`DataManager.php`)**

Sets up dependencies and the optional DataStore.

```php
// File: packages/Data/src/DataManager.php (Simplified)

namespace ConvertSdk;

use ConvertSdk\Interfaces\BucketingManagerInterface;
use ConvertSdk\Interfaces\RuleManagerInterface;
use ConvertSdk\Event\Interfaces\EventManagerInterface;
use ConvertSdk\Interfaces\ApiManagerInterface;
use ConvertSdk\Interfaces\LogManagerInterface;
use OpenAPI\Client\Config;
use OpenAPI\Client\Model\ConfigResponseData;

final class DataManager implements DataManagerInterface
{
    private ConfigResponseData $_data;       // Holds the main project config
    private array $_bucketedVisitors = [];   // Internal cache (associative array)
    private ?DataStoreManagerInterface $_dataStoreManager;  // Wrapper for persistence

    public function __construct(
        Config $config,
        BucketingManagerInterface $bucketingManager,
        RuleManagerInterface $ruleManager,
        EventManagerInterface $eventManager,
        ApiManagerInterface $apiManager,
        ?LogManagerInterface $loggerManager = null,
    ) {
        // Store references to other managers
        $this->_bucketingManager = $bucketingManager;
        $this->_ruleManager = $ruleManager;
        $this->_eventManager = $eventManager;
        $this->_apiManager = $apiManager;
        $this->_loggerManager = $loggerManager;
        $this->_config = $config;

        // Store the main config data if provided initially
        $this->_data = $config->getData() ?? new ConfigResponseData();
        $this->_accountId = $this->_data->getAccountId();
        $project = $this->_data->getProject();
        $this->_projectId = $project ? $project->getId() : '';

        // Initialize the DataStoreManager if a dataStore is provided in config
        $this->_dataStoreManager = null;
        $rawDataStore = $config->getDataStore();
        if ($rawDataStore !== null) {
            $this->setDataStore($rawDataStore);
        }
    }

    // ...
}
```

*   Stores references to the managers it needs to collaborate with (`RuleManager`, `BucketingManager`, etc.).
*   Initializes the internal cache (`$_bucketedVisitors`) as an empty associative array (not a `Map` as in the JS SDK).
*   Sets up the `DataStoreManager` if a `dataStore` (like a PSR-16 cache) is configured for persistence.

**2. Accessing Project Data (`DataManager.php`)**

Methods to retrieve parts of the main configuration.

```php
// File: packages/Data/src/DataManager.php (Simplified)

// Inside DataManager class:

// Get the entire project configuration
public function getConfigData(): ConfigResponseData
{
    return $this->_data;
}

// Set (replace) the project configuration
public function setConfigData(ConfigResponseData $data): void
{
    if ($this->isValidConfigData($data)) {
        $this->_data = $data;
        $this->_accountId = $data->account_id ?? null;
        $this->_projectId = $data->project->id ?? null;
    }
}

// Get a whole list (e.g., all experiences)
public function getEntitiesList(string $entityType): array
{
    $mappedEntityType = DataEntities::DATA_ENTITIES_MAP[$entityType] ?? $entityType;
    // Dispatches to the correct getter on ConfigResponseData
    return match ($mappedEntityType) {
        'experiences' => $this->_data->getExperiences() ?? [],
        'audiences'   => $this->_data->getAudiences() ?? [],
        'goals'       => $this->_data->getGoals() ?? [],
        'locations'   => $this->_data->getLocations() ?? [],
        'segments'    => $this->_data->getSegments() ?? [],
        // ... other entity types
        default       => [],
    };
}

// Find a single item by its key (e.g., find experience with key 'headline-test')
public function getEntity(string $key, string $entityType): ?array
{
    return $this->_getEntityByField($key, $entityType, 'key');
}

// Find a single item by its ID (e.g., find goal with id '100567')
public function getEntityById(string $id, string $entityType): ?array
{
    return $this->_getEntityByField($id, $entityType, 'id');
}

// Internal helper used by getEntity and getEntityById
private function _getEntityByField(
    string $identity,
    string $entityType,
    string $identityField = 'key'
): ?array {
    $list = $this->getEntitiesList($entityType);
    foreach ($list as $entity) {
        if (!empty($entity) && (string)$entity[$identityField] === (string)$identity) {
            return $entity;
        }
    }
    return null; // Not found
}
```

*   These methods provide structured ways to access the `$_data` configuration object.

**3. Managing Visitor Data (`DataManager.php`)**

Methods for storing and retrieving visitor-specific decisions.

```php
// File: packages/Data/src/DataManager.php (Simplified)

// Inside DataManager class:

// Stores or updates data for a visitor
public function putData(string $visitorId, ?array $newData): void
{
    $storeKey = $this->getStoreKey($visitorId); // e.g., "account-project-visitor123"
    $storeDataObj = $this->getData($visitorId); // Get existing data

    $storeData = $storeDataObj ? [
        'bucketing' => $storeDataObj['bucketing'] ?? [],
        'locations' => $storeDataObj['locations'] ?? [],
        'segments'  => $storeDataObj['segments'] ?? [],
        'goals'     => $storeDataObj['goals'] ?? [],
    ] : [];

    $newDataArray = [
        'bucketing' => $newData['bucketing'] ?? [],
        'locations' => $newData['locations'] ?? [],
        'segments'  => $newData['segments'] ?? [],
        'goals'     => $newData['goals'] ?? [],
    ];

    // Only write if data actually changed
    $isChanged = !ObjectUtils::objectDeepEqual($storeData, $newDataArray);
    if ($isChanged) {
        $updatedData = ObjectUtils::objectDeepMerge($storeData, $newDataArray);
        $this->_bucketedVisitors[$storeKey] = $updatedData;

        // Enforce cache size limit
        if (count($this->_bucketedVisitors) > $this->_localStoreLimit) {
            reset($this->_bucketedVisitors);
            $oldestKey = key($this->_bucketedVisitors);
            unset($this->_bucketedVisitors[$oldestKey]);
        }

        // Write directly to persistent store (no queue!)
        if ($this->_dataStoreManager) {
            $this->_dataStoreManager->set($storeKey, $updatedData);
        }
    }
}

// Retrieves data for a visitor
public function getData(string $visitorId): ?array
{
    $storeKey = $this->getStoreKey($visitorId);
    // 1. Check fast internal cache first
    $memoryData = $this->_bucketedVisitors[$storeKey] ?? null;

    // 2. If DataStoreManager exists, check persistent store
    if ($this->_dataStoreManager) {
        $dataStoreData = $this->_dataStoreManager->get($storeKey) ?? [];
        return ObjectUtils::objectDeepMerge($memoryData ?? [], $dataStoreData);
    }

    return $memoryData;
}

// Helper to create a unique key for storage
public function getStoreKey(string $visitorId): string
{
    return "{$this->_accountId}-{$this->_projectId}-{$visitorId}";
}
```

*   `putData` updates both the internal cache (`$_bucketedVisitors`) and calls `$this->_dataStoreManager->set()` **directly** for persistent storage. No queue, no batching.
*   `getData` checks the in-memory array first, then the persistent store, merging the results.
*   A `LOCAL_STORE_LIMIT` (10,000 entries) prevents the in-memory array from growing unbounded. When exceeded, the oldest entry is evicted.

**4. Orchestrating Bucketing (`DataManager.php`)**

The core `getBucketing` method coordinates the process.

```php
// File: packages/Data/src/DataManager.php (Simplified)

// Inside DataManager class:

public function getBucketing(
    string $visitorId,
    string $key,
    BucketingAttributes $attributes
): array|RuleError|BucketingError|null {
    return $this->_getBucketingByField($visitorId, $key, 'key', $attributes);
}

private function _getBucketingByField(
    string $visitorId,
    string $identity,
    string $identityField,
    BucketingAttributes $attributes
): array|RuleError|BucketingError|null {

    // 1. Check rules (also checks cached bucketing internally)
    $experience = $this->matchRulesByField(
        $visitorId, $identity, $identityField, $attributes
    );

    if ($experience instanceof RuleError) {
        return $experience; // Rule check failed
    }
    if ($experience) {
        // 2. If rules pass, perform bucketing & store result
        return $this->_retrieveBucketing(
            $visitorId,
            $attributes->visitorProperties,
            $attributes->updateVisitorProperties,
            new ConfigExperience($experience),
            $attributes->forceVariationId,
            $attributes->enableTracking ?? true
        );
    }

    return null; // No matching experience found
}

private function _retrieveBucketing(
    string $visitorId,
    ?array $visitorProperties,
    ?bool $updateVisitorProperties,
    ConfigExperience $experience,
    ?string $forceVariationId = null,
    bool $enableTracking = true
): array|BucketingError|null {

    // Check if already bucketed in store
    $data = $this->getData($visitorId);
    $bucketing = $data['bucketing'] ?? [];
    $storedVariationId = $bucketing[(string)$experience->getId()] ?? null;

    if ($storedVariationId && $this->retrieveVariation($experience->getId(), (string)$storedVariationId)) {
        // Return stored decision
        $variationId = $storedVariationId;
    } else {
        // Build variation buckets: [variationId => trafficAllocation, ...]
        $buckets = array_reduce(
            $experience->getVariations(),
            function ($carry, $variation) {
                $carry[$variation['id']] = $variation['traffic_allocation'] ?? 100.0;
                return $carry;
            },
            []
        );

        // Ask BucketingManager to pick one
        $result = $this->_bucketingManager->getBucketForVisitor(
            $buckets, $visitorId, ['experienceId' => (string)$experience->getId()]
        );
        $variationId = $forceVariationId ?? $result['variationId'] ?? null;

        if (empty($variationId)) {
            return BucketingError::VariationNotDecided;
        }

        // Store the new decision directly (no queue!)
        $this->putData($visitorId, [
            'bucketing' => [(string)$experience->getId() => $variationId],
        ]);

        // Enqueue tracking event via ApiManager
        if ($enableTracking) {
            $this->_apiManager->enqueue($visitorId, /* tracking event */);
        }
    }

    // Build and return the BucketedVariation array
    $variation = $this->retrieveVariation($experience->getId(), (string)$variationId);
    return [
        'experienceId'   => $experience->getId(),
        'experienceName' => $experience->getName(),
        'experienceKey'  => $experience->getKey(),
        'id'             => $variation->getId(),
        'name'           => $variation->getName(),
        'key'            => $variation->getKey(),
        // ... other variation properties
    ];
}
```

*   This shows the high-level orchestration: check cache/rules first (`matchRulesByField`), then if needed, perform bucketing (`_retrieveBucketing` which uses `_bucketingManager`) and store the result (`putData`).
*   The `putData` call writes through to the PSR-16 cache immediately -- no queue, no timeout, no async flags.

## Conclusion

The `DataManager` is the unsung hero working tirelessly behind the scenes. It acts as the central library and filing system for the Convert SDK, holding all project configuration (experiences, features, etc.) and managing visitor-specific state like bucketing decisions and segments.

You've learned:

1.  Why a central data management component is necessary.
2.  That `DataManager` stores both project-wide configuration and visitor-specific state.
3.  How it uses an internal `$_bucketedVisitors` array and a persistent PSR-16 cache (via `DataStoreManager`) to remember visitor bucketing decisions across requests.
4.  That the PHP SDK's persistence model is **dramatically simpler** than the JavaScript SDK's -- no queue mechanism, no `enqueue`/`releaseQueue`, no timeouts, no async storage flag. Just direct `get()` and `set()` calls through a clean passthrough wrapper.
5.  That it orchestrates the bucketing process by coordinating with the [RuleManager](https://github.com/convertcom/php-sdk/wiki/RuleManager) and [BucketingManager](https://github.com/convertcom/php-sdk/wiki/BucketingManager).
6.  That you typically interact with it *indirectly* through other managers like [ExperienceManager](https://github.com/convertcom/php-sdk/wiki/ExperienceManager) and [FeatureManager](https://github.com/convertcom/php-sdk/wiki/FeatureManager).

We saw that when rules pass, the `DataManager` relies on the [BucketingManager](https://github.com/convertcom/php-sdk/wiki/BucketingManager) to perform the crucial step of actually assigning a visitor to a specific variation based on traffic percentages. How does that mathematical assignment work?

Let's dive into the hashing and allocation logic in the next chapter: [Chapter 6: BucketingManager](https://github.com/convertcom/php-sdk/wiki/BucketingManager)!
