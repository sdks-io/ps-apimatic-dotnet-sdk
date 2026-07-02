
# Extra Param 9

*This model accepts additional fields of type object.*

## Structure

`ExtraParam9`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ClientFee` | `double` | Required | - |
| `ToAddress` | [`List<ToAddress1>`](../../doc/models/to-address-1.md) | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

ExtraParam9 extraParam9 = new ExtraParam9
{
    ClientFee = 0.1,
    ToAddress = new List<ToAddress1>
    {
        new ToAddress1
        {
            Symbol = "ETH",
            Network = "ETHEREUM",
            Address = "0xc4db7bBB898B98D15be823454d1dff6C308BC9A4",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new ToAddress1
        {
            Symbol = "USDC",
            Network = "POLYGON",
            Address = "0xc4cs7bBB898B89D15be823445d1dff6C380BC9D3",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

