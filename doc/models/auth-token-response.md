
# Auth Token Response

*This model accepts additional fields of type array.*

## Structure

`AuthTokenResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `accessToken` | `?string` | Optional | Access token to be used in subsequent API calls. | getAccessToken(): ?string | setAccessToken(?string accessToken): void |
| `expiresIn` | `?int` | Optional | Number of seconds until the access_token expires. | getExpiresIn(): ?int | setExpiresIn(?int expiresIn): void |
| `refreshToken` | `?string` | Optional | Reserved for future use. | getRefreshToken(): ?string | setRefreshToken(?string refreshToken): void |
| `scope` | `?string` | Optional | - | getScope(): ?string | setScope(?string scope): void |
| `tokenType` | [`?string(TokenType)`](../../doc/models/token-type.md) | Optional | - | getTokenType(): ?string | setTokenType(?string tokenType): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use DnaPaymentsPartnerReportingSettlementApIsLib\Models\Builders\AuthTokenResponseBuilder;
use DnaPaymentsPartnerReportingSettlementApIsLib\Models\TokenType;
use DnaPaymentsPartnerReportingSettlementApIsLib\ApiHelper;

$authTokenResponse = AuthTokenResponseBuilder::init()
    ->accessToken('access_token2')
    ->expiresIn(144)
    ->refreshToken('refresh_token4')
    ->scope('partners_reporting')
    ->tokenType(TokenType::BEARER)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

