
# Payout Ap Is Request

*This model accepts additional fields of type object.*

## Structure

`PayoutApIsRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Client` | [`Client45`](../../doc/models/client-45.md) | Required | - |
| `Purpose` | `string` | Required | - |
| `Currency` | `string` | Required | - |
| `PayoutMethod` | `string` | Required | - |
| `BrandId` | `string` | Required | - |
| `Amount` | `int` | Required | - |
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

PayoutApIsRequest payoutApIsRequest = new PayoutApIsRequest
{
    Client = new Client45
    {
        Email = "ashishm.21190@gmail.com",
        Country = "MX",
        Phone = "+14377717874",
        FullName = "MARCO ANTONIO FERNANDEZ RAMIREZ",
        StateCode = "test",
        SpeiClabe = "012180027944986158",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Purpose = "payout",
    Currency = "MXN",
    PayoutMethod = "PAYOUT-SPEI",
    BrandId = "{{merchant_brand_id}}",
    Amount = 20,
    SuccessRedirect = "https://your.success.redirect.com",
    PendingRedirect = "https://your.pending.redirect.com",
    FailureRedirect = "https://your.failure.redirect.com",
    SuccessCallback = "https://your.success.callback.com",
    FailureCallback = "https://your.failure.callback.com",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

