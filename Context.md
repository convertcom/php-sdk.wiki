# Chapter 2: Context

Welcome back! In [Chapter 1: ConvertSDK / Core](https://github.com/convertcom/php-sdk/wiki/Core), we learned how to initialize the main SDK object — our orchestra conductor. We finished by creating a special object for a single website visitor using `$convert->createContext($visitorId, $visitorAttributes)`.

But what *is* this `Context` object, and what can we do with it? Let's find out!

## The Problem: Managing Individual Visitors

Imagine your website is like a busy theme park. The `Core` object is the park management — it knows about all the rides (experiments) and attractions (features). However, park management doesn't interact directly with every single visitor.

When a visitor arrives ('user123' lands on your homepage), you need a way to:

1. **Identify them uniquely:** Know this is 'user123'.
2. **Give them the right experience:** If you're testing two different welcome messages (A/B test), ensure 'user123' consistently sees *one* version throughout their visit.
3. **Track their actions:** If 'user123' signs up after seeing a specific welcome message, you need to record that success for *that specific message* and *that specific user*.

How do you manage all this personalized information and interaction for *just one visitor* among potentially thousands?

## What is `Context`? Your Visitor's Personal Guide

The `Context` object is the answer! Think of it as a **personalized guide and wristband** given to each visitor when they enter your theme park (website).

* **Identification:** The guide knows the visitor's unique ID (`$visitorId`).
* **Personalization:** It keeps track of which specific version of an experiment (like which welcome message) the visitor should see.
* **Interaction Point:** You use this guide to ask questions like "Which experiment variation should this visitor see?" or to tell it "This visitor just completed a goal!".
* **State:** It can hold information about the visitor (like `browser => 'chrome'` or `country => 'USA'`) which might influence which experiments or features they are eligible for.

Every action you perform using a specific `Context` object is tied directly to the `$visitorId` it was created with.

## Using the Context: Running an Experiment

Let's go back to the A/B test from Chapter 1: testing two headlines to see which gets more sign-ups. We already initialized the SDK and created a context for 'user123'.

```php
// Remember from Chapter 1:
// '$convert' is the initialized Core instance
// Create a context for 'user123'
$visitorContext = $convert->createContext('user123', ['device' => 'mobile']);

// Now, let's use the context!
// Assume your headline A/B test is called 'headline-test' in Convert
$experienceKey = 'headline-test';

// Ask the context which variation 'user123' should see
$decision = $visitorContext->runExperience($experienceKey);

if ($decision !== null) {
    echo "Variation key: " . $decision->variationKey . "\n";
    echo "Experience key: " . $decision->experienceKey . "\n";
}
```

* `$visitorContext->runExperience($experienceKey)` is the core action here. We're asking the personal guide (`$visitorContext`) which specific variation of the `'headline-test'` ride this visitor should experience.
* `$experienceKey`: This is the unique identifier for your experiment (you set this up in your Convert account).

**What does `runExperience` give back?**

It returns a `BucketedVariation` readonly DTO object or `null`. It looks like this:

```php
// BucketedVariation object properties:
$decision->experienceId;    // string — "300011111"
$decision->experienceKey;   // string — "headline-test"
$decision->variationId;     // string — "700066666"
$decision->variationKey;    // string — "variation-B"
$decision->changes;         // array — variation changes (feature flags, etc.)
```

This tells you that for `user123`, the SDK decided they should see `variation-B`. Now your application code can use this information to display the correct headline.

If the visitor doesn't qualify for the experiment based on rules, `runExperience` returns `null`.

**Other Context Actions:**

The `Context` object isn't just for A/B tests. You use it for other common tasks too:

* `runFeature($featureKey, $attributes)`: Checks if a feature flag is enabled for this visitor and gets its details. ([FeatureManager](https://github.com/convertcom/php-sdk/wiki/FeatureManager) handles the logic).
* `trackConversion($goalKey, $attributes)`: Records that this visitor completed a specific goal (like clicking a sign-up button). ([DataManager](https://github.com/convertcom/php-sdk/wiki/DataManager) helps process this).
* `runExperiences($attributes)`: Runs *all* active experiments the visitor qualifies for at once.
* `runFeatures($attributes)`: Checks *all* relevant feature flags for the visitor.
* `setAttribute($key, $value)`: Updates a single visitor attribute.
* `setAttributes($attributes)`: Updates multiple visitor attributes at once.

All these methods work similarly: you call them on the specific visitor's `Context` object, and the action is tied to that visitor's ID.

## Under the Hood: How `runExperience` Works

When you call `$visitorContext->runExperience('headline-test')`, what happens inside the SDK?

1. **Check Visitor ID:** The `Context` object confirms it has a valid `$visitorId` ('user123').
2. **Gather Properties:** It looks at the visitor's properties. This includes properties provided when creating the context (like `['device' => 'mobile']`) and potentially other stored properties. It also includes any temporary properties you might pass directly to `runExperience`.
3. **Delegate to ExperienceManager:** The `Context` itself doesn't decide the variation. It passes the `$visitorId`, the `$experienceKey` ('headline-test'), and all the gathered properties to the [ExperienceManager](https://github.com/convertcom/php-sdk/wiki/ExperienceManager).
4. **ExperienceManager Decides:** The [ExperienceManager](https://github.com/convertcom/php-sdk/wiki/ExperienceManager) is the specialist. It checks if the experiment exists, if it's running, if the visitor meets any targeting rules (like "only show to mobile users"), and then uses "bucketing" (managed by the [BucketingManager](https://github.com/convertcom/php-sdk/wiki/BucketingManager)) to consistently assign the visitor to a variation.
5. **Return Result:** The [ExperienceManager](https://github.com/convertcom/php-sdk/wiki/ExperienceManager) sends the result (the chosen variation details or an error) back to the `Context`.
6. **Fire Event:** The `Context` notifies other parts of the system that a bucketing decision was made by firing an event using the [EventManager](https://github.com/convertcom/php-sdk/wiki/EventManager).
7. **Return to You:** The `Context` returns the final `BucketedVariation` result (or `null`) to your code.

Here's a simplified diagram:

```mermaid
sequenceDiagram
    participant YourCode as Your PHP Code
    participant Context as Visitor Context ('user123')
    participant ExpManager as ExperienceManager
    participant DataManager as DataManager
    participant EventManager as EventManager

    YourCode->>+Context: runExperience('headline-test')
    Context->>+DataManager: Get stored properties for 'user123'
    DataManager-->>-Context: Return properties
    Note over Context: Combine with initial properties
    Context->>+ExpManager: selectVariation('user123', 'headline-test', attributes)
    Note right of ExpManager: Checks rules, performs bucketing...
    ExpManager-->>-Context: Return variation array
    Context->>+EventManager: fire(SystemEvents::Bucketing, details)
    EventManager-->>-Context: Done
    Context-->>-YourCode: Return BucketedVariation object
```

**Code Peek:**

Let's look at simplified snippets from the SDK's `Context.php` file.

**1. The Constructor**

When `$convert->createContext()` is called, it runs this constructor to set up the `Context` object.

```php
// File: packages/Php-sdk/src/Context.php (Simplified)

namespace ConvertSdk;

final class Context implements ContextInterface
{
    private array $visitorProperties;

    public function __construct(
        private readonly Config $config,
        private readonly string $visitorId,
        private readonly EventManagerInterface $eventManager,
        private readonly ExperienceManagerInterface $experienceManager,
        private readonly FeatureManagerInterface $featureManager,
        private readonly DataManagerInterface $dataManager,
        private readonly SegmentsManagerInterface $segmentsManager,
        private readonly ApiManagerInterface $apiManager,
        private readonly ?LogManagerInterface $loggerManager = null,
        ?array $visitorAttributes = null,
    ) {
        $this->visitorProperties = $visitorAttributes ?? [];
        // ... logging ...
    }

    // ... methods like runExperience, runFeature, etc. ...
}
```

* The constructor stores the `$visitorId`, initial `$visitorAttributes`, and references to all the helper managers it needs.
* PHP 8.2 promoted readonly properties eliminate boilerplate assignment code.

**2. The `runExperience` Method**

This is the method called when you write `$visitorContext->runExperience(...)`.

```php
// File: packages/Php-sdk/src/Context.php (Simplified)

// Inside the Context class:
    public function runExperience(
        string $experienceKey,
        ?BucketingAttributes $attributes = null
    ): ?BucketedVariation {
        if (empty($this->visitorId)) {
            return null;
        }

        // Combine stored properties with any provided attributes
        $visitorProperties = $this->getVisitorProperties(
            $attributes?->visitorProperties
        );

        // === The Core Delegation ===
        // Ask ExperienceManager to figure out the variation
        $result = $this->experienceManager->selectVariation(
            $this->visitorId,
            $experienceKey,
            new BucketingAttributes(
                visitorProperties: $visitorProperties,
                locationProperties: $attributes?->locationProperties,
                // ... other options
            )
        );

        // Check for errors (RuleError, BucketingError)
        if (!is_array($result)) {
            return null;
        }

        // Fire bucketing event
        $this->eventManager->fire(SystemEvents::Bucketing, [
            'visitorId' => $this->visitorId,
            'experienceKey' => $experienceKey,
            'variationKey' => $result['variationKey'] ?? null,
        ]);

        // Return as a typed DTO
        return new BucketedVariation(
            experienceId: $result['experienceId'],
            experienceKey: $result['experienceKey'],
            variationId: $result['variationId'],
            variationKey: $result['variationKey'],
            changes: $result['changes'] ?? [],
        );
    }
```

* It first checks for a valid `$visitorId`.
* It calls `getVisitorProperties` which merges any new attributes with existing properties.
* The key step is `$this->experienceManager->selectVariation(...)`, where it delegates the actual decision-making.
* It fires a `Bucketing` event via the [EventManager](https://github.com/convertcom/php-sdk/wiki/EventManager) on success.
* It wraps the raw result in a `BucketedVariation` readonly DTO.

## Conclusion

The `Context` object is your primary tool for interacting with the Convert SDK on behalf of a *single visitor*. It acts as a personal guide, holding the visitor's ID and properties, and providing methods like `runExperience`, `runFeature`, and `trackConversion`. Every action taken through a `Context` is tied specifically to that visitor, enabling personalized experiences and accurate tracking.

You now understand:

1. Why `Context` is necessary for managing individual user sessions.
2. What the `Context` object represents (a visitor's personal guide).
3. How to use `$context->runExperience()` to get the correct A/B test variation for a visitor.
4. That `Context` delegates the complex decision-making logic to specialized managers like the [ExperienceManager](https://github.com/convertcom/php-sdk/wiki/ExperienceManager).

We saw that `Context` relies heavily on the [ExperienceManager](https://github.com/convertcom/php-sdk/wiki/ExperienceManager) to actually choose the variation in `runExperience`. How does that manager work? Let's explore that in the next chapter!

Ready to learn more? Head over to [Chapter 3: ExperienceManager](https://github.com/convertcom/php-sdk/wiki/ExperienceManager)!
