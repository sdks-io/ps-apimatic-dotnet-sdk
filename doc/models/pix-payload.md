
# Pix Payload

*This model accepts additional fields of type object.*

## Structure

`PixPayload`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Payload` | `string` | Required | - |
| `QrCode` | `string` | Required | - |
| `ExpirationDate` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

PixPayload pixPayload = new PixPayload
{
    Payload = "00020101021226800014br.gov.bcb.pix2558pix.asaas.com/qr/cobv/e3eb36eb-7e9b-404d-9bd3-b486a42da3445204000053039865802BR5925A55 CONSULTORIA EM CREDIT6009Sao Paulo61080455202062070503***630451CA",
    QrCode = "iVBORw0KGgoAAAANSUhEUgAAAZ8AAAGfCAIAAAAPgEjDAAAP4UlEQVR42u3bUY7cSA4EUN … ..",
    ExpirationDate = "2025-03-27 23:59:59",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

