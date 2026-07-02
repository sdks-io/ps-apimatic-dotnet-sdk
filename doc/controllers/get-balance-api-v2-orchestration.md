# Get Balance API V2-Orchestration

```csharp
GetBalanceApiV2OrchestrationApi getBalanceApiV2OrchestrationApi = client.GetBalanceApiV2OrchestrationApi;
```

## Class Name

`GetBalanceApiV2OrchestrationApi`


# Checking Balance

## **API for checking available balance**

1. URL :- /getBalance/

2. RequestType: POST

3. Request Body

Note: Currency is not a mandatory parameter. If no parameter is specified then all respective currency balances would be provided, if any specific currency parameter is provided then only that currency balance would be provided.

:information_source: **Note** This endpoint does not require authentication.

```csharp
CheckingBalanceAsync(
    Models.CheckingBalanceRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CheckingBalanceRequest`](../../doc/models/checking-balance-request.md) | Body, Required | - |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.CheckingBalancePayoutSuccess2](../../doc/models/checking-balance-payout-success-2.md).

## Example Usage

```csharp
CheckingBalanceRequest body = new CheckingBalanceRequest
{
    PaymentMethod = "PAYOUT-INTERAC-ETRANSFER",
};

try
{
    ApiResponse<CheckingBalancePayoutSuccess2> result = await getBalanceApiV2OrchestrationApi.CheckingBalanceAsync(body);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```

## Example Response *(as JSON)*

```json
{
  "paymentMethod": "PAYOUT-INTERAC-ETRANSFER",
  "status": "success",
  "gateways": [
    {
      "gatewayName": "payhost",
      "status": "success",
      "error": null,
      "balances": [
        {
          "currency": "CAD",
          "balance": 808.38
        },
        {
          "currency": "USD",
          "balance": 803.38
        }
      ]
    },
    {
      "gatewayName": "choicepaypg",
      "status": "success",
      "error": null,
      "balances": [
        {
          "currency": "CAD",
          "balance": 808.38
        },
        {
          "currency": "USD",
          "balance": 808.38
        }
      ]
    }
  ],
  "aggregatedBalances": [
    {
      "currency": "CAD",
      "balance": 1616.76
    },
    {
      "currency": "USD",
      "balance": 1611.76
    }
  ]
}
```

