
# Purchases Decrypted Flow Request 1

*This model accepts additional fields of type object.*

## Structure

`PurchasesDecryptedFlowRequest1`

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
| `ExtraParam` | [`ExtraParam5`](../../doc/models/extra-param-5.md) | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

PurchasesDecryptedFlowRequest1 purchasesDecryptedFlowRequest1 = new PurchasesDecryptedFlowRequest1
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
    ExtraParam = new ExtraParam5
    {
        ApplepayParam = new ApplepayParam1
        {
            ApplepayDecryptedPayload = new ApplepayDecryptedPayload
            {
                ApplicationPrimaryAccountNumber = "4111111111111111",
                ApplicationExpirationDate = "2712",
                CurrencyCode = "840",
                TransactionAmount = 1000,
                DeviceManufacturerIdentifier = "040010030273",
                PaymentDataType = "3DSecure",
                PaymentData = new PaymentData
                {
                    OnlinePaymentCryptogram = "AgAAAAAABk4D...",
                    EciIndicator = "05",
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

