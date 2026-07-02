
# Payout Request 2

*This model accepts additional fields of type object.*

## Structure

`PayoutRequest2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Client` | [`Client`](../../doc/models/client.md) | Required | - |
| `Purpose` | `string` | Required | - |
| `Currency` | `string` | Required | - |
| `PayoutMethod` | `string` | Required | - |
| `Amount` | `double` | Required | - |
| `SuccessRedirect` | `string` | Required | - |
| `PendingRedirect` | `string` | Required | - |
| `FailureRedirect` | `string` | Required | - |
| `SuccessCallback` | `string` | Required | - |
| `FailureCallback` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

PayoutRequest2 payoutRequest2 = new PayoutRequest2
{
    Client = new Client
    {
        Email = "akshaya@gmail.com",
        StreetAddress = "10 New Burlington StreetApt. 214",
        City = "London",
        FullName = "akshaya singhal",
        ZipCode = "W1S 3BE",
        Country = "CD",
        DateOfBirth = "1994-31-04",
        StateCode = "RJ",
        Phone = "+243999999999",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Purpose = "Testing payout",
    Currency = "CDF",
    PayoutMethod = "PAYOUT-MOBILEMONEY",
    Amount = 100,
    SuccessRedirect = "https://your.success.redirect.com",
    PendingRedirect = "https://your.pending.redirect.com",
    FailureRedirect = "https://your.failure.redirect.com",
    SuccessCallback = "https://your.success.callback.com",
    FailureCallback = "https://your.failure.callback.com",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

