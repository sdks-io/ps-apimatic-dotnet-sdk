
# Extra Param 25

*This model accepts additional fields of type object.*

## Structure

`ExtraParam25`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TokenReference` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

ExtraParam25 extraParam25 = new ExtraParam25
{
    TokenReference = "token_ref",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

