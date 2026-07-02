
# Purchase Request 2

*This model accepts additional fields of type object.*

## Structure

`PurchaseRequest2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Client` | [`Client7`](../../doc/models/client-7.md) | Required | - |
| `Purchase` | [`Purchase55`](../../doc/models/purchase-55.md) | Required | - |
| `PaymentMethod` | `string` | Required | - |
| `BrandId` | `string` | Required | - |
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

PurchaseRequest2 purchaseRequest2 = new PurchaseRequest2
{
    Client = new Client7
    {
        Email = "alpha7.bravo@bravapay.com",
        Country = "GB",
        City = "London",
        StateCode = "LND",
        FullName = "shiba sharma",
        StreetAddress = "10 New Burlington StreetApt. 214",
        ZipCode = "SW1A0AA",
        Phone = "+447755564318",
        Gender = "male",
        DateOfBirth = "2004-04-31",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Purchase = new Purchase55
    {
        Currency = "GBP",
        Products = new List<Product>
        {
            new Product
            {
                Name = "e-commerce",
                Price = "10",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            new Product
            {
                Name = "retail",
                Price = "11",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
        },
        Total = 21,
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    PaymentMethod = "OPEN-BANKING",
    BrandId = "{{Your.brandID}}",
    MerchantRef = "<your_transactionId>",
    SuccessRedirect = "https://your.success.redirect.com",
    PendingRedirect = "https://your.pending.redirect.com",
    FailureRedirect = "https://your.failure.redirect.com",
    SuccessCallback = "https://your.success.callback.com",
    FailureCallback = "https://your.failure.callback.com",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

