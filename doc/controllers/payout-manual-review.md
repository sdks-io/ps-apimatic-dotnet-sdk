# Payout Manual Review

```csharp
PayoutManualReviewApi payoutManualReviewApi = client.PayoutManualReviewApi;
```

## Class Name

`PayoutManualReviewApi`

## Methods

* [List Payouts](../../doc/controllers/payout-manual-review.md#list-payouts)
* [Approve Payout](../../doc/controllers/payout-manual-review.md#approve-payout)
* [Approve Payout with Remarks](../../doc/controllers/payout-manual-review.md#approve-payout-with-remarks)
* [Reject Payout](../../doc/controllers/payout-manual-review.md#reject-payout)
* [Reject Payout with Remarks](../../doc/controllers/payout-manual-review.md#reject-payout-with-remarks)


# List Payouts

:information_source: **Note** This endpoint does not require authentication.

```csharp
ListPayoutsAsync(
    int pageNo,
    int pageSize,
    string status,
    string timezone,
    string startDate,
    string endDate,
    string paymentMethod,
    string email,
    string customerSegment)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `pageNo` | `int` | Query, Required | - |
| `pageSize` | `int` | Query, Required | - |
| `status` | `string` | Query, Required | - |
| `timezone` | `string` | Query, Required | - |
| `startDate` | `string` | Query, Required | - |
| `endDate` | `string` | Query, Required | - |
| `paymentMethod` | `string` | Query, Required | - |
| `email` | `string` | Query, Required | - |
| `customerSegment` | `string` | Query, Required | - |

## Response Type

**200**

`Task`

## Example Usage

```csharp
int pageNo = 1;
int pageSize = 10;
string status = "error";
string timezone = "Asia/Kolkata";
string startDate = "2025-01-01 00:00:00";
string endDate = "2026-04-27 00:00:00";
string paymentMethod = "PAYOUT-SPEI, PAYOUT-INTERAC-ETRANSFER";
string email = "testmail+2@gmail.com,%testmail+2669@gmail.com";
string customerSegment = "NA";
try
{
    await payoutManualReviewApi.ListPayoutsAsync(
        pageNo,
        pageSize,
        status,
        timezone,
        startDate,
        endDate,
        paymentMethod,
        email,
        customerSegment
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Approve Payout

:information_source: **Note** This endpoint does not require authentication.

```csharp
ApprovePayoutAsync(
    string action,
    object body,
    string payoutId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `action` | `string` | Query, Required | - |
| `body` | `object` | Body, Required | - |
| `payoutId` | `string` | Template, Required | - |

## Response Type

**200**

`Task`

## Example Usage

```csharp
string action = "approve";
object body = ApiHelper.JsonDeserialize<object>("{}");
string payoutId = "payout_id6";
try
{
    await payoutManualReviewApi.ApprovePayoutAsync(
        action,
        body,
        payoutId
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Approve Payout with Remarks

:information_source: **Note** This endpoint does not require authentication.

```csharp
ApprovePayoutWithRemarksAsync(
    string action,
    Models.ApprovePayoutWithRemarksRequest body,
    string payoutId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `action` | `string` | Query, Required | - |
| `body` | [`ApprovePayoutWithRemarksRequest`](../../doc/models/approve-payout-with-remarks-request.md) | Body, Required | - |
| `payoutId` | `string` | Template, Required | - |

## Response Type

**200**

`Task`

## Example Usage

```csharp
string action = "approve";
ApprovePayoutWithRemarksRequest body = new ApprovePayoutWithRemarksRequest
{
    Remarks = "Verified against invoice #4821",
};

string payoutId = "payout_id6";
try
{
    await payoutManualReviewApi.ApprovePayoutWithRemarksAsync(
        action,
        body,
        payoutId
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Reject Payout

:information_source: **Note** This endpoint does not require authentication.

```csharp
RejectPayoutAsync(
    string action,
    object body,
    string payoutId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `action` | `string` | Query, Required | - |
| `body` | `object` | Body, Required | - |
| `payoutId` | `string` | Template, Required | - |

## Response Type

**200**

`Task`

## Example Usage

```csharp
string action = "reject";
object body = ApiHelper.JsonDeserialize<object>("{}");
string payoutId = "payout_id6";
try
{
    await payoutManualReviewApi.RejectPayoutAsync(
        action,
        body,
        payoutId
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Reject Payout with Remarks

:information_source: **Note** This endpoint does not require authentication.

```csharp
RejectPayoutWithRemarksAsync(
    string action,
    Models.RejectPayoutWithRemarksRequest body,
    string payoutId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `action` | `string` | Query, Required | - |
| `body` | [`RejectPayoutWithRemarksRequest`](../../doc/models/reject-payout-with-remarks-request.md) | Body, Required | - |
| `payoutId` | `string` | Template, Required | - |

## Response Type

**200**

`Task`

## Example Usage

```csharp
string action = "reject";
RejectPayoutWithRemarksRequest body = new RejectPayoutWithRemarksRequest
{
    Remarks = "Failed KYC verification",
};

string payoutId = "payout_id6";
try
{
    await payoutManualReviewApi.RejectPayoutWithRemarksAsync(
        action,
        body,
        payoutId
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```

