
# Requiredinput

*This model accepts additional fields of type object.*

## Structure

`Requiredinput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Ip` | `string` | Required | - |
| `Email` | `string` | Required | - |
| `Url` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

Requiredinput requiredinput = new Requiredinput
{
    Ip = "111.11.11.11",
    Email = "test@gmail.com",
    Url = "https://www.asos.com/",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

