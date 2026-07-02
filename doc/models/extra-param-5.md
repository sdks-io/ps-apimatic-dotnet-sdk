
# Extra Param 5

*This model accepts additional fields of type object.*

## Structure

`ExtraParam5`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ApplepayParam` | [`ApplepayParam1`](../../doc/models/applepay-param-1.md) | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

ExtraParam5 extraParam5 = new ExtraParam5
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
};
```

