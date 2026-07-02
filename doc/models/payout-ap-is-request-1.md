
# Payout Ap Is Request 1

*This model accepts additional fields of type object.*

## Structure

`PayoutApIsRequest1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Client` | [`Client67`](../../doc/models/client-67.md) | Required | - |
| `Purpose` | `string` | Required | - |
| `Currency` | `string` | Required | - |
| `PayoutMethod` | `string` | Required | - |
| `Amount` | `int` | Required | - |
| `SuccessCallback` | `string` | Required | - |
| `FailureCallback` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

PayoutApIsRequest1 payoutApIsRequest1 = new PayoutApIsRequest1
{
    Client = new Client67
    {
        Email = "akshayadeepsinghal@gmail.com",
        Country = "AU",
        Phone = "+11111111",
        FullName = "PAYOUT USER",
        StateCode = "test",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Purpose = "test payout",
    Currency = "AUD",
    PayoutMethod = "PAYOUT-NEOSURF",
    Amount = 1,
    SuccessCallback = "https://success.com",
    FailureCallback = "https://failure.com",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

