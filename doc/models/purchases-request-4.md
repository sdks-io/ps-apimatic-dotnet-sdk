
# Purchases Request 4

*This model accepts additional fields of type object.*

## Structure

`PurchasesRequest4`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Client` | [`Client`](../../doc/models/client.md) | Required | - |
| `Purchase` | [`Purchase10`](../../doc/models/purchase-10.md) | Required | - |
| `PaymentMethod` | `string` | Required | - |
| `MerchantRef` | `string` | Required | - |
| `BrandId` | `string` | Required | - |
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

PurchasesRequest4 purchasesRequest4 = new PurchasesRequest4
{
    Client = new Client
    {
        Email = "test@gmail.com",
        StreetAddress = "Praça da Bíblia 1308",
        City = "Jaipur",
        FullName = "test test",
        ZipCode = "302022",
        Country = "IN",
        DateOfBirth = "1994-31-04",
        StateCode = "RJ",
        Phone = "+91 9634988765",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Purchase = new Purchase10
    {
        Currency = "INR",
        Products = new List<Product7>
        {
            new Product7
            {
                Name = "test",
                Price = 100,
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    PaymentMethod = "UPI-QR",
    MerchantRef = "test12",
    BrandId = "{{merchant_brand_id}}",
    SuccessRedirect = "https://your.success.redirect.com",
    PendingRedirect = "https://your.pending.redirect.com",
    FailureRedirect = "https://your.failure.redirect.com",
    SuccessCallback = "https://your.success.callback.com",
    FailureCallback = "https://your.failure.callback.com",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

