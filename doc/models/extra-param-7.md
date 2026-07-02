
# Extra Param 7

*This model accepts additional fields of type object.*

## Structure

`ExtraParam7`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PayId` | `string` | Required | - |
| `BankName` | `string` | Required | - |
| `AccountName` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

ExtraParam7 extraParam7 = new ExtraParam7
{
    PayId = "KeU6r2egQmQZeqUfkPYC7HSU1EDrn2GYyU",
    BankName = "test bank name",
    AccountName = "arun",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

