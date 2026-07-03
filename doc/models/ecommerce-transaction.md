
# Ecommerce Transaction

*This model accepts additional fields of type array.*

## Structure

`EcommerceTransaction`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `?string` | Optional | Unique transaction ID. | getId(): ?string | setId(?string id): void |
| `merchantId` | `?string` | Optional | Unique ID for the merchant, allocated by DNA Payments. | getMerchantId(): ?string | setMerchantId(?string merchantId): void |
| `merchantName` | `?string` | Optional | Name of the merchant. | getMerchantName(): ?string | setMerchantName(?string merchantName): void |
| `merchantReference` | `?string` | Optional | Unique order number allocated by the merchant. | getMerchantReference(): ?string | setMerchantReference(?string merchantReference): void |
| `amount` | `?float` | Optional | Original requested transaction amount. | getAmount(): ?float | setAmount(?float amount): void |
| `currency` | `?string` | Optional | Transaction currency code. ISO 4217 format, e.g. GBP. | getCurrency(): ?string | setCurrency(?string currency): void |
| `createdDate` | `?DateTime` | Optional | Date/time the transaction was created on the DNA Platform. | getCreatedDate(): ?\DateTime | setCreatedDate(?\DateTime createdDate): void |
| `authDate` | `?DateTime` | Optional | Date/time the transaction authorisation was attempted with the acquirer. | getAuthDate(): ?\DateTime | setAuthDate(?\DateTime authDate): void |
| `confirmDate` | `?DateTime` | Optional | Date/time the transaction was confirmed on the DNA Platform. | getConfirmDate(): ?\DateTime | setConfirmDate(?\DateTime confirmDate): void |
| `processedDate` | `?DateTime` | Optional | Date/time the transaction was processed (last action performed, e.g. charged/settled/refunded). | getProcessedDate(): ?\DateTime | setProcessedDate(?\DateTime processedDate): void |
| `processedAmount` | `?float` | Optional | Charged/Settled/Refunded amount. | getProcessedAmount(): ?float | setProcessedAmount(?float processedAmount): void |
| `type` | `?string` | Optional | Transaction type. See the Ecommerce Reference documentation for the full list (not available at spec-generation time). | getType(): ?string | setType(?string type): void |
| `status` | `?string` | Optional | Status of the transaction. See the Ecommerce Reference documentation for the full list (not available at spec-generation time). | getStatus(): ?string | setStatus(?string status): void |
| `paymentMethod` | `?string` | Optional | Payment method used on the transaction. See the Ecommerce Reference documentation for the full list (not available at spec-generation time). | getPaymentMethod(): ?string | setPaymentMethod(?string paymentMethod): void |
| `cardType` | `?string` | Optional | Type of card used in the transaction. | getCardType(): ?string | setCardType(?string cardType): void |
| `cardScheme` | `?string` | Optional | Card scheme used in the transaction, e.g. mastercard, visa. | getCardScheme(): ?string | setCardScheme(?string cardScheme): void |
| `cardMask` | `?string` | Optional | Masked PAN for the payment card used; contains the first six and last four digits. | getCardMask(): ?string | setCardMask(?string cardMask): void |
| `issuer` | `?string` | Optional | Issuer of the payment card used in the transaction. | getIssuer(): ?string | setIssuer(?string issuer): void |
| `issuerCountry` | `?string` | Optional | Country in which the payment card was issued. ISO 3166-1 alpha-3. | getIssuerCountry(): ?string | setIssuerCountry(?string issuerCountry): void |
| `responseCode` | `?string` | Optional | Response code returned by the acquirer during authorisation. | getResponseCode(): ?string | setResponseCode(?string responseCode): void |
| `authCode` | `?string` | Optional | Authorisation code issued by the acquirer/issuer for the transaction, when applicable. | getAuthCode(): ?string | setAuthCode(?string authCode): void |
| `avsResult` | `?string` | Optional | Result of the Address Verification System (AVS) check. | getAvsResult(): ?string | setAvsResult(?string avsResult): void |
| `avsHouseNumberResult` | `?string` | Optional | Result of the AVS 'House Number' check. | getAvsHouseNumberResult(): ?string | setAvsHouseNumberResult(?string avsHouseNumberResult): void |
| `avsPostcodeResult` | `?string` | Optional | Result of the AVS 'Post Code' check. | getAvsPostcodeResult(): ?string | setAvsPostcodeResult(?string avsPostcodeResult): void |
| `cscResult` | `?string` | Optional | Result of the Cardholder Security Code (CSC) check. | getCscResult(): ?string | setCscResult(?string cscResult): void |
| `payerAuthenticationResult` | `?string` | Optional | Result of the Payer Authentication enrollment/authentication checks, format Enrollment/Authentication e.g. Y/A. | getPayerAuthenticationResult(): ?string | setPayerAuthenticationResult(?string payerAuthenticationResult): void |
| `payerIp` | `?string` | Optional | IP address of the consumer. Subject to GDPR confirmation; may be removed. | getPayerIp(): ?string | setPayerIp(?string payerIp): void |
| `payerName` | `?string` | Optional | Consumer name. Subject to GDPR confirmation; may be removed. | getPayerName(): ?string | setPayerName(?string payerName): void |
| `payerEmail` | `?string` | Optional | Email address of the consumer. Subject to GDPR confirmation; may be removed. | getPayerEmail(): ?string | setPayerEmail(?string payerEmail): void |
| `payerPhone` | `?string` | Optional | Phone number of the consumer. Subject to GDPR confirmation; may be removed. | getPayerPhone(): ?string | setPayerPhone(?string payerPhone): void |
| `ipCountry` | `?string` | Optional | Country where the purchase was made. Subject to GDPR confirmation; may be removed. | getIpCountry(): ?string | setIpCountry(?string ipCountry): void |
| `ipCity` | `?string` | Optional | City where the purchase was made. Subject to GDPR confirmation; may be removed. | getIpCity(): ?string | setIpCity(?string ipCity): void |
| `ipLatitude` | `?float` | Optional | Locational data – latitude. Subject to GDPR confirmation; may be removed. | getIpLatitude(): ?float | setIpLatitude(?float ipLatitude): void |
| `ipLongitude` | `?float` | Optional | Locational data – longitude. Subject to GDPR confirmation; may be removed. | getIpLongitude(): ?float | setIpLongitude(?float ipLongitude): void |
| `merchantCustomData` | `?string` | Optional | Base64-encoded custom data supplied by the merchant with the transaction request. Max 1024 bytes. Not used for any processing, purely recorded. | getMerchantCustomData(): ?string | setMerchantCustomData(?string merchantCustomData): void |
| `description` | `?string` | Optional | Descriptive text passed in the Payment Request for the transaction. | getDescription(): ?string | setDescription(?string description): void |
| `parentTransactionId` | `?string` | Optional | If the transaction is a full/partial refund, the transactionId of the original/linked sale. | getParentTransactionId(): ?string | setParentTransactionId(?string parentTransactionId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use DnaPaymentsPartnerReportingSettlementApIsLib\Models\Builders\EcommerceTransactionBuilder;
use DnaPaymentsPartnerReportingSettlementApIsLib\ApiHelper;

$ecommerceTransaction = EcommerceTransactionBuilder::init()
    ->id('id8')
    ->merchantId('merchantId4')
    ->merchantName('merchantName8')
    ->merchantReference('merchantReference8')
    ->amount(26.4)
    ->currency('GBP')
    ->type('retail')
    ->status('charged')
    ->paymentMethod('card')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

