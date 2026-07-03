
# Capture Method

Capture method for the transaction.

## Enumeration

`CaptureMethod`

## Fields

| Name |
|  --- |
| `ECOM` |
| `ECOMPAYBYBANKAPP` |
| `ECOMOPENBANKING` |
| `ECOMKLARNA` |
| `MOTO` |
| `RECURRING` |
| `POS` |
| `POSCONTACTLESS` |
| `STORED` |
| `POSOPENBANKING` |
| `POSALIPAY` |

## Example

```php
use DnaPaymentsPartnerReportingSettlementApIsLib\Models\CaptureMethod;

$captureMethod = CaptureMethod::POSOPENBANKING;
```

