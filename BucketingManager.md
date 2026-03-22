# Chapter 6: BucketingManager

Welcome back! In [Chapter 5: DataManager](https://github.com/convertcom/php-sdk/wiki/DataManager), we learned how the `DataManager` acts as the central librarian, storing project data and coordinating the process of deciding which variation a visitor sees. We saw that when a visitor qualifies for an experiment (rules pass) and hasn't been assigned a variation before, the `DataManager` asks another specialist to make the final assignment based on traffic percentages.

Let's meet that specialist: the `BucketingManager`.

## The Problem: Fair and Consistent Sorting

Imagine our A/B test for the website headline:

*   **Variation A:** "The Best Cloud Service" (shown to 50% of visitors)
*   **Variation B:** "Lightning Fast Cloud Hosting" (shown to 50% of visitors)

When a new visitor, let's call her 'visitor456', arrives on the homepage, how does the SDK decide *exactly* which headline she sees? And critically, how does it make sure that:

1.  **Fairness:** Over time, roughly 50% of visitors see Variation A and 50% see Variation B, matching the percentages we set.
2.  **Consistency:** If 'visitor456' comes back tomorrow, she sees the *same* headline variation she saw today? We don't want her experience changing randomly!

We need a mechanism that can reliably and consistently sort visitors into different variations according to the specified traffic split.

## What is `BucketingManager`? The Sorting Hat

Think of the `BucketingManager` as the **Sorting Hat** from Harry Potter, but for your website visitors and experiments.

Just like the Sorting Hat takes a student and decides which house they belong to, the `BucketingManager`:

1.  **Receives the Visitor:** It gets the unique `visitorId` (like 'visitor456').
2.  **Knows the "Houses" (Variations):** It gets the list of variations for an experiment and their traffic allocation percentages (e.g., Variation A: 50%, Variation B: 50%).
3.  **Performs "Magic" (Hashing):** It performs a mathematical calculation (a hash function) using the visitor's ID and some details about the experiment (like a unique seed number). This calculation always produces the *same* result for the *same* input.
4.  **Assigns the House (Variation):** Based on the result of the calculation and the traffic percentages, it deterministically places the visitor into one specific variation's "bucket".

The key here is **determinism**. Because the hashing calculation is consistent, the same visitor ID will always land in the same bucket (variation) for a given experiment, ensuring they see the same experience across different visits or sessions.

## How it's Used (Internally)

Like many managers we've seen, you will almost **never call the `BucketingManager` directly** in your code. It works entirely behind the scenes.

Who uses it? The [DataManager](https://github.com/convertcom/php-sdk/wiki/DataManager)!

Remember the `dataManager->getBucketing()` flow from the previous chapter?

1.  [DataManager](https://github.com/convertcom/php-sdk/wiki/DataManager) checks if a decision is already stored for the visitor.
2.  If not, it checks if the visitor meets the targeting rules using the [RuleManager](https://github.com/convertcom/php-sdk/wiki/RuleManager).
3.  **If rules pass**, the [DataManager](https://github.com/convertcom/php-sdk/wiki/DataManager) calls the `BucketingManager`. It passes the visitor's ID and the variation traffic splits to the `BucketingManager`'s `getBucketForVisitor` method.
4.  The `BucketingManager` calculates and returns the chosen variation ID.
5.  The [DataManager](https://github.com/convertcom/php-sdk/wiki/DataManager) stores this decision and returns the variation details.

So, `BucketingManager` is the specialized calculator that `DataManager` relies on for the core step of assigning visitors to variations based on percentages.

## Under the Hood: How the Sorting Works

How does the "Sorting Hat" actually perform its deterministic assignment? It's a two-step process:

**Step 1: Calculate a Consistent Number for the Visitor**

*   The SDK needs a number between 0 and a maximum value (say, 9999, representing 100.00% of traffic) that is *unique* to the visitor *within the context of this experiment* but *always the same* for that visitor.
*   It achieves this using a **hashing function** — specifically MurmurHash3, the same algorithm used by the JavaScript SDK to guarantee cross-SDK parity.
    *   **Input:** The visitor's ID (e.g., 'visitor456') and a unique seed value (often related to the experiment ID or a default seed).
    *   **Process:** The hash function scrambles the input bits in a complex but repeatable way. Think of it like a fancy blender that always produces the exact same smoothie texture if you put in the exact same ingredients.
    *   **Output:** A large number (the hash value).
    *   **Scaling:** This large hash number is then scaled down mathematically to fit within our desired traffic range (0–9999).
*   **Result:** A number, let's say 'visitor456' consistently hashes to **7352** for our headline experiment.

**Step 2: Map the Number to a Variation Bucket**

*   The SDK knows the traffic allocation: Variation A gets 50%, Variation B gets 50%.
*   It imagines the total traffic range (0–9999) being divided according to these percentages:
    *   Variation A: Range 0 to 4999 (5000 points = 50%)
    *   Variation B: Range 5000 to 9999 (5000 points = 50%)
*   It checks where the visitor's calculated number (7352) falls.
*   Since 7352 is within the range 5000–9999, 'visitor456' is assigned to **Variation B**.
*   If another visitor, 'user789', consistently hashes to 1234, they would fall into the 0–4999 range and be assigned to **Variation A**.

This ensures both fairness (the ranges match the percentages) and consistency (the visitor's hash number doesn't change).

Here's a simple diagram showing the interaction when `DataManager` needs to bucket a visitor:

```mermaid
sequenceDiagram
    participant DM as DataManager
    participant BM as BucketingManager

    Note over DM, BM: Visitor 'visitor456' needs bucketing for 'headline-test' (50/50 split)
    DM->>+BM: getBucketForVisitor(['varA' => 50, 'varB' => 50], 'visitor456', ['seed' => 123, 'experienceId' => 'exp1'])
    BM->>BM: Calculate hash('exp1' . 'visitor456', seed=123) -> scaledValue = 7352
    BM->>BM: Check ranges: 0-4999 (varA), 5000-9999 (varB)
    BM->>BM: 7352 falls into varB range.
    BM-->>-DM: Return ['variationId' => 'varB', 'bucketingAllocation' => 7352]
```

## Code Dive: BucketingManager Implementation

Let's peek at simplified snippets from `BucketingManager.php`.

**1. The Constructor (`BucketingManager.php`)**

The constructor sets up configuration values: the default hash seed and the maximum traffic value (10000 to represent percentages like XX.XX%).

```php
// File: packages/Bucketing/src/BucketingManager.php (Simplified)

namespace ConvertSdk;

use ConvertSdk\Interfaces\BucketingManagerInterface;
use ConvertSdk\Interfaces\LogManagerInterface;
use ConvertSdk\Utils\StringUtils;

final class BucketingManager implements BucketingManagerInterface
{
    private const MAX_HASH = 4294967296; // 2^32, unsigned 32-bit max

    public function __construct(
        private readonly int $maxTraffic = 10000,    // Represents 100.00%
        private readonly int $hashSeed = 9999,       // Default MurmurHash3 seed
        private readonly ?LogManagerInterface $logManager = null,
    ) {
        // Log construction if logger is available
        if ($this->logManager) {
            $this->logManager->trace('BucketingManager()', Messages::BUCKETING_CONSTRUCTOR, $this);
        }
    }

    // ... bucketing methods ...
}
```

*   It accepts `$maxTraffic` (default 10000) and `$hashSeed` (default 9999) directly as promoted constructor parameters.
*   The constant `MAX_HASH` (2^32 = 4294967296) represents the maximum possible output of the MurmurHash3 function and is used to normalize hash values into the traffic range.

**2. Calculating the Visitor's Number (`getValueVisitorBased`)**

This method implements Step 1: get a consistent number for the visitor within the traffic range.

```php
// File: packages/Bucketing/src/BucketingManager.php (Simplified)

// Inside BucketingManager class:

public function getValueVisitorBased(string $visitorId, ?array $options = null): int
{
    // Get seed and experience ID from options, or use defaults
    $seed = $options['seed'] ?? $this->hashSeed;
    $experienceId = $options['experienceId'] ?? '';

    // === Perform Hashing ===
    // Combine experience ID + visitor ID for uniqueness per experiment
    $hash = StringUtils::generateHash($experienceId . strval($visitorId), $seed);
    // e.g., returns 3158987456

    // === Scale to Traffic Range ===
    // (hash / max_possible_hash) * max_traffic_value
    $val = ($hash / self::MAX_HASH) * $this->maxTraffic;
    // e.g., (3158987456 / 4294967296) * 10000 = 7352.34...

    // Convert to an integer
    $result = intval($val); // e.g., 7352

    return $result; // This is the consistent number for the visitor
}
```

*   It concatenates the `$experienceId` and `$visitorId` to ensure the hash is specific to that user *in that experiment*.
*   It calls `StringUtils::generateHash()` — a MurmurHash3 implementation — with the combined string and a `$seed`.
*   It scales the raw hash output down to fit within the `0` to `$maxTraffic` range (e.g., 0–9999).
*   It returns the final integer value.

**3. Mapping the Number to a Variation (`selectBucket`)**

This method implements Step 2: find which variation's range the calculated number falls into.

```php
// File: packages/Bucketing/src/BucketingManager.php (Simplified)

// Inside BucketingManager class:

public function selectBucket(array $buckets, float $value, float $redistribute = 0.0): ?string
{
    $variation = null;
    $prev = 0.0; // Start at 0

    // Loop through each variation in the buckets
    foreach ($buckets as $id => $percentage) {
        // Calculate the cumulative end of this variation's range
        // e.g., varA: 0 + (50 * 100) + 0 = 5000
        // e.g., varB: 5000 + (50 * 100) + 0 = 10000
        $prev += ($percentage * 100) + $redistribute;

        // Check if the visitor's value falls BELOW the end of this range
        if ($value < $prev) {
            $variation = (string) $id; // Found it!
            break; // Stop looping
        }
    }

    return $variation; // e.g., 'varB'
}
```

*   It takes the `$buckets` (variation IDs and their percentages) and the visitor's `$value`.
*   It iterates through the variations, calculating the cumulative end point of each variation's range (multiplying percentage by 100 to match the 0–9999 scale).
*   As soon as it finds a range where the visitor's `$value` is less than the cumulative `$prev`, it means the visitor falls into *that* variation's bucket.
*   It returns the ID of the selected variation.

**4. Tying it Together (`getBucketForVisitor`)**

This is the main method called by the [DataManager](https://github.com/convertcom/php-sdk/wiki/DataManager). It uses the previous two methods.

```php
// File: packages/Bucketing/src/BucketingManager.php (Simplified)

// Inside BucketingManager class:

public function getBucketForVisitor(array $buckets, string $visitorId, ?array $options = null): ?array
{
    // Step 1: Calculate the visitor's consistent number
    $value = $this->getValueVisitorBased($visitorId, $options); // e.g., 7352

    // Step 2: Map the number to a variation ID
    $selectedBucket = $this->selectBucket(
        $buckets,
        $value,
        $options['redistribute'] ?? 0
    ); // e.g., 'varB'

    // If no variation was selected (e.g., empty buckets array)
    if (!$selectedBucket) {
        return null;
    }

    // Return an array containing the chosen variation ID and the value used
    return [
        'variationId' => $selectedBucket,
        'bucketingAllocation' => $value,
    ];
}
```

*   It calls `getValueVisitorBased()` to get the visitor's number (e.g., 7352).
*   It calls `selectBucket()` with that number and the variation percentages to get the chosen variation ID (e.g., 'varB').
*   It packages the result (variation ID and the calculated number) into an associative array and returns it.

## Conclusion

The `BucketingManager` is the SDK's deterministic "Sorting Hat". It ensures that visitors are consistently assigned to experiment variations based on the traffic allocation you define.

You've learned:

1.  Why consistent and fair visitor allocation (bucketing) is necessary.
2.  That `BucketingManager` uses MurmurHash3 hashing (`getValueVisitorBased`) to generate a consistent number for each visitor within an experiment's context.
3.  That it maps this number to a specific variation based on traffic percentages (`selectBucket`).
4.  That this process guarantees the same visitor always sees the same variation — and produces identical results to the JavaScript SDK for the same inputs.
5.  That `BucketingManager` is primarily used internally by the [DataManager](https://github.com/convertcom/php-sdk/wiki/DataManager).

Now we understand how the SDK assigns variations fairly *after* deciding a visitor qualifies. But how does it check those initial qualification rules — things like "only show this experiment to visitors using Chrome" or "only target users in Canada"? That's the job of the [RuleManager](https://github.com/convertcom/php-sdk/wiki/RuleManager).

Let's explore how the SDK evaluates targeting conditions in the next chapter: [Chapter 7: RuleManager](https://github.com/convertcom/php-sdk/wiki/RuleManager)!
