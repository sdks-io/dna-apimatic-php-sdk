# Authentication

Obtain access tokens required for all other API calls.

```php
$authenticationApi = $client->getAuthenticationApi();
```

## Class Name

`AuthenticationApi`


# Get Access Token

Prior to querying any Reporting or Settlement API endpoint, an access token must be obtained. This endpoint is shared by both the Reporting API and the Settlement API (both use the `partners_reporting` scope).

:information_source: **Note** This endpoint does not require authentication.

```php
function getAccessToken(string $grantType, string $scope, string $clientId, string $clientSecret): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `grantType` | [`string(GrantType)`](../../doc/models/grant-type.md) | Form, Required | Authorisation type required to confirm the action required. |
| `scope` | [`string(Scope)`](../../doc/models/scope.md) | Form, Required | Scope of the action to be performed with the credentials. |
| `clientId` | `string` | Form, Required | Provided to the integrator following successful creation of a test account. |
| `clientSecret` | `string` | Form, Required | Provided to the integrator following successful creation of a test account. |

## Response Type

**200**: Access token successfully issued.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`AuthTokenResponse`](../../doc/models/auth-token-response.md).

## Example Usage

```php
$grantType = GrantType::CLIENT_CREDENTIALS;

$scope = Scope::PARTNERS_REPORTING;

$clientId = 'client_id8';

$clientSecret = 'client_secret8';

$authenticationApi = $client->getAuthenticationApi();
$apiResponse = $authenticationApi->getAccessToken(
    $grantType,
    $scope,
    $clientId,
    $clientSecret
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'AuthTokenResponse:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Example Response *(as JSON)*

```json
{
  "access_token": "D*OAeMXErWmCSWcZYsyJf0cRZlC5C$hCR2dEGJp7.2q1W*z_iSC9sa3JGLtAR3ZG",
  "expires_in": 7200,
  "refresh_token": "!NnycppKptqQE_w6!0oul!=bCEXlu=JX*7yW!h.xpuHJvs9ums9lPJ1FpUfmSfH7",
  "scope": "partners_reporting",
  "token_type": "Bearer"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request — request format is invalid. | [`ErrorException`](../../doc/models/error-exception.md) |
| 401 | Unauthorized — invalid authentication credentials have been supplied. | [`ErrorException`](../../doc/models/error-exception.md) |

