
# Country Names

*This model accepts additional fields of type object.*

## Structure

`CountryNames`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Any` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

CountryNames countryNames = new CountryNames
{
    Any = "Other",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

