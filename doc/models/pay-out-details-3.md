
# Pay Out Details 3

*This model accepts additional fields of type object.*

## Structure

`PayOutDetails3`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Instruction` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

PayOutDetails3 payOutDetails3 = new PayOutDetails3
{
    Instruction = "Please use transaction reference 20514294 with the BTC 77361 at any Fawry store to get cashout within 72 hrs",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

