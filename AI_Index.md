# PHP SDK Wiki — AI Agent Index

This index helps AI agents find the right documentation page without reading the entire wiki. **Read this file first, then load only the specific pages relevant to your task.**

## Page Origin

This wiki contains two types of pages:

- **Shared docs** (lowercase-hyphenated filenames) — Synced from the [backend wiki](https://github.com/nickolasgamba/convert-backend/wiki). These cover cross-SDK concepts and are identical across JS and PHP SDKs. Canonical source: `../backend.wiki/`.
- **PHP-specific docs** (CamelCase filenames) — Written for this SDK only: quickstart, installation, configuration, return types, code examples, segments manager, testing.

## Getting Started

| Page | When to read |
|------|-------------|
| [How Convert Works](how-convert-works) | High-level overview of the Convert platform and SDKs |
| [Architecture Overview](architecture-overview) | System architecture, module relationships, data flow |
| [Data Model Reference](data-model) | Entity relationships: Experience, Variation, Feature, Variable, Goal, Audience, Location |
| [Quickstart Overview](quickstart-overview) | Cross-SDK quickstart concepts before diving into PHP-specific setup |
| [Requirements & Constraints](fullstack-constraints) | SDK limitations, environment requirements, known constraints |

## PHP SDK Reference

| Page | When to read |
|------|-------------|
| [Quickstart](Quickstart) | Step-by-step PHP setup and first experiment |
| [Installation](Installation) | Install via Composer with PSR dependencies |
| [Initialization](Initialization) | `ConvertSDK::create()` factory, synchronous init, PSR discovery |
| [Configuration Options](Configuration) | Full SDK config reference with PSR integration |
| [Return Types & DTOs](ReturnTypes) | PHP readonly DTOs (`BucketedVariation`, `BucketedFeature`) and backed enums (`FeatureStatus`, `RuleError`) |
| [Code Examples](CodeExamples) | Complete PHP examples for all SDK methods |
| [Segments Manager](SegmentsManager) | PHP-specific segment evaluation, custom segments, default reporting segments |

## Core Concepts (Shared)

| Page | When to read |
|------|-------------|
| [Experiences & Variations](experiences-and-variations) | A/B test structure, variation assignment, activation |
| [Feature Flags](feature-flags) | Feature flag evaluation, variable values, feature status |
| [Bucketing Algorithm](bucketing-algorithm) | Hash-based visitor assignment, traffic allocation, deterministic bucketing |
| [Rule Evaluation & Targeting](rule-evaluation) | Audience matching, location matching, scheduling rules |
| [Segments](segments) | Visitor segmentation logic and custom segments |
| [Data Management](data-management) | Data access layer, project config, entity lookups |
| [Event System](event-system) | Event pub/sub, lifecycle hooks, custom events |
| [API Communication & Tracking](api-communication) | HTTP communication, config fetching, event tracking, queue management |

## How-To Guides (Shared)

| Page | When to read |
|------|-------------|
| [Running Experiences](running-experiences) | End-to-end guide: activate experiments, get variations for a visitor |
| [Running Features](running-features) | Feature flag usage: evaluate flags, get variable values |
| [Tracking Conversions](tracking-conversions) | Goal tracking, conversion events, revenue tracking |
| [Visitor Context & Properties](visitor-context) | Visitor identification, custom properties, cross-session persistence |
| [Persistent DataStore](persistent-datastore) | Custom data store integration for visitor state persistence |
| [Troubleshooting](troubleshooting) | Common issues, debugging techniques, diagnostic steps |

## Edge & Integrations (Shared)

| Page | When to read |
|------|-------------|
| [Cloudflare Workers](cloudflare-workers) | Edge-side experimentation using Cloudflare Workers |
| [LLM / AI Testing](llm-testing) | Server-side A/B testing for LLM prompts and responses via llms.txt |

## Contributing

| Page | When to read |
|------|-------------|
| [Testing](Testing) | PHPUnit setup, cross-SDK parity tests, static analysis |

## PHP-Specific Notes

| Topic | Key difference from JS SDK |
|-------|---------------------------|
| Initialization | `ConvertSDK::create($config)` — static factory, synchronous |
| HTTP | PSR-18 client, auto-discovered via php-http/discovery |
| Caching | PSR-16 cache serves dual purpose: config caching + visitor data persistence |
| Logging | PSR-3 LoggerInterface |
| Queue flush | `register_shutdown_function` — no setTimeout/timers |
| Return types | Readonly DTOs (`BucketedVariation`, `BucketedFeature`) and backed enums |
| Data persistence | PSR-16 cache automatically wired as DataStore (no DataStoreManager queue) |

## Module Dependency Map

```
ConvertSDK::create()
  ├── creates → Core
  ├── auto-discovers → PSR-18 HTTP Client
  ├── wires → PSR-16 Cache as DataStore
  └── registers → shutdown handler for queue flush
Core
  ├── creates → Context
  ├── fetches config via → ApiManager
  ├── fires events via → EventManager
  └── uses → DataManager
Context
  ├── runs experiments via → ExperienceManager
  ├── runs features via → FeatureManager
  ├── accesses data via → DataManager
  ├── evaluates segments via → SegmentsManager
  └── releases queues via → ApiManager
DataManager
  ├── buckets via → BucketingManager
  ├── matches rules via → RuleManager
  ├── enqueues tracking via → ApiManager
  └── fires events via → EventManager
```
