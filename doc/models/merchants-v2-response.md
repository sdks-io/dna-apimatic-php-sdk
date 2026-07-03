
# Merchants V2 Response

*This model accepts additional fields of type array.*

## Structure

`MerchantsV2Response`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `data` | [`?(MerchantV2[])`](../../doc/models/merchant-v2.md) | Optional | - | getData(): ?array | setData(?array data): void |
| `totalCount` | `?int` | Optional | - | getTotalCount(): ?int | setTotalCount(?int totalCount): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use DnaPaymentsPartnerReportingSettlementApIsLib\Models\Builders\MerchantsV2ResponseBuilder;
use DnaPaymentsPartnerReportingSettlementApIsLib\Models\Builders\MerchantV2Builder;
use DnaPaymentsPartnerReportingSettlementApIsLib\ApiHelper;

$merchantsV2Response = MerchantsV2ResponseBuilder::init()
    ->data(
        [
            MerchantV2Builder::init()
                ->descriptor('descriptor2')
                ->id('id0')
                ->name('name0')
                ->isActive(false)
                ->reconciliationId('reconciliationId2')
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            MerchantV2Builder::init()
                ->descriptor('descriptor2')
                ->id('id0')
                ->name('name0')
                ->isActive(false)
                ->reconciliationId('reconciliationId2')
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->totalCount(70)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

