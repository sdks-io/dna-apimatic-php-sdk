
# Merchant V1

*This model accepts additional fields of type array.*

## Structure

`MerchantV1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `?string` | Optional | Unique ID for the merchant, allocated by DNA Payments. | getId(): ?string | setId(?string id): void |
| `name` | `?string` | Optional | Name of the merchant. | getName(): ?string | setName(?string name): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use DnaPaymentsPartnerReportingSettlementApIsLib\Models\Builders\MerchantV1Builder;
use DnaPaymentsPartnerReportingSettlementApIsLib\ApiHelper;

$merchantV1 = MerchantV1Builder::init()
    ->id('id8')
    ->name('name8')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

