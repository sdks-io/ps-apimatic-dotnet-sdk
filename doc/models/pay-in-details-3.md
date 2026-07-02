
# Pay in Details 3

*This model accepts additional fields of type object.*

## Structure

`PayInDetails3`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Required | - |
| `EmailAddress` | `string` | Required | - |
| `ReferenceNumber` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

PayInDetails3 payInDetails3 = new PayInDetails3
{
    Name = "INTERAC E-TRANSFER",
    EmailAddress = "fund@ieft.ca",
    ReferenceNumber = "8g1lya",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

