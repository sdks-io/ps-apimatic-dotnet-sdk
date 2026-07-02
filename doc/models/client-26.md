
# Client 26

*This model accepts additional fields of type object.*

## Structure

`Client26`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Email` | `string` | Required | - |
| `FullName` | `string` | Required | - |
| `TaxNumber` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

Client26 client26 = new Client26
{
    Email = "test@gmail.com",
    FullName = "Test test",
    TaxNumber = "39933551809",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

