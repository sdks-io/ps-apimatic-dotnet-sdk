
# Purchases Encrypted Flow Request 1

*This model accepts additional fields of type object.*

## Structure

`PurchasesEncryptedFlowRequest1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Client` | [`Client57`](../../doc/models/client-57.md) | Required | - |
| `Purchase` | [`Purchase`](../../doc/models/purchase.md) | Required | - |
| `PaymentMethod` | `string` | Required | - |
| `BrandId` | `string` | Required | - |
| `SuccessRedirect` | `string` | Required | - |
| `PendingRedirect` | `string` | Required | - |
| `FailureRedirect` | `string` | Required | - |
| `ExtraParam` | [`ExtraParam4`](../../doc/models/extra-param-4.md) | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

PurchasesEncryptedFlowRequest1 purchasesEncryptedFlowRequest1 = new PurchasesEncryptedFlowRequest1
{
    Client = new Client57
    {
        Email = "customer@example.com",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Purchase = new Purchase
    {
        Currency = "USD",
        Products = new List<Product>
        {
            new Product
            {
                Name = "Product",
                Price = "10.00",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    PaymentMethod = "APPLEPAY",
    BrandId = "your_brand_id",
    SuccessRedirect = "https://success.com",
    PendingRedirect = "https://pending.com",
    FailureRedirect = "https://failure.com",
    ExtraParam = new ExtraParam4
    {
        ApplepayParam = new ApplepayParam
        {
            ApplepayToken = new ApplepayToken
            {
                Version = "EC_v1",
                Data = "...",
                Signature = "...",
                Header = new Header
                {
                    EphemeralPublicKey = "...",
                    PublicKeyHash = "...",
                    TransactionId = "...",
                    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
                },
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

