
# Purchases Request 11

*This model accepts additional fields of type object.*

## Structure

`PurchasesRequest11`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Client` | [`Client8`](../../doc/models/client-8.md) | Required | - |
| `Purchase` | [`Purchase48`](../../doc/models/purchase-48.md) | Required | - |
| `PaymentMethod` | `string` | Required | - |
| `BrandId` | `string` | Required | - |
| `SuccessRedirect` | `string` | Required | - |
| `PendingRedirect` | `string` | Required | - |
| `FailureRedirect` | `string` | Required | - |
| `SuccessCallback` | `string` | Required | - |
| `FailureCallback` | `string` | Required | - |
| `ExtraParam` | [`ExtraParam8`](../../doc/models/extra-param-8.md) | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

PurchasesRequest11 purchasesRequest11 = new PurchasesRequest11
{
    Client = new Client8
    {
        Email = "gaurav@gmail.com",
        StreetAddress = "test test",
        City = "123",
        FullName = "Gaurav Test",
        ZipCode = "234567",
        Country = "US",
        StateCode = "NYC",
        Phone = "9999999999",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Purchase = new Purchase48
    {
        Currency = "USD",
        Products = new List<Product48>
        {
            new Product48
            {
                Name = "product name",
                Price = 5.86,
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    PaymentMethod = "CRYPTO-BRIDGE",
    BrandId = "cec67fe3-a01d-4d0d-b100-9fafb200fe15",
    SuccessRedirect = "https://your.success.redirect.com",
    PendingRedirect = "https://your.pending.redirect.com",
    FailureRedirect = "https://your.failure.redirect.com",
    SuccessCallback = "https://your.success.callback.com",
    FailureCallback = "https://your.failure.callback.com",
    ExtraParam = new ExtraParam8
    {
        ClientFee = 0.1,
        ToAddress = new List<ToAddress>
        {
            new ToAddress
            {
                Symbol = "ETH",
                NetworkName = "ETHEREUM",
                Address = "0xc4db7bBB898B98D15be823454d1dff6C308BC9A4",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            new ToAddress
            {
                Symbol = "USDC",
                NetworkName = "POLYGON",
                Address = "0xc4cs7bBB898B89D15be823445d1dff6C380BC9D3",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

