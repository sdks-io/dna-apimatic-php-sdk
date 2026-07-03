
# Settlement

*This model accepts additional fields of type array.*

## Structure

`Settlement`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `processedDate` | `?DateTime` | Optional | Date that the settlement process was started. | getProcessedDate(): ?\DateTime | setProcessedDate(?\DateTime processedDate): void |
| `settlementDate` | `?DateTime` | Optional | Date that the transaction was settled. | getSettlementDate(): ?\DateTime | setSettlementDate(?\DateTime settlementDate): void |
| `merchantId` | `?string` | Optional | Unique ID for the merchant, allocated by DNA Payments. | getMerchantId(): ?string | setMerchantId(?string merchantId): void |
| `merchantName` | `?string` | Optional | Name of the merchant who processed the transaction. | getMerchantName(): ?string | setMerchantName(?string merchantName): void |
| `amount` | `?float` | Optional | Original requested transaction amount. | getAmount(): ?float | setAmount(?float amount): void |
| `acquirerFee` | `?float` | Optional | Acquiring fee charged for processing the transaction. | getAcquirerFee(): ?float | setAcquirerFee(?float acquirerFee): void |
| `amountToMerchant` | `?float` | Optional | Amount settled to the merchant. | getAmountToMerchant(): ?float | setAmountToMerchant(?float amountToMerchant): void |
| `currency` | `?string` | Optional | Currency of the transaction, e.g. GBP. | getCurrency(): ?string | setCurrency(?string currency): void |
| `operation` | [`?string(Operation)`](../../doc/models/operation.md) | Optional | Confirmation of the operation performed. | getOperation(): ?string | setOperation(?string operation): void |
| `transactionId` | `?string` | Optional | Unique transaction ID. Null for non-transactional fees. | getTransactionId(): ?string | setTransactionId(?string transactionId): void |
| `transactionDate` | `?DateTime` | Optional | Date/time the transaction was processed. | getTransactionDate(): ?\DateTime | setTransactionDate(?\DateTime transactionDate): void |
| `transactionType` | [`?string(TransactionType)`](../../doc/models/transaction-type.md) | Optional | Type of transaction/fee recorded in the Settlement (and, by reference, POS Reporting) API. | getTransactionType(): ?string | setTransactionType(?string transactionType): void |
| `merchantReference` | `?string` | Optional | Unique order number allocated by the merchant. | getMerchantReference(): ?string | setMerchantReference(?string merchantReference): void |
| `cardScheme` | `?string` | Optional | Card scheme used in the transaction. | getCardScheme(): ?string | setCardScheme(?string cardScheme): void |
| `cardType` | [`?string(CardType)`](../../doc/models/card-type.md) | Optional | Type of card used in the transaction. | getCardType(): ?string | setCardType(?string cardType): void |
| `isEuropeanCard` | `?bool` | Optional | Whether the card used is issued in Europe (including the UK). | getIsEuropeanCard(): ?bool | setIsEuropeanCard(?bool isEuropeanCard): void |
| `isCorporateCard` | `?bool` | Optional | Whether the card used is a corporate card. | getIsCorporateCard(): ?bool | setIsCorporateCard(?bool isCorporateCard): void |
| `cardMask` | `?string` | Optional | Masked PAN for the payment card used; contains the first six and last four digits. | getCardMask(): ?string | setCardMask(?string cardMask): void |
| `captureMethod` | [`?string(CaptureMethod)`](../../doc/models/capture-method.md) | Optional | Capture method for the transaction. | getCaptureMethod(): ?string | setCaptureMethod(?string captureMethod): void |
| `issuerCountry` | `?string` | Optional | Country in which the payment card was issued. ISO 3166-1 alpha-3. Null if it cannot be determined. | getIssuerCountry(): ?string | setIssuerCountry(?string issuerCountry): void |
| `merchantCustomData` | `?string` | Optional | Custom data provided by the integrated solution for the transaction. | getMerchantCustomData(): ?string | setMerchantCustomData(?string merchantCustomData): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use DnaPaymentsPartnerReportingSettlementApIsLib\Models\Builders\SettlementBuilder;
use DnaPaymentsPartnerReportingSettlementApIsLib\Utils\DateTimeHelper;
use DnaPaymentsPartnerReportingSettlementApIsLib\ApiHelper;

$settlement = SettlementBuilder::init()
    ->processedDate(DateTimeHelper::fromSimpleDate('2016-03-13'))
    ->settlementDate(DateTimeHelper::fromSimpleDate('2016-03-13'))
    ->merchantId('merchantId8')
    ->merchantName('merchantName2')
    ->amount(216.64)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

