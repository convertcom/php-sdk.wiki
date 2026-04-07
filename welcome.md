# Convert Developer Documentation

Welcome to the Convert developer documentation. Everything you need to integrate A/B testing, feature flags, and personalization into your applications.

## Getting Started

| | |
|---|---|
| [Welcome & Overview](https://github.com/convertcom/php-sdk/wiki/how-convert-works) | What Convert does and how the SDK works |
| [Quickstart Overview](https://github.com/convertcom/php-sdk/wiki/quickstart-overview) | Get running with your first experiment in 5 steps |
| [JavaScript Quickstart](https://github.com/convertcom/php-sdk/wiki/javascript-quickstart) | npm/yarn install, init, first experiment |
| [PHP Quickstart](https://github.com/convertcom/php-sdk/wiki/php-quickstart) | Composer install, init, first experiment |

## Core Concepts

| | |
|---|---|
| [Architecture Overview](https://github.com/convertcom/php-sdk/wiki/architecture-overview) | SDK modules, managers, and initialization flow |
| [Data Model Reference](https://github.com/convertcom/php-sdk/wiki/data-model) | Experiences, Variations, Features, Goals, Audiences |
| [Experiences & Variations](https://github.com/convertcom/php-sdk/wiki/experiences-and-variations) | How A/B tests work |
| [Feature Flags](https://github.com/convertcom/php-sdk/wiki/feature-flags) | Feature rollouts and variable configuration |
| [Bucketing Algorithm](https://github.com/convertcom/php-sdk/wiki/bucketing-algorithm) | Deterministic visitor-to-variation assignment |
| [Rule Evaluation](https://github.com/convertcom/php-sdk/wiki/rule-evaluation) | Audience targeting and matching conditions |

## How-To Guides

| | |
|---|---|
| [Running Experiences](https://github.com/convertcom/php-sdk/wiki/running-experiences) | Run A/B tests and get variation assignments |
| [Running Features](https://github.com/convertcom/php-sdk/wiki/running-features) | Check feature flag status and variables |
| [Tracking Conversions](https://github.com/convertcom/php-sdk/wiki/tracking-conversions) | Track goals, revenue, and events |
| [Visitor Context & Properties](https://github.com/convertcom/php-sdk/wiki/visitor-context) | Create contexts, manage attributes, segments |
| [Persistent DataStore](https://github.com/convertcom/php-sdk/wiki/persistent-datastore) | Persist bucketing across sessions |

## SDK Reference

| JavaScript / TypeScript | PHP |
|---|---|
| [Installation](https://github.com/convertcom/php-sdk/wiki/javascript-installation) | [Installation](https://github.com/convertcom/php-sdk/wiki/php-installation) |
| [Initialization](https://github.com/convertcom/php-sdk/wiki/javascript-initialization) | [Initialization](https://github.com/convertcom/php-sdk/wiki/php-initialization) |
| [Configuration](https://github.com/convertcom/php-sdk/wiki/javascript-configuration) | [Configuration](https://github.com/convertcom/php-sdk/wiki/php-configuration) |
| [Code Examples](https://github.com/convertcom/php-sdk/wiki/javascript-code-examples) | [Code Examples](https://github.com/convertcom/php-sdk/wiki/php-code-examples) |
| [TypeScript Types](https://github.com/convertcom/php-sdk/wiki/javascript-types) | [Return Types & DTOs](https://github.com/convertcom/php-sdk/wiki/php-return-types) |
| [Build & Bundling](https://github.com/convertcom/php-sdk/wiki/javascript-build) | [Testing](https://github.com/convertcom/php-sdk/wiki/php-testing) |

## API Reference

The [API Reference](/reference) is auto-generated from our OpenAPI specs and includes an interactive "Try It" playground.

- **Convert Management API** — Manage accounts, projects, experiences, features, goals, audiences
- **Convert Serving API** — Fetch project config, track events, visitor data

## Edge & Integrations

| | |
|---|---|
| [Cloudflare Workers](https://github.com/convertcom/php-sdk/wiki/cloudflare-workers) | Zero-flicker edge experimentation |
| [LLM / AI Testing](https://github.com/convertcom/php-sdk/wiki/llm-testing) | Server-side A/B testing for AI crawlers via llms.txt |
