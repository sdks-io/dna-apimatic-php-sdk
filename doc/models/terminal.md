
# Terminal

*This model accepts additional fields of type array.*

## Structure

`Terminal`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `?string` | Optional | Unique Terminal ID for the merchant, allocated by DNA Payments. | getId(): ?string | setId(?string id): void |
| `mid` | `?string` | Optional | MID allocated by DNA Payments. Available only for the pos terminal type. | getMid(): ?string | setMid(?string mid): void |
| `dailySettlement` | `?bool` | Optional | If true, a separate payment is received each day. If false, a single payment is received on Monday for the entire weekend (Fri/Sat/Sun combined). | getDailySettlement(): ?bool | setDailySettlement(?bool dailySettlement): void |
| `settlementPeriod` | `?int` | Optional | Number of days after which settlement is processed for this merchant. | getSettlementPeriod(): ?int | setSettlementPeriod(?int settlementPeriod): void |
| `storeName` | `?string` | Optional | Name of the merchant store provided during onboarding. | getStoreName(): ?string | setStoreName(?string storeName): void |
| `type` | [`?string(Type)`](../../doc/models/type.md) | Optional | Type of terminal: ecom (Ecommerce TID) or pos (physical terminal). | getType(): ?string | setType(?string type): void |
| `status` | [`?string(Status)`](../../doc/models/status.md) | Optional | open: all operations allowed. suspended/pending-closure: merchant-initiated operations prohibited, settlements/disputes still allowed. closed: no activity allowed. | getStatus(): ?string | setStatus(?string status): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use DnaPaymentsPartnerReportingSettlementApIsLib\Models\Builders\TerminalBuilder;
use DnaPaymentsPartnerReportingSettlementApIsLib\ApiHelper;

$terminal = TerminalBuilder::init()
    ->id('id2')
    ->mid('mid2')
    ->dailySettlement(false)
    ->settlementPeriod(6)
    ->storeName('storeName4')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

