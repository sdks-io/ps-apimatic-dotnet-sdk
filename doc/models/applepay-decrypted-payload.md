
# Applepay Decrypted Payload

*This model accepts additional fields of type object.*

## Structure

`ApplepayDecryptedPayload`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ApplicationPrimaryAccountNumber` | `string` | Required | - |
| `ApplicationExpirationDate` | `string` | Required | - |
| `CurrencyCode` | `string` | Required | - |
| `TransactionAmount` | `int` | Required | - |
| `DeviceManufacturerIdentifier` | `string` | Required | - |
| `PaymentDataType` | `string` | Required | - |
| `PaymentData` | [`PaymentData`](../../doc/models/payment-data.md) | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

ApplepayDecryptedPayload applepayDecryptedPayload = new ApplepayDecryptedPayload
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
};
```

