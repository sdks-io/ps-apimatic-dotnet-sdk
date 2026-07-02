
# Purchases Request 6

*This model accepts additional fields of type object.*

## Structure

`PurchasesRequest6`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Client` | [`Client`](../../doc/models/client.md) | Required | - |
| `Purchase` | [`Purchase10`](../../doc/models/purchase-10.md) | Required | - |
| `BrandId` | `string` | Required | - |
| `PaymentMethod` | `string` | Required | - |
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

PurchasesRequest6 purchasesRequest6 = new PurchasesRequest6
{
    Client = new Client
    {
        Email = "rahultest@gmail.com",
        StreetAddress = "10 New Burlington StreetApt. 214",
        City = "London",
        FullName = "Rahul Agarwal",
        ZipCode = "W1S 3BE",
        Country = "GB",
        DateOfBirth = "1994-31-04",
        StateCode = "RJ",
        Phone = "+91 9634088561",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Purchase = new Purchase10
    {
        Currency = "EUR",
        Products = new List<Product7>
        {
            new Product7
            {
                Name = "gaming cards ",
                Price = 10,
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    BrandId = "your-brandid",
    PaymentMethod = "GOOGLEPAY-REDIRECT",
    SuccessRedirect = "https://your-redirect-url?issucces=true",
    PendingRedirect = "https://your-redirect-url?ispending=true",
    FailureRedirect = "https://your-redirect-url?isfailure=true",
    SuccessCallback = "https://your-webhook-url",
    FailureCallback = "https://your-webhook-url",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

