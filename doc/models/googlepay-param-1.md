
# Googlepay Param 1

*This model accepts additional fields of type object.*

## Structure

`GooglepayParam1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `GoogleMerchantId` | `string` | Required | - |
| `GooglepayDecryptedPayload` | [`GooglepayDecryptedPayload`](../../doc/models/googlepay-decrypted-payload.md) | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

GooglepayParam1 googlepayParam1 = new GooglepayParam1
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
};
```

