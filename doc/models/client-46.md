
# Client 46

*This model accepts additional fields of type object.*

## Structure

`Client46`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CustomerId` | `string` | Required | - |
| `Email` | `string` | Required | - |
| `Phone` | `string` | Required | - |
| `FullName` | `string` | Required | - |
| `Country` | `string` | Required | - |
| `SpeiClabe` | `string` | Required | - |
| `StateCode` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

Client46 client46 = new Client46
{
    CustomerId = "NA",
    Email = "ashishm.21190@gmail.com",
    Phone = "+14377717874",
    FullName = "MARCO ANTONIO FERNANDEZ RAMIREZ",
    Country = "MX",
    SpeiClabe = "012180027944986155",
    StateCode = "test",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

