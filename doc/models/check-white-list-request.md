
# Check White List Request

*This model accepts additional fields of type object.*

## Structure

`CheckWhiteListRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Email` | `string` | Required | - |
| `CardNum` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

CheckWhiteListRequest checkWhiteListRequest = new CheckWhiteListRequest
{
    Email = "dev@paysecure.net",
    CardNum = "5178006985381351",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

