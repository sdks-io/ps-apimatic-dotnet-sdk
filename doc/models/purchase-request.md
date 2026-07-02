
# Purchase Request

*This model accepts additional fields of type object.*

## Structure

`PurchaseRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Client` | [`Client`](../../doc/models/client.md) | Required | - |
| `Purchase` | [`Purchase`](../../doc/models/purchase.md) | Required | - |
| `MerchantRef` | `string` | Required | - |
| `PaymentMethod` | `string` | Required | - |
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

PurchaseRequest purchaseRequest = new PurchaseRequest
{
    Client = new Client
    {
        Email = "rahultest@gmail.com",
        StreetAddress = "Praça João da Silva Machado, 909",
        City = "Jaipur",
        FullName = "Rahul Agarwal",
        ZipCode = "01000-000",
        Country = "IN",
        DateOfBirth = "1991-07-10",
        StateCode = "SP",
        Phone = "+91 9634458881",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Purchase = new Purchase
    {
        Currency = "EUR",
        Products = new List<Product>
        {
            new Product
            {
                Name = "e-commerce",
                Price = "5",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    MerchantRef = "rahul2345test",
    PaymentMethod = "MASTER",
    BrandId = "your-brand-id",
    SuccessRedirect = "//your.success.redirect.com",
    PendingRedirect = "//your.pending.redirect.com",
    FailureRedirect = "//your.failue.redirect.com",
    SuccessCallback = "https://your.success.callback.com",
    FailureCallback = "https://your.failure.callback.com",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

