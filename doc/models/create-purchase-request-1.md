
# Create Purchase Request 1

*This model accepts additional fields of type object.*

## Structure

`CreatePurchaseRequest1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Client` | [`Client`](../../doc/models/client.md) | Required | - |
| `Purchase` | [`Purchase10`](../../doc/models/purchase-10.md) | Required | - |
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

CreatePurchaseRequest1 createPurchaseRequest1 = new CreatePurchaseRequest1
{
    Client = new Client
    {
        Email = "seo2009@test.com",
        StreetAddress = "10 New Burlington Street Apt. 214",
        City = "Sydney",
        FullName = "Test test",
        ZipCode = "W1S 3BE",
        Country = "KR",
        DateOfBirth = "1970-07-10",
        StateCode = "QLD",
        Phone = "+447755564318",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Purchase = new Purchase10
    {
        Currency = "KRW",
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
    PaymentMethod = "VIRTUAL-ACCOUNT",
    BrandId = "f6aff7d7-bb40-4857-bc84-9b4c8310b043",
    SuccessRedirect = "https://your.success.redirect.url",
    PendingRedirect = "https://your.pending.redirect.url",
    FailureRedirect = "https://your.failure.redirect.url",
    SuccessCallback = "https://your.success.callback.url",
    FailureCallback = "https://your.failure.callback.url",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

