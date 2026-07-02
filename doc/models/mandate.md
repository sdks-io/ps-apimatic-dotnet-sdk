
# Mandate

*This model accepts additional fields of type object.*

## Structure

`Mandate`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MandateMaxAmount` | `string` | Required | - |
| `AmountVariability` | `string` | Required | - |
| `StartDate` | `string` | Required | - |
| `EndDate` | `string` | Required | - |
| `Frequency` | `string` | Required | - |
| `Rule` | `string` | Required | - |
| `MValue` | `int` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

Mandate mandate = new Mandate
{
    MandateMaxAmount = "5000",
    AmountVariability = "Fixed",
    StartDate = "1598965200",
    EndDate = "1914141600",
    Frequency = "MONTHLY",
    Rule = "on",
    MValue = 1,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

