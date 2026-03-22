# Chapter 7: RuleManager

Welcome back! In [Chapter 6: BucketingManager](https://github.com/nicobrinkkemper/php-sdk/wiki/BucketingManager), we learned how the SDK uses a "Sorting Hat" approach (hashing) to consistently assign visitors to different variations based on traffic percentages, *after* they've already qualified for an experiment.

But how does the SDK decide if a visitor qualifies in the first place? What if you only want to run your headline A/B test for visitors from Canada who are using the Chrome browser? How does the SDK check these conditions?

## The Problem: Are You on the List?

Imagine you're running a special promotion on your website, but only for visitors who meet specific criteria:

*   They must be visiting from Canada.
*   They must be using a desktop device.
*   They must have visited your pricing page before (maybe indicated by a cookie).

When a visitor arrives, the SDK needs a way to check if they satisfy *all* these conditions before even considering showing them the promotion (or bucketing them into an experiment variation). How does it perform this check against potentially complex sets of rules?

## What is `RuleManager`? The Club Bouncer

Think of the `RuleManager` as the **bouncer at an exclusive club**. Before anyone gets in (i.e., qualifies for an experiment or feature), the bouncer checks their credentials against the entry rules.

*   **The Rules:** The bouncer has a list of requirements (the targeting rules you set up in your Convert project, like "Location: Canada", "Device: Desktop", "Cookie 'visited_pricing': exists").
*   **The Visitor's ID:** The bouncer looks at the visitor's details (the visitor attributes and location properties provided to the SDK, like `['country' => 'Canada', 'device' => 'desktop', 'cookies' => ['visited_pricing' => 'true']]`).
*   **The Check:** The bouncer compares the visitor's details against the rules one by one. Do they match?
*   **The Decision:** The bouncer decides: "Yes, this visitor meets all the criteria, let them in!" or "No, they don't meet the criteria, they can't enter."

The `RuleManager` does exactly this: it takes visitor data and compares it against a set of predefined rules (often called Audience conditions or Segment rules) using various comparison methods (like "equals", "contains", "less than"). It then returns whether the visitor is a "match" or "no match".

## How it's Used (The Bouncer Reports to the Manager)

Just like the bouncer doesn't decide the club's *overall* admission policy but just enforces the rules given, the `RuleManager` doesn't act alone. You, as the SDK user, rarely interact with it directly.

Instead, the `RuleManager` is called by the [DataManager](https://github.com/nicobrinkkemper/php-sdk/wiki/DataManager). Remember the `DataManager.getBucketing` flow?

1.  [DataManager](https://github.com/nicobrinkkemper/php-sdk/wiki/DataManager) checks its cache/store for a prior decision.
2.  If none exists, it retrieves the experiment/feature details, including the targeting rules.
3.  **Crucially, it asks the `RuleManager`: "Hey, does this visitor (with these properties) match these targeting rules?"** by calling `$ruleManager->isRuleMatched($visitorData, $targetingRules)`.
4.  The `RuleManager` (the bouncer) performs the checks and reports back: `true` (match), `false` (no match), or a `RuleError` enum case if data is missing.
5.  If the `RuleManager` reports `true`, *then* the [DataManager](https://github.com/nicobrinkkemper/php-sdk/wiki/DataManager) proceeds to ask the [BucketingManager](https://github.com/nicobrinkkemper/php-sdk/wiki/BucketingManager) to assign a variation. If `false`, the process stops, and the visitor doesn't see the experiment.

So, `RuleManager` is the specialist that `DataManager` consults to verify visitor eligibility based on targeting rules.

## Under the Hood: How the Rules are Checked

How does the "bouncer" actually read the rules and check the visitor's ID?

**1. The Rule Structure (JSON)**

The targeting rules you define in Convert are represented inside the SDK as a hierarchical object. This object has a specific structure using `OR` and `AND` logic, allowing for complex conditions.

Imagine rules like: "(Country is Canada AND Device is Desktop) OR (User is logged in)".

A simplified JSON representation might look like this:

```json
{
  "OR": [
    {
      "AND": [
        {
          "OR_WHEN": [
            {
              "rule_type": "location",
              "key": "country",
              "matching": {
                "match_type": "equals",
                "negated": false
              },
              "value": "Canada"
            }
          ]
        },
        {
          "OR_WHEN": [
            {
              "rule_type": "visitor",
              "key": "device",
              "matching": { "match_type": "equals", "negated": false },
              "value": "desktop"
            }
          ]
        }
      ]
    },
    {
      "AND": [
        {
          "OR_WHEN": [
            {
              "rule_type": "visitor",
              "key": "isLoggedIn",
              "matching": { "match_type": "equals", "negated": false },
              "value": true
            }
          ]
        }
      ]
    }
  ]
}
```

The PHP SDK evaluates this through a **4-level nesting hierarchy**:

*   `OR`: An array of conditions where *at least one* `AND` block must be true.
*   `AND`: An array of conditions where *all* `OR_WHEN` blocks must be true.
*   `OR_WHEN`: An array of individual rule checks where *at least one* must be true. (Often contains just one rule.)
*   `RuleElement` (the innermost object): Defines a single check (`rule_type`, `key`, `matching` method, `value`).

**2. The Evaluation Process (`isRuleMatched`)**

When `DataManager` calls `$ruleManager->isRuleMatched($visitorData, $rules)`, the `RuleManager` navigates this hierarchy:

1.  It starts at the top `OR` level. It processes each `AND` block within the `OR` array.
2.  For an `AND` block, it processes each `OR_WHEN` block inside. *All* of these must evaluate to `true` for the `AND` block to be `true`. If *any* `OR_WHEN` block is `false`, the `RuleManager` stops processing this `AND` block and moves to the next one in the parent `OR` array.
3.  For an `OR_WHEN` block, it processes each individual `RuleElement` inside. *At least one* of these must evaluate to `true` for the `OR_WHEN` block to be `true`. If it finds one `true` rule, it stops processing this `OR_WHEN` block and considers it `true`.
4.  For a single `RuleElement`:
    *   It identifies the `rule_type` (e.g., 'location', 'visitor', 'cookie').
    *   It looks up the corresponding value from the `$data` provided (matching by key, with optional case-insensitive comparison).
    *   It finds the comparison method specified in `matching.match_type` (e.g., 'equals', 'contains', 'less').
    *   It calls that comparison method on the `Comparisons` class (or a custom processor), passing the visitor's value, the rule's `value`, and the `negated` flag.
    *   It returns `true` or `false` for this single rule check, or a `RuleError` if data is missing.

If the `RuleManager` finds any top-level `AND` block that evaluates to `true` (meaning all its conditions passed), the entire `isRuleMatched` call returns `true`. If it goes through all the `AND` blocks and none evaluate to `true`, it returns `false`.

**3. The Comparison Methods (`Comparisons` utility class)**

The actual checking ("equals", "contains", "less than", etc.) happens using static methods on the `Comparisons` class (from `packages/Utils/src/Comparisons.php`).

These methods take the visitor's data value, the rule's target value, and a negation flag, then perform the check:

```php
// File: packages/Utils/src/Comparisons.php (Simplified)

class Comparisons
{
    // Checks if the value contains the testAgainst string (case-insensitive)
    public static function contains(
        mixed $value,
        mixed $testAgainst,
        bool $negation = false
    ): bool {
        $valueStr = strtolower((string) $value);
        $testStr = strtolower((string) $testAgainst);
        if (trim($testStr) === '') {
            return self::returnNegationCheck(true, $negation);
        }
        $found = (strpos($valueStr, $testStr) !== false);
        return self::returnNegationCheck($found, $negation);
    }

    // Checks if the value is exactly equal to testAgainst (case-insensitive)
    public static function equals(
        mixed $value,
        mixed $testAgainst,
        bool $negation = false
    ): bool {
        // ... handles arrays, objects, and scalar string comparison ...
        $valueStr = strtolower((string) $value);
        $testStr = strtolower((string) $testAgainst);
        return self::returnNegationCheck($valueStr === $testStr, $negation);
    }

    // Other methods: less, lessEqual, startsWith, endsWith, regexMatches, isIn, matches, equalsNumber...

    private static function returnNegationCheck(bool $value, bool $negation = false): bool
    {
        return $negation ? !$value : $value;
    }
}
```

The `RuleManager` uses these comparison methods when processing each individual `RuleElement`. The comparison processor is pluggable -- you can pass a custom class name or an array of callables to the constructor.

**4. The `RuleError` Enum**

Unlike the JavaScript SDK which uses string constants, the PHP SDK uses a native PHP `enum` for error states:

```php
enum RuleError: string
{
    case NoDataFound = 'convert.com_no_data_found';
    case NeedMoreData = 'convert.com_need_more_data';
}
```

When a rule cannot be evaluated because the visitor data is missing or incomplete, the `RuleManager` returns a `RuleError` case instead of a boolean. This allows the caller to distinguish between "the visitor doesn't match" (`false`) and "we can't tell yet because data is missing" (`RuleError::NeedMoreData`).

**Simplified Sequence Diagram:**

```mermaid
sequenceDiagram
    participant DM as DataManager
    participant RM as RuleManager
    participant Comp as Comparisons

    DM->>+RM: isRuleMatched($visitorData, $rules)
    Note over RM: Start processing rule hierarchy...
    RM->>RM: processAND($data, OR[0])
    RM->>RM: processORWHEN($data, AND[0])
    RM->>RM: processRuleItem($data, OR_WHEN[0]) — Check Country
    RM->>Comp: equals($visitorData['country'], 'Canada', false)
    Comp-->>RM: true
    RM->>RM: processORWHEN($data, AND[1])
    RM->>RM: processRuleItem($data, OR_WHEN[0]) — Check Device
    RM->>Comp: equals($visitorData['device'], 'desktop', false)
    Comp-->>RM: true
    Note over RM: AND block is true. OR block is true.
    RM-->>-DM: true (Visitor matches)
```

## Code Dive: RuleManager Implementation

Let's look at the key parts of `packages/Rules/src/RuleManager.php`.

**1. The Constructor**

Sets up the comparison processor, negation character, case-sensitivity, and optional logger.

```php
// File: packages/Rules/src/RuleManager.php (Simplified)

namespace ConvertSdk;

use ConvertSdk\Utils\Comparisons;
use ConvertSdk\Interfaces\LogManagerInterface;
use ConvertSdk\Interfaces\RuleManagerInterface;
use OpenAPI\Client\Model\RuleElement;
use OpenAPI\Client\Model\RuleObject;

final class RuleManager implements RuleManagerInterface
{
    private const DEFAULT_KEYS_CASE_SENSITIVE = true;
    private const DEFAULT_NEGATION = '!';
    private const DEFAULT_COMPARISON_PROCESSOR = Comparisons::class;

    public function __construct(
        private array|string $comparisonProcessor = self::DEFAULT_COMPARISON_PROCESSOR,
        private readonly string $negation = self::DEFAULT_NEGATION,
        private readonly bool $keysCaseSensitive = self::DEFAULT_KEYS_CASE_SENSITIVE,
        private readonly ?LogManagerInterface $logManager = null,
        private readonly ?\Closure $mapper = null,
    ) {
        $this->logManager?->trace('RuleManager()', Messages::RULE_CONSTRUCTOR, $this);
    }
    // ... methods ...
}
```

*   It stores a reference to the `$comparisonProcessor` -- either a class name string (like `Comparisons::class`) or an array of callables. This allows full customization of comparison logic.
*   The `$negation` character (default `'!'`) is available for rule negation patterns.
*   `$keysCaseSensitive` controls whether rule keys like `'country'` are matched case-sensitively against data keys.
*   An optional `$mapper` closure can transform data for logging purposes.

**2. The Main Entry Point (`isRuleMatched`)**

This method starts the processing of the rule hierarchy.

```php
// File: packages/Rules/src/RuleManager.php (Simplified)

public function isRuleMatched(
    array $data,
    RuleObject $ruleSet,
    ?string $logEntry = null
): bool|RuleError {
    // ... logging ...

    // Top OR level check
    $match = false;
    if (isset($ruleSet['OR']) && ArrayUtils::arrayNotEmpty($ruleSet['OR'])) {
        foreach ($ruleSet['OR'] as $i => $rule) {
            // === Process each AND block ===
            $match = $this->processAND($data, new RuleAnd($rule));

            // If this AND block is true, the whole rule set is true!
            if ($match === true) {
                // ... logging ...
                return $match; // Short-circuit: Found a match!
            }
            if ($match instanceof RuleError) {
                // ... logging error ...
            }
        }
        // Propagate RuleError if last match was not false
        if ($match !== false) {
            return $match;
        }
    } else {
        $this->logManager?->warn('RuleManager.isRuleMatched()', /* invalid */);
    }
    return false;
}
```

*   It expects the top level of the `$ruleSet` to be an `OR` array.
*   It iterates through the items in the `OR` array (which should be `AND` blocks).
*   It calls `processAND` for each `AND` block.
*   If *any* call to `processAND` returns `true`, this method immediately returns `true`.
*   If the loop finishes and the last result was a `RuleError`, that error is propagated to the caller.
*   Otherwise it returns `false`.

**3. Processing AND Blocks (`processAND`)**

This helper checks if *all* conditions within an AND block are met.

```php
// File: packages/Rules/src/RuleManager.php (Simplified)

private function processAND(array $data, RuleAnd $rulesSubset): bool|RuleError
{
    $match = false;
    if ($rulesSubset instanceof RuleAnd) {
        $rawAnd = $rulesSubset->getAnd();
        $andRules = $rawAnd['AND'] ?? $rawAnd;
        if (ArrayUtils::arrayNotEmpty($andRules)) {
            foreach ($andRules as $orWhenGroup) {
                // === Process each OR_WHEN block ===
                $match = $this->processORWHEN($data, new RuleOrWhen($orWhenGroup));

                // AND requires ALL to return true — return first non-true
                if ($match !== true) {
                    return $match; // Short-circuit: AND condition failed
                }
            }
            // ... logging ...
            return true; // All OR_WHEN blocks were true
        }
    }
    return false;
}
```

*   It expects an `AND` array containing `OR_WHEN` blocks.
*   It iterates through the `OR_WHEN` blocks, calling `processORWHEN` for each.
*   If *any* call to `processORWHEN` returns something other than `true` (either `false` or a `RuleError`), this method immediately returns that value.
*   If the loop completes (meaning all `OR_WHEN` blocks were `true`), it returns `true`.

**4. Processing OR_WHEN Blocks (`processORWHEN`)**

This helper checks if *at least one* condition within an OR_WHEN block is met.

```php
// File: packages/Rules/src/RuleManager.php (Simplified)

private function processORWHEN(array $data, RuleOrWhen $rulesSubset): bool|RuleError
{
    $match = false;
    if ($rulesSubset instanceof RuleOrWhen) {
        $rawOrWhen = $rulesSubset->getOrWhen();
        $orWhenRules = $rawOrWhen['OR_WHEN'] ?? $rawOrWhen;

        if (ArrayUtils::arrayNotEmpty($orWhenRules)) {
            foreach ($orWhenRules as $ruleItem) {
                if (!is_array($ruleItem)) {
                    continue;
                }
                // === Process each individual RuleElement ===
                $match = $this->processRuleItem($data, new RuleElement($ruleItem));
                if ($match === true) {
                    return $match; // Short-circuit: OR condition met!
                }
            }
            // Propagate RuleError if last match was not false
            if ($match !== false) {
                return $match;
            }
        }
    }
    return false;
}
```

*   It expects an `OR_WHEN` array containing individual `RuleElement` arrays.
*   It iterates through the `RuleElement`s, calling `processRuleItem` for each.
*   If *any* call to `processRuleItem` returns `true`, this method immediately returns `true`.
*   If the loop completes with a `RuleError` as the last result, that error is propagated.
*   Otherwise it returns `false`.

**5. Processing a Single Rule (`processRuleItem`)**

This is where the actual comparison happens using the visitor data.

```php
// File: packages/Rules/src/RuleManager.php (Simplified)

private function processRuleItem(array $data, RuleElement $rule): bool|RuleError
{
    if ($this->isValidRule($rule)) {
        try {
            $negation = $rule['matching']['negated'] ?? false;
            $matching = $rule['matching']['match_type']; // e.g., 'equals'

            if (in_array($matching, $this->getComparisonProcessorMethods(), true)) {
                // For standard key-value data:
                foreach ($data as $key => $value) {
                    // Apply case-sensitivity setting to key matching
                    $k = $this->keysCaseSensitive ? $key : strtolower($key);
                    $ruleK = $this->keysCaseSensitive ? $rule['key'] : strtolower($rule['key']);

                    if ($k === $ruleK) {
                        // === Perform the Comparison ===
                        if (is_string($this->comparisonProcessor)) {
                            return call_user_func(
                                [$this->comparisonProcessor, $matching],
                                $value,          // e.g., 'Canada'
                                $rule['value'],  // e.g., 'Canada'
                                $negation        // e.g., false
                            );
                        } else {
                            return $this->comparisonProcessor[$matching](
                                $value,
                                $rule['value'],
                                $negation
                            );
                        }
                    }
                }
            } else {
                // ... log unsupported match type ...
            }
        } catch (\Throwable $error) {
            // ... log error ...
        }
    }
    return false;
}
```

*   It extracts the details from the `$rule` object (`match_type`, `key`, `value`, `negated`).
*   It iterates through the `$data` array, matching keys with optional case-insensitivity.
*   When a matching key is found, it calls the appropriate comparison method. If `$comparisonProcessor` is a class name string, it uses `call_user_func` for static method dispatch. If it's an array of callables, it invokes the callable directly.
*   The method also supports a custom `RuleData` interface pattern for advanced use cases where data retrieval requires method dispatch based on `rule_type`.
*   It returns the boolean result of the comparison, or `false` if anything goes wrong.

## Conclusion

The `RuleManager` is the SDK's engine for evaluating complex targeting rules. Like a diligent bouncer, it checks if a visitor's attributes (location, device, cookies, custom properties) match the conditions defined for an experiment, audience, or feature flag.

You've learned:

1.  Why rule evaluation is necessary for targeted experiences.
2.  The "bouncer" analogy for `RuleManager`.
3.  How rules are structured using the 4-level `OR`/`AND`/`OR_WHEN`/`RuleElement` hierarchy in JSON.
4.  How `RuleManager` processes these rules through `isRuleMatched`, `processAND`, `processORWHEN`, and `processRuleItem`.
5.  How it uses comparison methods (like `equals`, `contains`, `regexMatches`) from the `Comparisons` utility class to perform individual checks.
6.  How the `RuleError` enum (`NoDataFound`, `NeedMoreData`) communicates data issues back to the caller.
7.  That it's primarily used internally by the [DataManager](https://github.com/nicobrinkkemper/php-sdk/wiki/DataManager) to determine visitor eligibility before bucketing.

Now we understand how the SDK gets configuration data ([Chapter 1: ConvertSDK / Core](https://github.com/nicobrinkkemper/php-sdk/wiki/Core)), manages individual visitor sessions ([Chapter 2: Context](https://github.com/nicobrinkkemper/php-sdk/wiki/Context)), handles experiences ([Chapter 3: ExperienceManager](https://github.com/nicobrinkkemper/php-sdk/wiki/ExperienceManager)) and features ([Chapter 4: FeatureManager](https://github.com/nicobrinkkemper/php-sdk/wiki/FeatureManager)), stores data and orchestrates decisions ([Chapter 5: DataManager](https://github.com/nicobrinkkemper/php-sdk/wiki/DataManager)), allocates traffic fairly ([Chapter 6: BucketingManager](https://github.com/nicobrinkkemper/php-sdk/wiki/BucketingManager)), and evaluates targeting rules ([Chapter 7: RuleManager](https://github.com/nicobrinkkemper/php-sdk/wiki/RuleManager)).

But how does the SDK actually *get* the project configuration data (including those rules) from the Convert servers in the first place? And how does it send tracking data back? That's the job of the communicator module.

Let's explore how the SDK interacts with external APIs in the next chapter: [Chapter 8: ApiManager](https://github.com/nicobrinkkemper/php-sdk/wiki/ApiManager)!
