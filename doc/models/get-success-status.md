
# Get Success Status

*This model accepts additional fields of type object.*

## Structure

`GetSuccessStatus`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PayoutId` | `string` | Required | - |
| `Client` | [`Client13`](../../doc/models/client-13.md) | Required | - |
| `UpdatedOn` | `int` | Required | - |
| `PayoutMethod` | `string` | Required | - |
| `AmountUnit` | `string` | Required | - |
| `Amount` | `int` | Required | - |
| `ErrorMsg` | `string` | Required | - |
| `Purpose` | `string` | Required | - |
| `CreatedOn` | `int` | Required | - |
| `MerchantRef` | `string` | Required | - |
| `MerchantName` | `string` | Required | - |
| `Status` | `string` | Required | - |
| `StatusHistory` | [`List<StatusHistory>`](../../doc/models/status-history.md) | Required | - |
| `ViewedOn` | `int` | Required | - |
| `Currency` | `string` | Required | - |
| `PaymentOn` | `int` | Required | - |
| `PayOutDetails` | [`PayOutDetails`](../../doc/models/pay-out-details.md) | Required | - |
| `SuccessCallback` | `string` | Required | - |
| `FailureCallback` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

GetSuccessStatus getSuccessStatus = new GetSuccessStatus
{
    PayoutId = "66bf2e76e3defc36cd575481",
    Client = new Client13
    {
        CustomerId = "NA",
        Email = "ashishm.21190@gmail.com",
        Phone = "+14377717874",
        FullName = "Ashish Mistry",
        Country = "CA",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    UpdatedOn = 1723805728,
    PayoutMethod = "PAYOUT-INTERAC-ETRANSFER",
    AmountUnit = "MAJOR",
    Amount = 12,
    ErrorMsg = "",
    Purpose = "test payout",
    CreatedOn = 1723805302,
    MerchantRef = "66bf2e76e3defc36cd575481",
    MerchantName = "arunsinghal",
    Status = "PAID",
    StatusHistory = new List<StatusHistory>
    {
        new StatusHistory
        {
            Status = "created",
            Timestamp = 1723805302,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new StatusHistory
        {
            Status = "payout_in_process",
            Timestamp = 1723805310,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new StatusHistory
        {
            Status = "paid",
            Timestamp = 1723805728,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new StatusHistory
        {
            Status = "viewed",
            Timestamp = 1738750221,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ViewedOn = 1738750221,
    Currency = "USD",
    PaymentOn = 1723805728,
    PayOutDetails = new PayOutDetails
    {
        Name = "INTERAC E-TRANSFER",
        EmailAddress = "ashishm.21190@gmail.com",
        SecretQa = "q66276336575481202",
        SecretAnswer = "a66276336575481202",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    SuccessCallback = "https://webhook.site/d7660184-d724-480c-bad0-cf0480f5518e",
    FailureCallback = "https://webhook.site/d7660184-d724-480c-bad0-cf0480f5518e",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

