
# Merchant V2

*This model accepts additional fields of type array.*

## Structure

`MerchantV2`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `descriptor` | `?string` | Optional | Merchant descriptor as it appears on the consumer's bank statement for DNA Acquiring. | getDescriptor(): ?string | setDescriptor(?string descriptor): void |
| `id` | `?string` | Optional | Unique ID for the merchant, allocated by DNA Payments. | getId(): ?string | setId(?string id): void |
| `name` | `?string` | Optional | Name of the merchant. | getName(): ?string | setName(?string name): void |
| `isActive` | `?bool` | Optional | Whether the merchant is active. | getIsActive(): ?bool | setIsActive(?bool isActive): void |
| `reconciliationId` | `?string` | Optional | Unique ID allocated by DNA Payments to the merchant account; appears on the merchant bank statement when payments/settlements are made. | getReconciliationId(): ?string | setReconciliationId(?string reconciliationId): void |
| `terminals` | [`?(Terminal[])`](../../doc/models/terminal.md) | Optional | List of all Terminal IDs configured for the merchant. | getTerminals(): ?array | setTerminals(?array terminals): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use DnaPaymentsPartnerReportingSettlementApIsLib\Models\Builders\MerchantV2Builder;
use DnaPaymentsPartnerReportingSettlementApIsLib\ApiHelper;

$merchantV2 = MerchantV2Builder::init()
    ->descriptor('descriptor2')
    ->id('id0')
    ->name('name0')
    ->isActive(false)
    ->reconciliationId('reconciliationId8')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

