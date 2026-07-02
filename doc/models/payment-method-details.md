
# Payment Method Details

*This model accepts additional fields of type object.*

## Structure

`PaymentMethodDetails`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Pan` | `string` | Required | - |
| `ExpirationMonth` | `int` | Required | - |
| `ExpirationYear` | `int` | Required | - |
| `AuthMethod` | `string` | Required | - |
| `Cryptogram` | `string` | Required | - |
| `EciIndicator` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

PaymentMethodDetails paymentMethodDetails = new PaymentMethodDetails
{
    Pan = "4111111111111111",
    ExpirationMonth = 12,
    ExpirationYear = 2027,
    AuthMethod = "CRYPTOGRAM_3DS",
    Cryptogram = "AgAAAAAABk4D...",
    EciIndicator = "05",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

