
# Check White List Doesn T Exists

*This model accepts additional fields of type object.*

## Structure

`CheckWhiteListDoesnTExists`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Message` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

CheckWhiteListDoesnTExists checkWhiteListDoesnTExists = new CheckWhiteListDoesnTExists
{
    Message = "NOTEXIST",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

