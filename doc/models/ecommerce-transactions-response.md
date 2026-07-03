
# Ecommerce Transactions Response

*This model accepts additional fields of type array.*

## Structure

`EcommerceTransactionsResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `totalCount` | `?int` | Optional | Total count of records for the requested time period. | getTotalCount(): ?int | setTotalCount(?int totalCount): void |
| `data` | [`?(EcommerceTransaction[])`](../../doc/models/ecommerce-transaction.md) | Optional | - | getData(): ?array | setData(?array data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use DnaPaymentsPartnerReportingSettlementApIsLib\Models\Builders\EcommerceTransactionsResponseBuilder;
use DnaPaymentsPartnerReportingSettlementApIsLib\Models\Builders\EcommerceTransactionBuilder;
use DnaPaymentsPartnerReportingSettlementApIsLib\ApiHelper;

$ecommerceTransactionsResponse = EcommerceTransactionsResponseBuilder::init()
    ->totalCount(186)
    ->data(
        [
            EcommerceTransactionBuilder::init()
                ->id('id0')
                ->merchantId('merchantId6')
                ->merchantName('merchantName0')
                ->merchantReference('merchantReference4')
                ->amount(43.32)
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            EcommerceTransactionBuilder::init()
                ->id('id0')
                ->merchantId('merchantId6')
                ->merchantName('merchantName0')
                ->merchantReference('merchantReference4')
                ->amount(43.32)
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            EcommerceTransactionBuilder::init()
                ->id('id0')
                ->merchantId('merchantId6')
                ->merchantName('merchantName0')
                ->merchantReference('merchantReference4')
                ->amount(43.32)
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

