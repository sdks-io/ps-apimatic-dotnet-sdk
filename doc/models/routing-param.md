
# Routing Param

*This model accepts additional fields of type object.*

## Structure

`RoutingParam`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `BankCode` | `string` | Required | - |
| `BankBranchCode` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

RoutingParam routingParam = new RoutingParam
{
    BankCode = "897678",
    BankBranchCode = "888",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

