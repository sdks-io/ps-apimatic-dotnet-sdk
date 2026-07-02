
# To Address

*This model accepts additional fields of type object.*

## Structure

`ToAddress`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Symbol` | `string` | Required | - |
| `NetworkName` | `string` | Required | - |
| `Address` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

ToAddress toAddress = new ToAddress
{
    Symbol = "ETH",
    NetworkName = "ETHEREUM",
    Address = "0xc4db7bBB898B98D15be823454d1dff6C308BC9A4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

