
# Mandate 2

*This model accepts additional fields of type object.*

## Structure

`Mandate2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Frequency` | `string` | Required | - |
| `Rule` | `string` | Required | - |
| `MValue` | `string` | Required | - |
| `MandateMaxAmount` | `string` | Required | - |
| `AmountVariability` | `string` | Required | - |
| `EndDate` | `string` | Required | - |
| `MandateStatus` | `string` | Required | - |
| `MandateId` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

Mandate2 mandate2 = new Mandate2
{
    Frequency = "ASPRESENTED",
    Rule = "on",
    MValue = "value6",
    MandateMaxAmount = "mandate_max_amount0",
    AmountVariability = "Variable",
    EndDate = "end_date6",
    MandateStatus = "CREATED",
    MandateId = "69f8d167db7ca561ab27c484",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

