# Get Balance API

```csharp
GetBalanceApi getBalanceApi = client.GetBalanceApi;
```

## Class Name

`GetBalanceApi`

## Methods

* [Checking Balance](../../doc/controllers/get-balance-api.md#checking-balance)
* [Checking Balance 1](../../doc/controllers/get-balance-api.md#checking-balance-1)
* [Checking Balance 2](../../doc/controllers/get-balance-api.md#checking-balance-2)
* [Checking Balance 3](../../doc/controllers/get-balance-api.md#checking-balance-3)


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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.CheckingBalancePayoutSuccess](../../doc/models/checking-balance-payout-success.md).

## Example Usage

```csharp
CheckingBalanceRequest body = new CheckingBalanceRequest
{
    PaymentMethod = "INTERAC-ETRANSFER",
};

try
{
    ApiResponse<CheckingBalancePayoutSuccess> result = await getBalanceApi.CheckingBalanceAsync(body);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```

## Example Response *(as JSON)*

```json
{
  "paymentMethod": "INTERAC-ETRANSFER",
  "status": "success",
  "data": [
    {
      "currency": "AUD",
      "balance": "0.00"
    },
    {
      "currency": "BRL",
      "balance": "0.00"
    },
    {
      "currency": "EUR",
      "balance": "0.00"
    },
    {
      "currency": "INR",
      "balance": "0.00"
    },
    {
      "currency": "JPY",
      "balance": "0.00"
    },
    {
      "currency": "USD",
      "balance": "0.00"
    }
  ]
}
```


# Checking Balance 1

## **API for Checking Balance payout**

1. URL :- /getBalance/

2. RequestType: POST

3. Request Body

Note: Currency is not a mandatory parameter. If no parameter is specified then all respective currency balances would be provided, if any specific currency parameter is provided then only that currency balance would be provided.

:information_source: **Note** This endpoint does not require authentication.

```csharp
CheckingBalance1Async(
    Models.CheckingBalanceRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CheckingBalanceRequest`](../../doc/models/checking-balance-request.md) | Body, Required | - |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.Success6](../../doc/models/success-6.md).

## Example Usage

```csharp
CheckingBalanceRequest body = new CheckingBalanceRequest
{
    PaymentMethod = "INTERAC-REQUEST-MONEY",
};

try
{
    ApiResponse<Success6> result = await getBalanceApi.CheckingBalance1Async(body);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```

## Example Response *(as JSON)*

```json
{
  "currency": "CAD",
  "balance": "2.22",
  "paymentMethod": "INTERAC-REQUEST-MONEY",
  "status": "success"
}
```


# Checking Balance 2

## **API for Checking Balance payout**

1. URL :- /getBalance/

2. RequestType: POST

3. Request Body

Note: Currency is not a mandatory parameter. If no parameter is specified then all respective currency balances would be provided, if any specific currency parameter is provided then only that currency balance would be provided.

:information_source: **Note** This endpoint does not require authentication.

```csharp
CheckingBalance2Async(
    Models.CheckingBalanceRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CheckingBalanceRequest`](../../doc/models/checking-balance-request.md) | Body, Required | - |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.CheckingBalancePayoutSuccess](../../doc/models/checking-balance-payout-success.md).

## Example Usage

```csharp
CheckingBalanceRequest body = new CheckingBalanceRequest
{
    PaymentMethod = "INTERAC",
};

try
{
    ApiResponse<CheckingBalancePayoutSuccess> result = await getBalanceApi.CheckingBalance2Async(body);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```

## Example Response *(as JSON)*

```json
{
  "paymentMethod": "FAWRYPAY",
  "status": "success",
  "data": [
    {
      "currency": "AUD",
      "balance": "0.00"
    },
    {
      "currency": "CAD",
      "balance": "0.00"
    },
    {
      "currency": "EGP",
      "balance": "-1.20"
    },
    {
      "currency": "EUR",
      "balance": "0.00"
    },
    {
      "currency": "GBP",
      "balance": "0.00"
    },
    {
      "currency": "INR",
      "balance": "0.00"
    },
    {
      "currency": "NGN",
      "balance": "0.00"
    },
    {
      "currency": "USD",
      "balance": "0.00"
    },
    {
      "currency": "ZAR",
      "balance": "0.00"
    }
  ]
}
```


# Checking Balance 3

## **API for Checking Balance payout**

1. URL :- /getBalance/

2. RequestType: POST

3. Request Body

Note: Currency is not a mandatory parameter. If no parameter is specified then all respective currency balances would be provided, if any specific currency parameter is provided then only that currency balance would be provided.

:information_source: **Note** This endpoint does not require authentication.

```csharp
CheckingBalance3Async(
    Models.CheckingBalanceRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CheckingBalanceRequest`](../../doc/models/checking-balance-request.md) | Body, Required | - |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.Success24](../../doc/models/success-24.md).

## Example Usage

```csharp
CheckingBalanceRequest body = new CheckingBalanceRequest
{
    PaymentMethod = "BANKTRANSFER",
};

try
{
    ApiResponse<Success24> result = await getBalanceApi.CheckingBalance3Async(body);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is FailureException)
    {
       // TODO: Handle FailureException exception here
    }
}
```

## Example Response *(as JSON)*

```json
{
  "paymentMethod": "BANKTRANSFER",
  "status": "success",
  "data": [
    {
      "currency": "AUD",
      "balance": "0.00"
    },
    {
      "currency": "USD",
      "balance": "46813.79"
    },
    {
      "currency": "JPY",
      "balance": "1012.00"
    }
  ]
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`FailureException`](../../doc/models/failure-exception.md) |

