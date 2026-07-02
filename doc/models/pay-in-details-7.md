
# Pay in Details 7

*This model accepts additional fields of type object.*

## Structure

`PayInDetails7`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Clabe` | `string` | Required | - |
| `Beneficiary` | `string` | Required | - |
| `Amount` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

PayInDetails7 payInDetails7 = new PayInDetails7
{
    Clabe = "710969000049618169",
    Beneficiary = "CHOICEPAY LTD.",
    Amount = "100.00",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

