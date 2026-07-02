# API

```csharp
Api api = client.Api;
```

## Class Name

`Api`

## Methods

* [Partial Refund API](../../doc/controllers/api.md#partial-refund-api)
* [Partial Refund Status API](../../doc/controllers/api.md#partial-refund-status-api)


# Partial Refund API

## Refund Scenarios

### Partial Refund

Purchase Amount: 10

Refund Amount: 8

Result:

- Refunded Amount: 8

- Remaining Refundable Amount: 2

- Transaction Status: PARTIALLY_REFUNDED

Full Refund Using Partial Refund API

Purchase Amount: 10

Refund Amount: 10

Result:

- Refunded Amount: 10

- Remaining Refundable Amount: 0

- Transaction Status: PARTIAL REFUNDED

### Multiple Partial Refunds

Purchase Amount: 10

- Refund #1: 3

- Refund #2: 2

- Refund #3: 5

Result:

- Total Refunded Amount: 10

- Remaining Refundable Amount: 0

Final Transaction Status: PARTIAL REFUNDED

:information_source: **Note** This endpoint does not require authentication.

```csharp
PartialRefundApiAsync(
    string accept,
    Models.PartialRefundApiRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accept` | `string` | Header, Required | - |
| `body` | [`PartialRefundApiRequest`](../../doc/models/partial-refund-api-request.md) | Body, Required | - |

## Response Type

**200**

`Task`

## Example Usage

```csharp
string accept = "*/*";
PartialRefundApiRequest body = new PartialRefundApiRequest
{
    Amount = "5.12",
    Reason = "Partial Refunds Testing",
};

try
{
    await api.PartialRefundApiAsync(
        accept,
        body
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is Success51Exception)
    {
       // TODO: Handle Success51Exception exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | [`Success51Exception`](../../doc/models/success-51-exception.md) |


# Partial Refund Status API

:information_source: **Note** This endpoint does not require authentication.

```csharp
PartialRefundStatusApiAsync(
    Models.PartialRefundStatusApiRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`PartialRefundStatusApiRequest`](../../doc/models/partial-refund-status-api-request.md) | Body, Required | - |

## Response Type

**200**

`Task`

## Example Usage

```csharp
PartialRefundStatusApiRequest body = new PartialRefundStatusApiRequest
{
    RefundId = "refundid",
};

try
{
    await api.PartialRefundStatusApiAsync(body);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is Success51Exception)
    {
       // TODO: Handle Success51Exception exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | [`Success51Exception`](../../doc/models/success-51-exception.md) |

