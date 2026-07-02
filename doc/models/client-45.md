
# Client 45

*This model accepts additional fields of type object.*

## Structure

`Client45`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Email` | `string` | Required | - |
| `Country` | `string` | Required | - |
| `Phone` | `string` | Required | - |
| `FullName` | `string` | Required | - |
| `StateCode` | `string` | Required | - |
| `SpeiClabe` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

Client45 client45 = new Client45
{
    Email = "ashishm.21190@gmail.com",
    Country = "MX",
    Phone = "+14377717874",
    FullName = "MARCO ANTONIO FERNANDEZ RAMIREZ",
    StateCode = "test",
    SpeiClabe = "012180027944986158",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

