
# Purchases Decrypted Flow Request

*This model accepts additional fields of type object.*

## Structure

`PurchasesDecryptedFlowRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Client` | [`Client52`](../../doc/models/client-52.md) | Required | - |
| `Purchase` | [`Purchase`](../../doc/models/purchase.md) | Required | - |
| `PaymentMethod` | `string` | Required | - |
| `BrandId` | `string` | Required | - |
| `SuccessRedirect` | `string` | Required | - |
| `PendingRedirect` | `string` | Required | - |
| `FailureRedirect` | `string` | Required | - |
| `SuccessCallback` | `string` | Required | - |
| `FailureCallback` | `string` | Required | - |
| `ExtraParam` | [`ExtraParam3`](../../doc/models/extra-param-3.md) | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

PurchasesDecryptedFlowRequest purchasesDecryptedFlowRequest = new PurchasesDecryptedFlowRequest
{
    Client = new Client52
    {
        CustomerId = "NA",
        Email = "himanshu1@paysecure.net",
        FullName = "OpHM",
        DateOfBirth = "1800-01-01",
        StreetAddress = "SB-124",
        Country = "BR",
        City = "DLJPR",
        ZipCode = "110001",
        Cc = new List<string>
        {

        },
        Bcc = new List<string>
        {

        },
        StateCode = "DL",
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
                Price = "10",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    PaymentMethod = "GOOGLEPAY",
    BrandId = "f1764688-d991-481b-be63-9ee7f33dcd31",
    SuccessRedirect = "https://google.com/",
    PendingRedirect = "https://paysecure.net",
    FailureRedirect = "https://facebook.com/",
    SuccessCallback = "https://your.success.callback.com",
    FailureCallback = "https://your.failure.callback.com",
    ExtraParam = new ExtraParam3
    {
        GooglepayParam = new GooglepayParam1
        {
            GoogleMerchantId = "merchant:1234567890",
            GooglepayDecryptedPayload = new GooglepayDecryptedPayload
            {
                MessageExpiration = "1735689600000",
                MessageId = "AH2EjtfkYz...",
                PaymentMethod = "CARD",
                PaymentMethodDetails = new PaymentMethodDetails
                {
                    Pan = "4111111111111111",
                    ExpirationMonth = 12,
                    ExpirationYear = 2027,
                    AuthMethod = "CRYPTOGRAM_3DS",
                    Cryptogram = "AgAAAAAABk4D...",
                    EciIndicator = "05",
                    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
                },
                GatewayMerchantId = "your_gateway_merchant_id",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

