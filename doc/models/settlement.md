
# Settlement

*This model accepts additional fields of type object.*

## Structure

`Settlement`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `SettlementId` | `string` | Required | - |
| `Amount` | `int` | Required | - |
| `Currency` | `string` | Required | - |
| `Status` | `string` | Required | - |
| `SettledOn` | `int` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

Settlement settlement = new Settlement
{
    SettlementId = "1234",
    Amount = 100,
    Currency = "USD",
    Status = "settled",
    SettledOn = -41795,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

