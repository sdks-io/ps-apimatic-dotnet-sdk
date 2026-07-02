
# Pause Mandate Request

*This model accepts additional fields of type object.*

## Structure

`PauseMandateRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MandateId` | `string` | Required | - |
| `Command` | `string` | Required | - |
| `PauseStartDate` | `string` | Required | - |
| `PauseEndDate` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

PauseMandateRequest pauseMandateRequest = new PauseMandateRequest
{
    MandateId = "685cc8515e3af922dd0e8c31",
    Command = "pause",
    PauseStartDate = "1761985415",
    PauseEndDate = "1761985415",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

