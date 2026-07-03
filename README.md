
# Getting Started with DNA Payments Partner Reporting & Settlement APIs

## Introduction

Combined OpenAPI 3.0 specification for DNA Payments' Partner Tools: the Reporting API (Ecommerce & POS transaction reporting, Merchants) and the Settlement API. Generated from https://developer.dnapayments.com/docs/partner-tools/reporting/ documentation.

NOTE: The 'Reference' page (https://developer.dnapayments.com/docs/partner-tools/reporting/reporting-api/ecommerce/reference) which defines the full canonical enumerations of Transaction Statuses, Transaction Types, and Payment Methods for the Ecommerce endpoints could not be retrieved (the page returned a redirect error). Fields that rely on that reference (status, type, paymentMethod, cardType on Ecommerce transactions) are therefore modeled as free-form strings with illustrative examples rather than strict enums. Supply that page's content to tighten these definitions.

All URLs shown are the TEST/sandbox environment URLs published in the documentation; no production base URLs were provided in the source documentation.

## Install the Package

Run the following command to install the package and automatically add the dependency to your composer.json file:

```bash
composer require "dna-payments/dna-apimatic-sdk:0.0.1"
```

Or add it to the composer.json file manually as given below:

```json
"require": {
    "dna-payments/dna-apimatic-sdk": "0.0.1"
}
```

You can also view the package at:
https://packagist.org/packages/dna-payments/dna-apimatic-sdk#0.0.1

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/sdks-io/dna-apimatic-php-sdk/tree/0.0.1/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| environment | [`Environment`](https://www.github.com/sdks-io/dna-apimatic-php-sdk/tree/0.0.1/README.md#environments) | The API environment. <br> **Default: `Environment.PRODUCTION`** |
| timeout | `int` | Timeout for API calls in seconds.<br>*Default*: `30` |
| enableRetries | `bool` | Whether to enable retries and backoff feature.<br>*Default*: `false` |
| numberOfRetries | `int` | The number of retries to make.<br>*Default*: `0` |
| retryInterval | `float` | The retry time interval between the endpoint calls.<br>*Default*: `1` |
| backOffFactor | `float` | Exponential backoff factor to increase interval between retries.<br>*Default*: `2` |
| maximumRetryWaitTime | `int` | The maximum wait time in seconds for overall retrying requests.<br>*Default*: `0` |
| retryOnTimeout | `bool` | Whether to retry on request timeout.<br>*Default*: `true` |
| httpStatusCodesToRetry | `array` | Http status codes to retry against.<br>*Default*: `408, 413, 429, 500, 502, 503, 504, 521, 522, 524` |
| httpMethodsToRetry | `array` | Http methods to retry against.<br>*Default*: `'GET', 'PUT'` |
| loggingConfiguration | [`LoggingConfigurationBuilder`](https://www.github.com/sdks-io/dna-apimatic-php-sdk/tree/0.0.1/doc/logging-configuration-builder.md) | Represents the logging configurations for API calls |
| proxyConfiguration | [`ProxyConfigurationBuilder`](https://www.github.com/sdks-io/dna-apimatic-php-sdk/tree/0.0.1/doc/proxy-configuration-builder.md) | Represents the proxy configurations for API calls |
| clientCredentialsAuth | [`ClientCredentialsAuth`](https://www.github.com/sdks-io/dna-apimatic-php-sdk/tree/0.0.1/doc/auth/oauth-2-client-credentials-grant.md) | The Credentials Setter for OAuth 2 Client Credentials Grant |

The API client can be initialized as follows:

```php
use DnaPaymentsPartnerReportingSettlementApIsLib\Logging\LoggingConfigurationBuilder;
use DnaPaymentsPartnerReportingSettlementApIsLib\Logging\RequestLoggingConfigurationBuilder;
use DnaPaymentsPartnerReportingSettlementApIsLib\Logging\ResponseLoggingConfigurationBuilder;
use Psr\Log\LogLevel;
use DnaPaymentsPartnerReportingSettlementApIsLib\Environment;
use DnaPaymentsPartnerReportingSettlementApIsLib\Authentication\ClientCredentialsAuthCredentialsBuilder;
use DnaPaymentsPartnerReportingSettlementApIsLib\Models\OauthScope;
use DnaPaymentsPartnerReportingSettlementApIsLib\DnaPaymentsPartnerReportingSettlementApIsClientBuilder;

$client = DnaPaymentsPartnerReportingSettlementApIsClientBuilder::init()
    ->clientCredentialsAuthCredentials(
        ClientCredentialsAuthCredentialsBuilder::init(
            'OAuthClientId',
            'OAuthClientSecret'
        )
            ->oauthScopes(
                [
                    OauthScope::PARTNERS_REPORTING
                ]
            )
    )
    ->environment(Environment::PRODUCTION)
    ->loggingConfiguration(
        LoggingConfigurationBuilder::init()
            ->level(LogLevel::INFO)
            ->requestConfiguration(RequestLoggingConfigurationBuilder::init()->body(true))
            ->responseConfiguration(ResponseLoggingConfigurationBuilder::init()->headers(true))
    )
    ->build();
```

## Environments

The SDK can be configured to use a different environment for making API calls. Available environments are:

### Fields

| Name | Description |
|  --- | --- |
| PRODUCTION | **Default** Test/Sandbox API server (Reporting & Settlement APIs) |
| ENVIRONMENT2 | Test/Sandbox OAuth2 authorization server |

## Authorization

This API uses the following authentication schemes.

* [`BearerAuth (OAuth 2 Client Credentials Grant)`](https://www.github.com/sdks-io/dna-apimatic-php-sdk/tree/0.0.1/doc/auth/oauth-2-client-credentials-grant.md)

## List of APIs

* [Ecommerce Transactions](https://www.github.com/sdks-io/dna-apimatic-php-sdk/tree/0.0.1/doc/controllers/ecommerce-transactions.md)
* [POS Transactions](https://www.github.com/sdks-io/dna-apimatic-php-sdk/tree/0.0.1/doc/controllers/pos-transactions.md)
* [Authentication](https://www.github.com/sdks-io/dna-apimatic-php-sdk/tree/0.0.1/doc/controllers/authentication.md)
* [Merchants](https://www.github.com/sdks-io/dna-apimatic-php-sdk/tree/0.0.1/doc/controllers/merchants.md)
* [Settlements](https://www.github.com/sdks-io/dna-apimatic-php-sdk/tree/0.0.1/doc/controllers/settlements.md)

## SDK Infrastructure

### Configuration

* [ProxyConfigurationBuilder](https://www.github.com/sdks-io/dna-apimatic-php-sdk/tree/0.0.1/doc/proxy-configuration-builder.md)
* [LoggingConfigurationBuilder](https://www.github.com/sdks-io/dna-apimatic-php-sdk/tree/0.0.1/doc/logging-configuration-builder.md)
* [RequestLoggingConfigurationBuilder](https://www.github.com/sdks-io/dna-apimatic-php-sdk/tree/0.0.1/doc/request-logging-configuration-builder.md)
* [ResponseLoggingConfigurationBuilder](https://www.github.com/sdks-io/dna-apimatic-php-sdk/tree/0.0.1/doc/response-logging-configuration-builder.md)

### HTTP

* [HttpRequest](https://www.github.com/sdks-io/dna-apimatic-php-sdk/tree/0.0.1/doc/http-request.md)

### Utilities

* [ApiResponse](https://www.github.com/sdks-io/dna-apimatic-php-sdk/tree/0.0.1/doc/api-response.md)

