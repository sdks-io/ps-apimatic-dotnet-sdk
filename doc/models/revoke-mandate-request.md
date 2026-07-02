
# Revoke Mandate Request

*This model accepts additional fields of type object.*

## Structure

`RevokeMandateRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MandateId` | `string` | Required | - |
| `Command` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

RevokeMandateRequest revokeMandateRequest = new RevokeMandateRequest
{
    MandateId = "685cc8515e3af922dd0e8c31",
    Command = "revoke",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

