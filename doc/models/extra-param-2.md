
# Extra Param 2

*This model accepts additional fields of type object.*

## Structure

`ExtraParam2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `GooglepayParam` | [`GooglepayParam`](../../doc/models/googlepay-param.md) | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

ExtraParam2 extraParam2 = new ExtraParam2
{
    GooglepayParam = new GooglepayParam
    {
        GoogleMerchantId = "merchant:1234567890",
        GooglepayEncryptedPayload = "{\"signature\":\"MEUCIQC...\",\"intermediateSigningKey\":{...},\"protocolVersion\":\"ECv2\",\"signedMessage\":\"{...}\"}",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

