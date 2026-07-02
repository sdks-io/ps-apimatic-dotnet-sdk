
# Create Payout Success 1

*This model accepts additional fields of type object.*

## Structure

`CreatePayoutSuccess1`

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
| `SuccessCallback` | `string` | Required | - |
| `FailureCallback` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

CreatePayoutSuccess1 createPayoutSuccess1 = new CreatePayoutSuccess1
{
    PayoutId = "67efc0586720dd3a164fe8b3",
    Client = new Client13
    {
        CustomerId = "NA",
        Email = "ashishm.21190@gmail.com",
        Phone = "+14377717874",
        FullName = "Test Person-uk",
        Country = "CA",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    UpdatedOn = 1743765592,
    PayoutMethod = "PAYOUT-INTERAC-EXPRESS",
    AmountUnit = "MAJOR",
    Amount = 10,
    ErrorMsg = "",
    Purpose = "test payout",
    CreatedOn = 1743765592,
    MerchantRef = "67efc0586720dd3a164fe8b3",
    MerchantName = "arunsinghal",
    Status = "PAID",
    StatusHistory = new List<StatusHistory>
    {
        new StatusHistory
        {
            Status = "created",
            Timestamp = 1743765592,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new StatusHistory
        {
            Status = "paid",
            Timestamp = 1743765610,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new StatusHistory
        {
            Status = "viewed",
            Timestamp = 1744025266,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ViewedOn = 1744026844,
    Currency = "CAD",
    PaymentOn = 1743765610,
    SuccessCallback = "https://success.com",
    FailureCallback = "https://failure.com",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

