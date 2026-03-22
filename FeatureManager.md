# Chapter 4: FeatureManager

In the [previous chapter on ExperienceManager](https://github.com/convertcom/php-sdk/wiki/ExperienceManager), we learned how the SDK manages A/B tests (or "experiences") where visitors are assigned to different variations. But what if you don't need multiple variations? What if you just want to switch a specific piece of functionality on or off for certain users, like rolling out a new beta feature?

This is where **Feature Flags** come in, and the SDK has a dedicated manager for them.

## The Problem: Toggling Features On and Off

Imagine you've developed a cool new "Dark Mode" for your website. You're not ready to release it to everyone yet. You want to:

1.  **Enable it only for internal testers first.**
2.  **Later, enable it for 10% of all visitors.**
3.  **Eventually, roll it out to everyone.**
4.  **Maybe pass some configuration data** (like the exact dark theme color) along with the feature flag.

Doing this with a full A/B test (`ExperienceManager`) feels like overkill. You don't have multiple *variations* of Dark Mode; you just want to turn it **on** or **off**. You need a simpler way to control the *availability* of this feature.

## What is `FeatureManager`? Your Feature Control Panel

Think of the `FeatureManager` as the **control panel or switchboard for your website's features**. While the [ExperienceManager](https://github.com/convertcom/php-sdk/wiki/ExperienceManager) is directing complex A/B tests with different variations, the `FeatureManager` is focused on the simpler task of flipping switches: turning individual features **on** or **off** for specific visitors.

Key jobs of the `FeatureManager`:

1.  **Knows the Features:** It can list all features defined in your Convert project (`getList()`, `getFeature()`).
2.  **Checks the Switch:** It can tell you if a specific feature (like "dark-mode") should be *enabled* for a particular visitor (`isFeatureEnabled()`, `runFeature()`).
3.  **Provides Configuration:** If a feature is enabled, it can also give you any configuration variables associated with it (e.g., the `themeColor` for Dark Mode).
4.  **Uses Underlying Logic:** Just like the `ExperienceManager`, it doesn't make decisions in isolation. It relies on the underlying system (especially the [DataManager](https://github.com/convertcom/php-sdk/wiki/DataManager)) to figure out if a visitor meets the rules and bucketing criteria set up in Convert experiences that might enable this feature.

In essence, `FeatureManager` lets you ask: "For this visitor, is feature X turned on?".

## Using the FeatureManager (via Context)

Similar to experiences, you typically won't use the `FeatureManager` directly. You'll use the convenient methods provided by the visitor's [Context](https://github.com/convertcom/php-sdk/wiki/Context) object.

Let's check if our visitor should get the "Dark Mode" feature. Assume the feature is identified by the key `'dark-mode'` in your Convert project.

1.  **Get the Context:** First, ensure you have the context for your visitor.

    ```php
    // Assuming $convert is your initialized SDK instance
    $visitorId = 'user123';
    $visitorContext = $convert->createContext($visitorId);
    ```

2.  **Run the Feature:** Use `$context->runFeature()` to get the full status and data.

    ```php
    use OpenAPI\Client\BucketingAttributes;

    $featureKey = 'dark-mode';

    // Attributes are optional but important if targeting rules depend on them
    $attributes = new BucketingAttributes([
        'visitorProperties' => ['country' => 'Canada'],
        'locationProperties' => [],
    ]);

    $feature = $visitorContext->runFeature($featureKey, $attributes);
    ```

    *   `$visitorContext->runFeature($featureKey, $attributes)` asks the SDK for the full status and data of the feature for this visitor.
    *   The `$attributes` are optional but important if your feature targeting rules depend on them (like "only enable for users in Canada").
    *   **Output:** It returns a `BucketedFeature` DTO (Data Transfer Object) -- a readonly class with typed properties.

3.  **Inspect the BucketedFeature DTO:** The returned object has clear, typed properties you can access directly.

    ```php
    use ConvertSdk\Enums\FeatureStatus;

    if ($feature !== null && $feature->status === FeatureStatus::Enabled) {
        echo "Feature '{$feature->featureKey}' is ENABLED!\n";
        echo "Variables: " . print_r($feature->variables, true) . "\n";
        // Example: Apply dark mode using $feature->variables['themeColor']
    } else {
        echo "Feature '{$featureKey}' is DISABLED.\n";
        // Use the default light mode
    }
    ```

    The `BucketedFeature` DTO has these properties:

    | Property      | Type            | Description                                       |
    |---------------|-----------------|---------------------------------------------------|
    | `featureId`   | `string`        | The feature's unique ID                           |
    | `featureKey`  | `string`        | The feature's key (e.g., `'dark-mode'`)           |
    | `status`      | `FeatureStatus` | Enum: `FeatureStatus::Enabled` or `FeatureStatus::Disabled` |
    | `variables`   | `array`         | Key-value pairs of feature variables              |

    *   Notice how `status` is a proper PHP enum, not a raw string. You compare it using `FeatureStatus::Enabled` rather than checking a string value.
    *   The `variables` array gives you any configuration data associated with the feature (e.g., `['themeColor' => '#111', 'fontSize' => '16px']`).

## Under the Hood: How `runFeature` Works

How does the SDK decide if 'dark-mode' is enabled for 'user123'? A feature isn't tested in isolation; it's often enabled *as part of* one or more experiences.

1.  **Call Context Method:** Your code calls `$visitorContext->runFeature('dark-mode', ...)`.
2.  **Delegate to FeatureManager:** The `Context` object passes the request to the `FeatureManager`'s `runFeature` method, supplying the visitor ID and bucketing attributes.
3.  **FeatureManager Orchestrates:** The `FeatureManager` doesn't do bucketing itself. Instead, it needs to find out if the visitor is bucketed into *any* variation of *any* relevant experience that happens to *enable* the 'dark-mode' feature. It does this using its `runFeatures` helper method.
4.  **Call `runFeatures`:** The `runFeature` method calls the internal `runFeatures` method, filtering to only consider experiences linked to 'dark-mode'.
5.  **`runFeatures` Logic:**
    *   **Get Relevant Experiences:** It asks the [DataManager](https://github.com/convertcom/php-sdk/wiki/DataManager) for the list of experiences that *might* affect the 'dark-mode' feature (or all experiences if not filtered).
    *   **Check Each Experience:** For each relevant experience, it asks the [DataManager](https://github.com/convertcom/php-sdk/wiki/DataManager) to perform bucketing for 'user123': `$dataManager->getBucketing($visitorId, $experience['key'], $attributes)`. This involves the [RuleManager](https://github.com/convertcom/php-sdk/wiki/RuleManager) and [BucketingManager](https://github.com/convertcom/php-sdk/wiki/BucketingManager) we saw in the previous chapter.
    *   **Examine Variation:** If the visitor is bucketed into a variation for an experience, `runFeatures` inspects that variation's `changes` data.
    *   **Feature Enabled?** It checks if the variation's `changes` explicitly list the 'dark-mode' feature (`feature_id`) as a `FULLSTACK_FEATURE` change type.
    *   **Collect Results:** If it finds *any* variation (across all checked experiences) that enables 'dark-mode' for 'user123', it gathers the feature details (key, status='enabled', variables).
6.  **Map to DTO:** Back in `Context`, the raw array result from `FeatureManager` is mapped into a `BucketedFeature` readonly DTO via `mapToBucketedFeatureDto()`, converting the string status into a `FeatureStatus` enum.
7.  **Fire Event:** If the feature is enabled, the `Context` fires a `SystemEvents::Bucketing` event so other parts of the system (like tracking) can react.
8.  **Return Result:** The `Context` returns the final `BucketedFeature` DTO to your code.

Here's a simplified diagram:

```mermaid
sequenceDiagram
    participant YourCode as Your PHP Code
    participant Context as Visitor Context
    participant FeatureMgr as FeatureManager
    participant DataMgr as DataManager
    participant BucketingEtc as Bucketing/Rules

    YourCode->>Context: runFeature('dark-mode', ...)
    activate Context
    Context->>FeatureMgr: runFeature('user123', 'dark-mode', ...)
    activate FeatureMgr
    FeatureMgr->>FeatureMgr: runFeatures('user123', ..., ['features' => ['dark-mode']])
    FeatureMgr->>DataMgr: Get relevant experiences for 'dark-mode'
    activate DataMgr
    DataMgr-->>FeatureMgr: List of Experiences (e.g., Exp1, Exp2)
    deactivate DataMgr
    loop For Each Experience (Exp1, Exp2)
        FeatureMgr->>DataMgr: getBucketing('user123', Exp.key, ...)
        activate DataMgr
        DataMgr->>BucketingEtc: Check rules & perform bucketing
        activate BucketingEtc
        BucketingEtc-->>DataMgr: Return Variation (or RuleError)
        deactivate BucketingEtc
        DataMgr-->>FeatureMgr: Return Variation (e.g., VarA for Exp1)
        deactivate DataMgr
        Note over FeatureMgr: Inspect VarA's changes. Does it enable 'dark-mode'?
    end
    alt 'dark-mode' was enabled by some variation
        FeatureMgr-->>Context: Return array (status: 'enabled', variables: [...])
    else 'dark-mode' was not enabled
        FeatureMgr-->>Context: Return array (status: 'disabled')
    end
    deactivate FeatureMgr
    Context->>Context: mapToBucketedFeatureDto(array) -> BucketedFeature
    Context-->>YourCode: Return BucketedFeature DTO
    deactivate Context
```

The key idea is that features are often switched on/off *as part of* the variations within experiences. `FeatureManager` figures out which features are enabled by checking the outcome of the visitor's bucketing across relevant experiences.

## Code Dive: FeatureManager Implementation

Let's look at simplified snippets from the actual PHP implementation.

**1. The Constructor (`FeatureManager.php`)**

Like other managers, it stores references to its dependencies using PHP's promoted constructor properties.

```php
// File: packages/Php-sdk/src/FeatureManager.php (Simplified)

namespace ConvertSdk;

use ConvertSdk\Interfaces\DataManagerInterface;
use ConvertSdk\Interfaces\FeatureManagerInterface;
use ConvertSdk\Interfaces\LogManagerInterface;

final class FeatureManager implements FeatureManagerInterface
{
    public function __construct(
        private readonly DataManagerInterface $dataManager,
        private readonly ?LogManagerInterface $logManager = null,
    ) {
    }
    // ... other methods ...
}
```

*   Very straightforward: it receives the `DataManager` and an optional `LogManager`, storing them as readonly promoted properties. No complex setup needed.

**2. The `runFeature` Method (`FeatureManager.php`)**

This method uses the more general `runFeatures` method internally.

```php
// File: packages/Php-sdk/src/FeatureManager.php (Simplified)

// Inside FeatureManager class:
public function runFeature(
    string $visitorId,
    string $featureKey,
    BucketingAttributes $attributes,
    ?array $experienceKeys = null
): array {
    // Check if the feature is even defined in the project data
    $declaredFeature = $this->dataManager->getEntity($featureKey, 'features');

    if ($declaredFeature) {
        // === Core Logic: Call runFeatures ===
        // Ask runFeatures to find enabled features, filtering by our featureKey
        $features = $this->runFeatures($visitorId, $attributes, [
            'features' => [$featureKey],
            'experiences' => $experienceKeys,
        ]);

        // Filter out RuleError items (runFeatures may return them)
        $validFeatures = array_filter($features, fn ($f) => is_array($f));

        if (!empty($validFeatures)) {
            // Found the feature enabled in one or more experiences
            return count($validFeatures) === 1
                ? reset($validFeatures)
                : array_values($validFeatures);
        }

        // If runFeatures didn't find it enabled, return disabled status
        return [
            'id' => $declaredFeature['id'],
            'name' => $declaredFeature['name'],
            'key' => $featureKey,
            'status' => FeatureStatus::Disabled->value,
        ];
    }

    // Feature wasn't even declared in the project data
    return [
        'key' => $featureKey,
        'status' => FeatureStatus::Disabled->value,
    ];
}
```

*   It first checks if the feature key exists using `$this->dataManager->getEntity()`.
*   The main work is done by calling `$this->runFeatures()`, passing the `$featureKey` in the `filter` array. This tells `runFeatures` to only care about this specific feature.
*   It handles both cases: feature enabled (returning the result from `runFeatures`) or disabled (returning a status array with `FeatureStatus::Disabled`).

**3. The `runFeatures` Method (Simplified Logic)**

This is where the core feature flag evaluation happens.

```php
// File: packages/Php-sdk/src/FeatureManager.php (Simplified logic)

// Inside FeatureManager class:
public function runFeatures(
    string $visitorId,
    BucketingAttributes $attributes,
    ?array $filter = null
): array {
    $declaredFeatures = $this->getListAsObject('id');
    $bucketedFeatures = [];

    // Get relevant experiences (filtered or all)
    $experiences = (!empty($filter['experiences']))
        ? $this->dataManager->getEntities($filter['experiences'], 'experiences')
        : $this->dataManager->getEntitiesList('experiences');

    // Bucket the visitor for each experience
    $bucketedVariations = array_map(function ($experience) use ($visitorId, $attributes) {
        return $this->dataManager->getBucketing(
            $visitorId,
            $experience['key'] ?? null,
            $attributes
        );
    }, $experiences);

    // Loop through each bucketed variation
    foreach ($bucketedVariations as $bucketedVariation) {
        $changes = $bucketedVariation['changes'] ?? [];

        foreach ($changes as $change) {
            // Only care about FULLSTACK_FEATURE change types
            if (($change['type'] ?? null) !== VariationChangeType::FullstackFeature->value) {
                continue;
            }

            $featureId = $change['data']['feature_id'] ?? null;

            // Check if this feature matches the filter (or no filter was passed)
            if (
                !isset($filter['features']) ||
                in_array($declaredFeatures[$featureId]['key'] ?? null, $filter['features'], true)
            ) {
                $variables = $change['data']['variables_data'] ?? null;

                // Optional: cast variable types (string to int, etc.)
                // ... type casting logic ...

                // Found an enabled feature! Add it to results.
                $bucketedFeatures[] = [
                    'experienceKey' => $bucketedVariation['experienceKey'] ?? null,
                    'key' => $declaredFeatures[$featureId]['key'] ?? null,
                    'id' => $featureId,
                    'status' => FeatureStatus::Enabled->value,
                    'variables' => $variables,
                ];
            }
        }
    }

    // If no feature filter, add remaining features as disabled
    if (!isset($filter['features'])) {
        $bucketedFeaturesIds = array_column($bucketedFeatures, 'id');
        foreach ($declaredFeatures as $declaredFeature) {
            if (!in_array($declaredFeature['id'], $bucketedFeaturesIds, true)) {
                $bucketedFeatures[] = [
                    'id' => $declaredFeature['id'],
                    'key' => $declaredFeature['key'] ?? null,
                    'status' => FeatureStatus::Disabled->value,
                ];
            }
        }
    }

    return $bucketedFeatures;
}
```

*   It gets the relevant experiences from the [DataManager](https://github.com/convertcom/php-sdk/wiki/DataManager).
*   It loops through each experience and calls `$dataManager->getBucketing()` to see which variation the visitor gets (if any).
*   Crucially, it inspects the `changes` array within each `$bucketedVariation`.
*   If a `change` is of type `VariationChangeType::FullstackFeature`, it extracts the `feature_id` and checks if it matches the desired feature (if filtering).
*   If it's a match, it builds a result array with `status => FeatureStatus::Enabled->value` and extracts any `variables`.
*   When no feature filter is provided, it also adds all remaining declared features with a `Disabled` status, giving you the complete picture.

## Conclusion

The `FeatureManager` provides a focused way to handle feature flags within the Convert PHP SDK. It allows you to easily check if a feature should be enabled for a visitor and retrieve any associated configuration variables.

You've learned:

1.  What feature flags are and why `FeatureManager` is useful.
2.  How to use `$context->runFeature()` to get a `BucketedFeature` DTO with the feature's status and variables.
3.  That `BucketedFeature` is a readonly DTO with typed properties (`featureId`, `featureKey`, `status` as a `FeatureStatus` enum, and `variables` array).
4.  That `FeatureManager` works by checking the results of visitor bucketing across relevant experiences (via the [DataManager](https://github.com/convertcom/php-sdk/wiki/DataManager)) to see if any variation enables the target feature.

Throughout the last few chapters, we've seen the [ExperienceManager](https://github.com/convertcom/php-sdk/wiki/ExperienceManager) and `FeatureManager` constantly relying on another component to get experiment data, check rules, and perform bucketing. This central component is the [DataManager](https://github.com/convertcom/php-sdk/wiki/DataManager).

Ready to see how the SDK stores and accesses all the project configuration data? Let's dive into the [DataManager](https://github.com/convertcom/php-sdk/wiki/DataManager) in the next chapter!
