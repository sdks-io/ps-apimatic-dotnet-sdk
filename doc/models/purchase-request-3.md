
# Purchase Request 3

*This model accepts additional fields of type object.*

## Structure

`PurchaseRequest3`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Client` | [`Client65`](../../doc/models/client-65.md) | Required | - |
| `Purchase` | [`Purchase`](../../doc/models/purchase.md) | Required | - |
| `BrandId` | `string` | Required | - |
| `SuccessRedirect` | `string` | Required | - |
| `FailureRedirect` | `string` | Required | - |
| `PendingRedirect` | `string` | Required | - |
| `SuccessCallback` | `string` | Required | - |
| `FailureCallback` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

PurchaseRequest3 purchaseRequest3 = new PurchaseRequest3
{
    Client = new Client65
    {
        Email = "customer@example.com",
        Country = "IN",
        City = "Jaipur",
        StateCode = "RJ",
        StreetAddress = "123 Main Street",
        ZipCode = "302001",
        Phone = "9999999999",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Purchase = new Purchase
    {
        Currency = "USD",
        Products = new List<Product>
        {
            new Product
            {
                Name = "Product Name",
                Price = "10.00",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    BrandId = "{{BrandId}}",
    SuccessRedirect = "https://yoursite.com/success",
    FailureRedirect = "https://yoursite.com/failure",
    PendingRedirect = "https://yoursite.com/pending",
    SuccessCallback = "https://yoursite.com/webhook/success",
    FailureCallback = "https://yoursite.com/webhook/failure",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

