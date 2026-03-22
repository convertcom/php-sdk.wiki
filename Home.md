# Convert PHP SDK

The Convert PHP SDK allows developers to integrate **A/B testing**, **feature flags**, and *personalization* into their PHP applications. It manages different user *experiences* and *features* based on visitor data and defined rules, while tracking visitor interactions and *conversions*.

**Source Repository:** [php-sdk](https://github.com/convertcom/php-sdk)

```mermaid
flowchart TD
    A0["ConvertSDK / Core"]
    A1["Context"]
    A2["DataManager"]
    A3["RuleManager"]
    A4["BucketingManager"]
    A5["ApiManager"]
    A6["ExperienceManager"]
    A7["FeatureManager"]
    A8["EventManager"]
    A9["SegmentsManager"]
    A10["Config / Types"]
    A0 -- "Creates" --> A1
    A0 -- "Fetches config via" --> A5
    A0 -- "Fires events via" --> A8
    A1 -- "Runs experiments via" --> A6
    A1 -- "Runs features via" --> A7
    A1 -- "Accesses data via" --> A2
    A1 -- "Evaluates segments via" --> A9
    A1 -- "Releases queues via" --> A5
    A2 -- "Buckets via" --> A4
    A2 -- "Matches rules via" --> A3
    A2 -- "Enqueues tracking via" --> A5
    A2 -- "Fires events via" --> A8
    A2 -- "Uses types from" --> A10
    A6 -- "Gets data/buckets via" --> A2
    A7 -- "Gets data/buckets via" --> A2
    A9 -- "Matches rules via" --> A3
    A9 -- "Stores data via" --> A2
    A0 -- "Uses" --> A2
```

## Key Differences from the JavaScript SDK

The PHP SDK shares the same architecture and bucketing algorithm as the [JavaScript SDK](https://github.com/convertcom/javascript-sdk/wiki), ensuring cross-SDK deterministic variation assignment. However, it is adapted for PHP's request-scoped execution model:

- **Synchronous execution** — No Promises or async/await. All methods return results immediately.
- **Static factory** — `ConvertSDK::create($config)` replaces `new ConvertSDK($config)`.
- **PSR integration** — Uses PSR-3 (logging), PSR-16 (caching and data persistence), and PSR-18 (HTTP client).
- **No timeouts or timers** — PHP requests complete in milliseconds; queue flushing uses `register_shutdown_function` instead of `setTimeout`.
- **PSR-16 cache as data store** — The same cache used for config caching automatically serves as the visitor data store for cross-request persistence.
- **Typed DTOs** — Return types use readonly PHP classes (`BucketedVariation`, `BucketedFeature`) and backed enums (`FeatureStatus`, `RuleError`).

## User Guide

- [User Guide](https://github.com/convertcom/php-sdk/wiki/UserGuide) — Installation, configuration, and API reference for all SDK methods
- [Data Model Reference](https://github.com/convertcom/php-sdk/wiki/DataModel) — Entity relationships: Experience, Variation, Change, Feature, Variable, Goal, Audience, Location

## Core Modules

1. [ConvertSDK / Core](https://github.com/convertcom/php-sdk/wiki/Core)
2. [Context](https://github.com/convertcom/php-sdk/wiki/Context)
3. [ExperienceManager](https://github.com/convertcom/php-sdk/wiki/ExperienceManager)
4. [FeatureManager](https://github.com/convertcom/php-sdk/wiki/FeatureManager)
5. [DataManager](https://github.com/convertcom/php-sdk/wiki/DataManager)
6. [BucketingManager](https://github.com/convertcom/php-sdk/wiki/BucketingManager)
7. [RuleManager](https://github.com/convertcom/php-sdk/wiki/RuleManager)
8. [ApiManager](https://github.com/convertcom/php-sdk/wiki/ApiManager)
9. [EventManager](https://github.com/convertcom/php-sdk/wiki/EventManager)
10. [SegmentsManager](https://github.com/convertcom/php-sdk/wiki/SegmentsManager)
11. [Config / Types](https://github.com/convertcom/php-sdk/wiki/ConfigTypes)
