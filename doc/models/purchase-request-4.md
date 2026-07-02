
# Purchase Request 4

*This model accepts additional fields of type object.*

## Structure

`PurchaseRequest4`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Client` | [`Client65`](../../doc/models/client-65.md) | Required | - |
| `Purchase` | [`Purchase52`](../../doc/models/purchase-52.md) | Required | - |
| `Status` | `string` | Required | - |
| `BrandId` | `string` | Required | - |
| `SkipCapture` | `bool` | Required | - |
| `MerchantRef` | `string` | Required | - |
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
using System.Collections.Generic;

PurchaseRequest4 purchaseRequest4 = new PurchaseRequest4
{
    Client = new Client65
    {
        Email = "example@paysecure.net",
        Country = "IN",
        City = "123",
        StateCode = "ca",
        StreetAddress = "test test",
        ZipCode = "234567",
        Phone = "+91 9999999999",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Purchase = new Purchase52
    {
        Products = new List<Product>
        {
            new Product
            {
                Name = "dk",
                Price = "10",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Status = "created",
    BrandId = "bd69e8a5-adcf-40de-9e43-2b87cb129a5e",
    SkipCapture = true,
    MerchantRef = "d9db7ec0-f94c-4a9d-8883-54c19c222d81",
    SuccessRedirect = "https://your.success.redirect.com",
    PendingRedirect = "https://your.pending.redirect.com",
    FailureRedirect = "https://your.failure.redirect.com",
    SuccessCallback = "https://your.success.callback.com",
    FailureCallback = "https://your.failure.callback.com",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

