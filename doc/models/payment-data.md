
# Payment Data

*This model accepts additional fields of type object.*

## Structure

`PaymentData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `OnlinePaymentCryptogram` | `string` | Required | - |
| `EciIndicator` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

PaymentData paymentData = new PaymentData
{
    OnlinePaymentCryptogram = "AgAAAAAABk4D...",
    EciIndicator = "05",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

