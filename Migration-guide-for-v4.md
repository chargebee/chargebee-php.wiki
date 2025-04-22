#### PHP Version Requirement
`chargebee-php` now requires `PHP >= 8.1`.

#### Namespace Changes
- The namespace `ChargeBee` has been renamed to `Chargebee`.
- Models now follow the namespace `use Chargebee\Resources\*;` instead of `use ChargeBee\ChargeBee\Models\*;`.

#### Client Initialization Changes
The way to initialize the Chargebee client has changed.

**Before:**
```php  
use ChargeBee\ChargeBee\Models\Environment;  
Environment::configure("{site}", "{site_api_key}"); 
```

**Now:**
```php
use Chargebee\ChargebeeClient;
$chargebee = new ChargebeeClient([
    "site" => "{site}",
    "apiKey" => "{site_api_key}",
]);
```

#### Method Binding in `ChargebeeClient`
Users no longer need to import individual classes for operations.

**Before:**
```php
use ChargeBee\ChargeBee\Environment;
use ChargeBee\ChargeBee\Models\Customer;
Environment::configure("{site}", "{site_api_key}");
$result = Customer::retrieve("{customer-id}");
```

**Now:**
```php
use Chargebee\ChargebeeClient;
$chargebee = new ChargebeeClient([
    "site" => "{site}",
    "apiKey" => "{site_api_key}",
]);
$response = $chargebee->customer()->retrieve("{customer-id}");
```

#### Response Changes
The response will no longer return a global `Result` class; instead, it returns a specific response class for each action.

**Before:**
```php
$customerResponse     = Customer::retrieve("{customer-id}"); 
$subscriptionResponse = Subscription::retrieve("{customer-id}");

echo get_class($customerResponse) . "\n";
echo get_class($subscriptionResponse) . "\n";
```

**Output:**
```console
ChargeBee\ChargeBee\Result
ChargeBee\ChargeBee\Result
```

**Now:**
```php
$customerResponse     = $chargebee->customer()->retrieve("{customer-id}"); 
$subscriptionResponse = $chargebee->subscription()->retrieve("{subs-id}");

echo get_class($customerResponse) . "\n";
echo get_class($subscriptionResponse) . "\n";
```

**Output:**
```console
Chargebee\Responses\CustomerResponse\RetrieveCustomerResponse
Chargebee\Responses\SubscriptionResponse\RetrieveSubscriptionResponse
```
Previously, response properties in Chargebee were accessed using method calls (e.g., `$customer = $response->customer();`). In the updated version, response properties are now accessed directly as object properties (e.g., `$customer = $response->customer;`).
#### Input Parameter Changes
Input parameters have changed from `camelCase` to `snake_case`.

**Before:**
```php
$result = Subscription::createWithItems("{customer-id}", array(
    "subscriptionItems" => array(
        array(
            "itemPriceId" => "day-pass-USD",
            "unitPrice" => 100
        ),
        array(
            "itemPriceId" => "basic-USD",
            "billingCycles" => 2,
            "quantity" => 1
        )
    )
));
```

**Now:**
```php
$result = $chargebee->subscription()->createWithItems("{customer-id}", [
    "subscription_items" => [
        [
            "item_price_id" => "day-pass-USD",
            "unit_price" => 100
        ],
        [
            "item_price_id" => "basic-USD",
            "billing_cycles" => 2,
            "quantity" => 1
        ]
    ]
]);
```
#### Model class properties changes:
Properties of the model class have been changed from camelCase to snake_case.

**Before:**
```php
$result = Customer::retrieve("{customer-id}");
$customer = $result->customer();
$firstName = $customer->firstName();
```

**Now:**
```php
$result = $chargebee->customer()->retrieve("{customer-id}");
$customer = $result->customer;
$firstName = $customer->first_name;
```

#### List API Filters Changes:
The way to pass filters in list APIs has been updated.

**Before:**
```php
$result = Subscription::all([
    "status[in]" => ["cancelled"],
    "limit" => 2,
]);
```

**Now:**
```php
$result = $chargebeeClient->subscription()->all([
    "status" => ["in" => ["cancelled"]],
    "limit" => 2,
]);
```

**Before:**
```php
$result = Subscription::all([
    "id[is]" => "{subscription-id}"
]);
```

**Now:**
```php
$result = $chargebee->subscription()->all([
    "id" => ["is" => "{subscription-id}"]
]);
```