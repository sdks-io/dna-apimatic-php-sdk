
# Settlements Response

*This model accepts additional fields of type array.*

## Structure

`SettlementsResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `totalCount` | `?int` | Optional | Total count of records for the requested time period. | getTotalCount(): ?int | setTotalCount(?int totalCount): void |
| `data` | [`?(Settlement[])`](../../doc/models/settlement.md) | Optional | - | getData(): ?array | setData(?array data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use DnaPaymentsPartnerReportingSettlementApIsLib\Models\Builders\SettlementsResponseBuilder;
use DnaPaymentsPartnerReportingSettlementApIsLib\Models\Builders\SettlementBuilder;
use DnaPaymentsPartnerReportingSettlementApIsLib\Utils\DateTimeHelper;
use DnaPaymentsPartnerReportingSettlementApIsLib\ApiHelper;

$settlementsResponse = SettlementsResponseBuilder::init()
    ->totalCount(72)
    ->data(
        [
            SettlementBuilder::init()
                ->processedDate(DateTimeHelper::fromSimpleDate('2016-03-13'))
                ->settlementDate(DateTimeHelper::fromSimpleDate('2016-03-13'))
                ->merchantId('merchantId6')
                ->merchantName('merchantName0')
                ->amount(43.32)
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

