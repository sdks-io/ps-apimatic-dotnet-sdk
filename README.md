
# Getting Started with Paysecure API Documentation - Live

## Introduction

### Overview

---


Paysecure is a payment gateway optimization and intelligence service that merchants can use to provide a remote and frictionless payment experience.

This documentation will help you get started with integrating Paysecure but if you have any questions, please do not hesitate to reach out to us via email at [info@paysecure.net](https://)

Please be advised that our support team is only available during standard business hours.

### Environments

---


These are the BaseUrls for the APIs on different environments:

| **Environment** | **Base URL** |
| --- | --- |
| Production | [https://api.paysecure.net/api/v1](https://) |
| Sandbox | [https://api.paysecure.net/api/v1](https://)  <br>`Note: set the Sandbox flag true (checked) in your merchant account. As shown in the image below` |

### Authentication

---


To access the API, you must acquire your unique API key from the merchant dashboard -> API Keys section in your account. Make sure to use this key as a **bearer token** in the Authorization header for every request you send.

`AUTHORIZATION: Bearer Token`

`Token: {{APIKey}} .`

Access your sandbox API key credentials by navigating to your merchant login and checking the 'is sandbox' option, located in the top right corner under merchant profile.

<img src="https://content.pstmn.io/dfe64a66-8699-45c8-9f10-b00f7df380b7/U2NyZWVuc2hvdCAyMDIzLTA5LTE1IGF0IDE2LjU2LjQyLnBuZw==">


To get to the live API key, uncheck the **'Is Sandbox'** option in the top right corner of your merchant dashboard. After unchecking, the page will refresh, and you can generate an API key for live transactions in this environment."

<img src="https://content.pstmn.io/afa2574d-8438-4a63-9b29-81feb0f755e5/U2NyZWVuc2hvdCAyMDIzLTA5LTE1IGF0IDE3LjE0LjI4LnBuZw==">


Reiterating, the API keys in Sandbox mode are for testing (when 'is sandbox' is CHECKED in the top right corner under merchant profile). The live API key credentials are for processing actual card transactions in Live mode (when 'is sandbox' is UNCHECKED in the same location)

### Request Headers

---


Use these headers on every API call unless noted.

| Header | Value | Required | Notes |
| --- | --- | --- | --- |
| `Content-Type` | `application/json` | Yes | All endpoints. Send JSON payloads. |
| `Authorization` | `Bearer {MERCHANT_API_KEY}` | Yes | All endpoints.  <br>Replace with your merchant API key. |
| `BrandId` | `{YOUR_BRAND_ID}` | Conditional | **Session** and **Customer**APIs.  <br>optional in customer APIs but Mandatory in Session APIs |

## Install the Package

If you are building with .NET CLI tools then you can also use the following command:

```bash
dotnet add package PsApimaticSDK --version 0.0.2
```

You can also view the package at:
https://www.nuget.org/packages/PsApimaticSDK/0.0.2

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/sdks-io/ps-apimatic-dotnet-sdk/tree/0.0.2/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| Environment | [`Environment`](https://www.github.com/sdks-io/ps-apimatic-dotnet-sdk/tree/0.0.2/README.md#environments) | The API environment. <br> **Default: `Environment.Production`** |
| Timeout | `TimeSpan` | Http client timeout.<br>*Default*: `TimeSpan.FromSeconds(30)` |
| HttpClientConfiguration | [`Action<HttpClientConfiguration.Builder>`](https://www.github.com/sdks-io/ps-apimatic-dotnet-sdk/tree/0.0.2/doc/http-client-configuration-builder.md) | Action delegate that configures the HTTP client by using the HttpClientConfiguration.Builder for customizing API call settings.<br>*Default*: `new HttpClient()` |
| LogBuilder | [`LogBuilder`](https://www.github.com/sdks-io/ps-apimatic-dotnet-sdk/tree/0.0.2/doc/log-builder.md) | Represents the logging configuration builder for API calls |
| BearerAuthCredentials | [`BearerAuthCredentials`](https://www.github.com/sdks-io/ps-apimatic-dotnet-sdk/tree/0.0.2/doc/auth/oauth-2-bearer-token.md) | The Credentials Setter for OAuth 2 Bearer token |

The API client can be initialized as follows:

### Code-Based Initialization

```csharp
using Microsoft.Extensions.Logging;
using PaysecureApiDocumentationLive.Standard;
using PaysecureApiDocumentationLive.Standard.Authentication;

namespace ConsoleApp;

PaysecureApiDocumentationLiveClient client = new PaysecureApiDocumentationLiveClient.Builder()
    .BearerAuthCredentials(
        new BearerAuthModel.Builder(
            "AccessToken"
        )
        .Build())
    .HttpClientConfig(httpClientConfig =>
        httpClientConfig.Timeout(TimeSpan.FromSeconds(100)))
    .Environment(PaysecureApiDocumentationLive.Standard.Environment.Production)
    .LoggingConfig(config => config
        .LogLevel(LogLevel.Information)
        .RequestConfig(reqConfig => reqConfig.Body(true))
        .ResponseConfig(respConfig => respConfig.Headers(true))
    )
    .Build();
```

### Configuration-Based Initialization

```csharp
using PaysecureApiDocumentationLive.Standard;
using Microsoft.Extensions.Configuration;

namespace ConsoleApp;

// Build the IConfiguration using .NET conventions (JSON, environment, etc.)
var configuration = new ConfigurationBuilder()
    .AddJsonFile("config.json")
    .AddEnvironmentVariables() // [optional] read environment variables
    .Build();

// Instantiate your SDK and configure it from IConfiguration
var client = PaysecureApiDocumentationLiveClient
    .FromConfiguration(configuration.GetSection("PaysecureApiDocumentationLive"));
```

See the [Configuration-Based Initialization](https://www.github.com/sdks-io/ps-apimatic-dotnet-sdk/tree/0.0.2/doc/configuration-based-initialization.md) section for details.

## Environments

The SDK can be configured to use a different environment for making API calls. Available environments are:

### Fields

| Name | Description |
|  --- | --- |
| Production | **Default** |

## Authorization

This API uses the following authentication schemes.

* [`bearer (OAuth 2 Bearer token)`](https://www.github.com/sdks-io/ps-apimatic-dotnet-sdk/tree/0.0.2/doc/auth/oauth-2-bearer-token.md)

## List of APIs

* [Payin AP Is](https://www.github.com/sdks-io/ps-apimatic-dotnet-sdk/tree/0.0.2/doc/controllers/payin-ap-is.md)
* [Payout AP Is](https://www.github.com/sdks-io/ps-apimatic-dotnet-sdk/tree/0.0.2/doc/controllers/payout-ap-is.md)
* [Get Balance API](https://www.github.com/sdks-io/ps-apimatic-dotnet-sdk/tree/0.0.2/doc/controllers/get-balance-api.md)
* [Refund API](https://www.github.com/sdks-io/ps-apimatic-dotnet-sdk/tree/0.0.2/doc/controllers/refund-api.md)
* [🌎 Paypal Wallet](https://www.github.com/sdks-io/ps-apimatic-dotnet-sdk/tree/0.0.2/doc/controllers/paypal-wallet.md)
* [💳 Virtual Cards Payout](https://www.github.com/sdks-io/ps-apimatic-dotnet-sdk/tree/0.0.2/doc/controllers/virtual-cards-payout.md)
* [Trust Score](https://www.github.com/sdks-io/ps-apimatic-dotnet-sdk/tree/0.0.2/doc/controllers/trust-score.md)
* [Cashier AP Is](https://www.github.com/sdks-io/ps-apimatic-dotnet-sdk/tree/0.0.2/doc/controllers/cashier-ap-is.md)
* [Transaction Reporting](https://www.github.com/sdks-io/ps-apimatic-dotnet-sdk/tree/0.0.2/doc/controllers/transaction-reporting.md)
* [Get Balance API V2-Orchestration](https://www.github.com/sdks-io/ps-apimatic-dotnet-sdk/tree/0.0.2/doc/controllers/get-balance-api-v2-orchestration.md)
* [Global Collection](https://www.github.com/sdks-io/ps-apimatic-dotnet-sdk/tree/0.0.2/doc/controllers/global-collection.md)
* [Payout Manual Review](https://www.github.com/sdks-io/ps-apimatic-dotnet-sdk/tree/0.0.2/doc/controllers/payout-manual-review.md)
* [AP Is](https://www.github.com/sdks-io/ps-apimatic-dotnet-sdk/tree/0.0.2/doc/controllers/ap-is.md)
* [Payout](https://www.github.com/sdks-io/ps-apimatic-dotnet-sdk/tree/0.0.2/doc/controllers/payout.md)
* [Payin](https://www.github.com/sdks-io/ps-apimatic-dotnet-sdk/tree/0.0.2/doc/controllers/payin.md)
* [API](https://www.github.com/sdks-io/ps-apimatic-dotnet-sdk/tree/0.0.2/doc/controllers/api.md)

## SDK Infrastructure

### Configuration

* [Configuration-Based Initialization](https://www.github.com/sdks-io/ps-apimatic-dotnet-sdk/tree/0.0.2/doc/configuration-based-initialization.md)
* [HttpClientConfiguration](https://www.github.com/sdks-io/ps-apimatic-dotnet-sdk/tree/0.0.2/doc/http-client-configuration.md)
* [HttpClientConfigurationBuilder](https://www.github.com/sdks-io/ps-apimatic-dotnet-sdk/tree/0.0.2/doc/http-client-configuration-builder.md)
* [LogBuilder](https://www.github.com/sdks-io/ps-apimatic-dotnet-sdk/tree/0.0.2/doc/log-builder.md)
* [LogRequestBuilder](https://www.github.com/sdks-io/ps-apimatic-dotnet-sdk/tree/0.0.2/doc/log-request-builder.md)
* [LogResponseBuilder](https://www.github.com/sdks-io/ps-apimatic-dotnet-sdk/tree/0.0.2/doc/log-response-builder.md)
* [ProxyConfigurationBuilder](https://www.github.com/sdks-io/ps-apimatic-dotnet-sdk/tree/0.0.2/doc/proxy-configuration-builder.md)

### HTTP

* [HttpCallback](https://www.github.com/sdks-io/ps-apimatic-dotnet-sdk/tree/0.0.2/doc/http-callback.md)
* [HttpContext](https://www.github.com/sdks-io/ps-apimatic-dotnet-sdk/tree/0.0.2/doc/http-context.md)
* [HttpRequest](https://www.github.com/sdks-io/ps-apimatic-dotnet-sdk/tree/0.0.2/doc/http-request.md)
* [HttpResponse](https://www.github.com/sdks-io/ps-apimatic-dotnet-sdk/tree/0.0.2/doc/http-response.md)
* [HttpStringResponse](https://www.github.com/sdks-io/ps-apimatic-dotnet-sdk/tree/0.0.2/doc/http-string-response.md)

### Utilities

* [ApiException](https://www.github.com/sdks-io/ps-apimatic-dotnet-sdk/tree/0.0.2/doc/api-exception.md)
* [ApiResponse](https://www.github.com/sdks-io/ps-apimatic-dotnet-sdk/tree/0.0.2/doc/api-response.md)
* [ApiHelper](https://www.github.com/sdks-io/ps-apimatic-dotnet-sdk/tree/0.0.2/doc/api-helper.md)

