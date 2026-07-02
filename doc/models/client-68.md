
# Client 68

*This model accepts additional fields of type object.*

## Structure

`Client68`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CustomerId` | `string` | Required | - |
| `Email` | `string` | Required | - |
| `Phone` | `string` | Required | - |
| `FullName` | `string` | Required | - |
| `Country` | `string` | Required | - |
| `StateCode` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

Client68 client68 = new Client68
{
    CustomerId = "NA",
    Email = "akshayadeepsinghal@gmail.com",
    Phone = "+11111111",
    FullName = "PAYOUT USER",
    Country = "AU",
    StateCode = "test",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

