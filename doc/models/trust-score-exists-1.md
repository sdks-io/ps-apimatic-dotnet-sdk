
# Trust Score Exists 1

*This model accepts additional fields of type object.*

## Structure

`TrustScoreExists1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TransactionAllowed` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

TrustScoreExists1 trustScoreExists1 = new TrustScoreExists1
{
    TransactionAllowed = "YES",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

