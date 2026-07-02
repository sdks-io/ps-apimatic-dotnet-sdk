
# Purchase Session Request

*This model accepts additional fields of type object.*

## Structure

`PurchaseSessionRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CustomerId` | `string` | Required | - |
| `MerchantRef` | `string` | Required | - |
| `Currency` | `string` | Required | - |
| `Products` | [`List<Product>`](../../doc/models/product.md) | Required | - |
| `TotalAmount` | `string` | Required | - |
| `PaymentMethod` | `string` | Required | - |
| `SuccessRedirect` | `string` | Required | - |
| `FailureRedirect` | `string` | Required | - |
| `PendingRedirect` | `string` | Required | - |
| `SuccessCallback` | `string` | Required | - |
| `FailureCallback` | `string` | Required | - |
| `ExtraParam` | [`ExtraParam20`](../../doc/models/extra-param-20.md) | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

PurchaseSessionRequest purchaseSessionRequest = new PurchaseSessionRequest
{
    CustomerId = "68fed1855ebbe829416b08c6",
    MerchantRef = "rahultestcustomer1@paysecure.net",
    Currency = "EUR",
    Products = new List<Product>
    {
        new Product
        {
            Name = "Product1",
            Price = "10",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new Product
        {
            Name = "Product2",
            Price = "12",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    TotalAmount = "22",
    PaymentMethod = "VISA",
    SuccessRedirect = "https://merchant-success-page.com/",
    FailureRedirect = "https://merchant-failure-page.com/",
    PendingRedirect = "https://merchant-pending-page.com/",
    SuccessCallback = "https://your.success.callback.com",
    FailureCallback = "https://your.failure.callback.com",
    ExtraParam = new ExtraParam20
    {
        Param1 = "value1",
        ShowCryptoConversion = "yes",
        CryptoCurrencies = "[\"BTC\",\"ETH\",\"USDT\",\"XRP\",\"LTC\",\"DOGE\",\"ETC\",\"BNB\",\"USDC\",\"SOL\",\"ADA\",\"BCH\",\"DASH\",\"BTG\",\"ZEC\",\"DGB\",\"EOS\",\"XLM\",\"TRX\",\"QTUM\",\"POL\",\"SHIB\",\"LINK\",\"DAI\",\"TON\",\"AVAX\",\"FDUSD\",\"ARB\",\"OP\"]",
        Param3 = "value3",
        Param4 = "value4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

