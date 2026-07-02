
# Googlepay Decrypted Payload

*This model accepts additional fields of type object.*

## Structure

`GooglepayDecryptedPayload`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MessageExpiration` | `string` | Required | - |
| `MessageId` | `string` | Required | - |
| `PaymentMethod` | `string` | Required | - |
| `PaymentMethodDetails` | [`PaymentMethodDetails`](../../doc/models/payment-method-details.md) | Required | - |
| `GatewayMerchantId` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

GooglepayDecryptedPayload googlepayDecryptedPayload = new GooglepayDecryptedPayload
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
};
```

