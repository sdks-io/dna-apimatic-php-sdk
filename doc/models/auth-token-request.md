
# Auth Token Request

*This model accepts additional fields of type array.*

## Structure

`AuthTokenRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `grantType` | `string` | Required, Constant | Authorisation type required to confirm the action required.<br><br>**Value**: `'client_credentials'` | getGrantType(): string | setGrantType(string grantType): void |
| `scope` | `string` | Required, Constant | Scope of the action to be performed with the credentials.<br><br>**Value**: `'partners_reporting'` | getScope(): string | setScope(string scope): void |
| `clientId` | `string` | Required | Provided to the integrator following successful creation of a test account. | getClientId(): string | setClientId(string clientId): void |
| `clientSecret` | `string` | Required | Provided to the integrator following successful creation of a test account. | getClientSecret(): string | setClientSecret(string clientSecret): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use DnaPaymentsPartnerReportingSettlementApIsLib\Models\Builders\AuthTokenRequestBuilder;
use DnaPaymentsPartnerReportingSettlementApIsLib\ApiHelper;

$authTokenRequest = AuthTokenRequestBuilder::init(
    'client_id4',
    'client_secret0'
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

