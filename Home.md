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
- **Synchronous preview** — `$context->setPreview($experienceId, $variationId)` resolves immediately; there is nothing to await. See [QA & Preview](https://github.com/convertcom/php-sdk/wiki/qa-and-preview).

## Getting Started

- [How Convert Works](https://github.com/convertcom/php-sdk/wiki/how-convert-works)
- [Architecture Overview](https://github.com/convertcom/php-sdk/wiki/architecture-overview)
- [Data Model Reference](https://github.com/convertcom/php-sdk/wiki/data-model)
- [Quickstart Overview](https://github.com/convertcom/php-sdk/wiki/quickstart-overview)
- [Requirements & Constraints](https://github.com/convertcom/php-sdk/wiki/fullstack-constraints)

## PHP SDK

- [Quickstart](https://github.com/convertcom/php-sdk/wiki/Quickstart)
- [Installation](https://github.com/convertcom/php-sdk/wiki/Installation)
- [Initialization](https://github.com/convertcom/php-sdk/wiki/Initialization)
- [Configuration Options](https://github.com/convertcom/php-sdk/wiki/Configuration)
- [Return Types & DTOs](https://github.com/convertcom/php-sdk/wiki/ReturnTypes)
- [Code Examples](https://github.com/convertcom/php-sdk/wiki/CodeExamples)
- [Segments Manager](https://github.com/convertcom/php-sdk/wiki/SegmentsManager)

## Core Concepts

- [Experiences & Variations](https://github.com/convertcom/php-sdk/wiki/experiences-and-variations)
- [Feature Flags](https://github.com/convertcom/php-sdk/wiki/feature-flags)
- [Bucketing Algorithm](https://github.com/convertcom/php-sdk/wiki/bucketing-algorithm)
- [Rule Evaluation & Targeting](https://github.com/convertcom/php-sdk/wiki/rule-evaluation)
- [Segments](https://github.com/convertcom/php-sdk/wiki/segments)
- [Data Management](https://github.com/convertcom/php-sdk/wiki/data-management)
- [Event System](https://github.com/convertcom/php-sdk/wiki/event-system)
- [API Communication & Tracking](https://github.com/convertcom/php-sdk/wiki/api-communication)

## How-To Guides

- [Running Experiences](https://github.com/convertcom/php-sdk/wiki/running-experiences)
- [Running Features](https://github.com/convertcom/php-sdk/wiki/running-features)
- [Tracking Conversions](https://github.com/convertcom/php-sdk/wiki/tracking-conversions)
- [Visitor Context & Properties](https://github.com/convertcom/php-sdk/wiki/visitor-context)
- [Persistent DataStore](https://github.com/convertcom/php-sdk/wiki/persistent-datastore)
- [QA & Preview](https://github.com/convertcom/php-sdk/wiki/qa-and-preview)
- [Mutually Exclusive Experiments](https://github.com/convertcom/php-sdk/wiki/mutual-exclusion)
- [Server-Side Experimentation](https://github.com/convertcom/php-sdk/wiki/server-side-experimentation)
- [From Tracking Script to SDK](https://github.com/convertcom/php-sdk/wiki/from-tracking-script-to-sdk)
- [Direct Tracking Endpoint](https://github.com/convertcom/php-sdk/wiki/direct-tracking-endpoint)
- [Troubleshooting](https://github.com/convertcom/php-sdk/wiki/troubleshooting)

## Contributing

- [Testing](https://github.com/convertcom/php-sdk/wiki/Testing)
