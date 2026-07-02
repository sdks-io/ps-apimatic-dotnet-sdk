
# Success 39

*This model accepts additional fields of type object.*

## Structure

`Success39`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MandateId` | `string` | Required | - |
| `Message` | `string` | Required | - |
| `RevokeDate` | `int` | Required | - |
| `Status` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

Success39 success39 = new Success39
{
    MandateId = "6943aabe3f5c35b0f7849768",
    Message = "Mandate revoked successfully",
    RevokeDate = 1769857766,
    Status = "REVOKED",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

