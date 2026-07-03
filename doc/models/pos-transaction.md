
# Pos Transaction

*This model accepts additional fields of type array.*

## Structure

`PosTransaction`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `merchantId` | `?string` | Optional | Unique ID for the merchant, allocated by DNA Payments. | getMerchantId(): ?string | setMerchantId(?string merchantId): void |
| `merchantName` | `?string` | Optional | Name of the merchant. | getMerchantName(): ?string | setMerchantName(?string merchantName): void |
| `transactionDate` | `?DateTime` | Optional | Date/time the transaction was created on the DNA Platform. | getTransactionDate(): ?\DateTime | setTransactionDate(?\DateTime transactionDate): void |
| `amount` | `?float` | Optional | Transaction amount. | getAmount(): ?float | setAmount(?float amount): void |
| `currency` | `?string` | Optional | Transaction currency code. ISO 4217 format, e.g. GBP. | getCurrency(): ?string | setCurrency(?string currency): void |
| `status` | [`?string(Status1)`](../../doc/models/status-1.md) | Optional | success: successful transaction. failed: failed transaction. | getStatus(): ?string | setStatus(?string status): void |
| `returnCode` | `?string` | Optional | Response code returned by the Acquirer during the authorisation process. | getReturnCode(): ?string | setReturnCode(?string returnCode): void |
| `returnCodeDescription` | `?string` | Optional | Description of the returnCode returned by the Acquirer. | getReturnCodeDescription(): ?string | setReturnCodeDescription(?string returnCodeDescription): void |
| `transactionId` | `?string` | Optional | Unique ID allocated to the transaction. | getTransactionId(): ?string | setTransactionId(?string transactionId): void |
| `terminalId` | `?string` | Optional | Unique Terminal ID for the merchant, allocated by DNA Payments. | getTerminalId(): ?string | setTerminalId(?string terminalId): void |
| `operation` | [`?string(Operation)`](../../doc/models/operation.md) | Optional | Confirmation of the operation performed. | getOperation(): ?string | setOperation(?string operation): void |
| `transactionType` | [`?string(TransactionType)`](../../doc/models/transaction-type.md) | Optional | Type of transaction/fee recorded in the Settlement (and, by reference, POS Reporting) API. | getTransactionType(): ?string | setTransactionType(?string transactionType): void |
| `transactionCountry` | `?string` | Optional | Country where the transaction was processed. | getTransactionCountry(): ?string | setTransactionCountry(?string transactionCountry): void |
| `transactionCity` | `?string` | Optional | City where the transaction was processed. | getTransactionCity(): ?string | setTransactionCity(?string transactionCity): void |
| `cardScheme` | `?string` | Optional | Card scheme used in the transaction, e.g. mastercard, visa. | getCardScheme(): ?string | setCardScheme(?string cardScheme): void |
| `cardMask` | `?string` | Optional | Masked PAN for the payment card used; contains the first six and last four digits. | getCardMask(): ?string | setCardMask(?string cardMask): void |
| `cardType` | `?string` | Optional | Type of card used in the transaction. | getCardType(): ?string | setCardType(?string cardType): void |
| `isEuropeanCard` | `?bool` | Optional | Whether the card used was issued in Europe (including the UK). | getIsEuropeanCard(): ?bool | setIsEuropeanCard(?bool isEuropeanCard): void |
| `isCorporateCard` | `?bool` | Optional | Whether the card used is a corporate card. | getIsCorporateCard(): ?bool | setIsCorporateCard(?bool isCorporateCard): void |
| `captureMethod` | [`?string(CaptureMethod)`](../../doc/models/capture-method.md) | Optional | Capture method for the transaction. | getCaptureMethod(): ?string | setCaptureMethod(?string captureMethod): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use DnaPaymentsPartnerReportingSettlementApIsLib\Models\Builders\PosTransactionBuilder;
use DnaPaymentsPartnerReportingSettlementApIsLib\Utils\DateTimeHelper;
use DnaPaymentsPartnerReportingSettlementApIsLib\ApiHelper;

$posTransaction = PosTransactionBuilder::init()
    ->merchantId('merchantId2')
    ->merchantName('merchantName6')
    ->transactionDate(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
    ->amount(45.58)
    ->currency('GBP')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

