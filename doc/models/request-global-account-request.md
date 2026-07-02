
# Request Global Account Request

*This model accepts additional fields of type object.*

## Structure

`RequestGlobalAccountRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Country` | `string` | Required | - |
| `Currency` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

RequestGlobalAccountRequest requestGlobalAccountRequest = new RequestGlobalAccountRequest
{
    Country = "AE",
    Currency = "AED",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

