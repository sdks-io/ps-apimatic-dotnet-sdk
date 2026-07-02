
# Product 2

*This model accepts additional fields of type object.*

## Structure

`Product2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Required | - |
| `Quantity` | `int` | Required | - |
| `Price` | `int` | Required | - |
| `Discount` | `int` | Required | - |
| `TaxPercent` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

Product2 product2 = new Product2
{
    Name = "dk",
    Quantity = 1,
    Price = 100,
    Discount = 0,
    TaxPercent = "0.00",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

