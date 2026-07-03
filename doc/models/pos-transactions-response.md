
# Pos Transactions Response

*This model accepts additional fields of type array.*

## Structure

`PosTransactionsResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `totalAmount` | `?float` | Optional | Total amount for the requested time period. | getTotalAmount(): ?float | setTotalAmount(?float totalAmount): void |
| `totalCount` | `?int` | Optional | Total count of records for the requested time period. | getTotalCount(): ?int | setTotalCount(?int totalCount): void |
| `data` | [`?(PosTransaction[])`](../../doc/models/pos-transaction.md) | Optional | - | getData(): ?array | setData(?array data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use DnaPaymentsPartnerReportingSettlementApIsLib\Models\Builders\PosTransactionsResponseBuilder;
use DnaPaymentsPartnerReportingSettlementApIsLib\Models\Builders\PosTransactionBuilder;
use DnaPaymentsPartnerReportingSettlementApIsLib\Utils\DateTimeHelper;
use DnaPaymentsPartnerReportingSettlementApIsLib\ApiHelper;

$posTransactionsResponse = PosTransactionsResponseBuilder::init()
    ->totalAmount(139.58)
    ->totalCount(240)
    ->data(
        [
            PosTransactionBuilder::init()
                ->merchantId('merchantId6')
                ->merchantName('merchantName0')
                ->transactionDate(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                ->amount(43.32)
                ->currency('currency0')
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            PosTransactionBuilder::init()
                ->merchantId('merchantId6')
                ->merchantName('merchantName0')
                ->transactionDate(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                ->amount(43.32)
                ->currency('currency0')
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            PosTransactionBuilder::init()
                ->merchantId('merchantId6')
                ->merchantName('merchantName0')
                ->transactionDate(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                ->amount(43.32)
                ->currency('currency0')
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

