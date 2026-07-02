
# Googlepay Param

*This model accepts additional fields of type object.*

## Structure

`GooglepayParam`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `GoogleMerchantId` | `string` | Required | - |
| `GooglepayEncryptedPayload` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

GooglepayParam googlepayParam = new GooglepayParam
{
    GoogleMerchantId = "merchant:1234567890",
    GooglepayEncryptedPayload = "{\"signature\":\"MEUCIQC...\",\"intermediateSigningKey\":{...},\"protocolVersion\":\"ECv2\",\"signedMessage\":\"{...}\"}",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

