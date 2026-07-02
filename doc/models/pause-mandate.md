
# Pause Mandate

*This model accepts additional fields of type object.*

## Structure

`PauseMandate`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MandateId` | `string` | Required | - |
| `PauseEndDate` | `int` | Required | - |
| `Message` | `string` | Required | - |
| `PauseStartDate` | `int` | Required | - |
| `Status` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

PauseMandate pauseMandate = new PauseMandate
{
    MandateId = "693c053feef6a6b6928b48b0",
    PauseEndDate = 1769859769,
    Message = "Mandate paused configuration done successfully for the selected duration",
    PauseStartDate = 1769857969,
    Status = "PAUSED",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

