
# Product 1

*This model accepts additional fields of type object.*

## Structure

`Product1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Required | - |
| `Quantity` | `double` | Required | - |
| `Price` | `double` | Required | - |
| `Discount` | `int` | Required | - |
| `TaxPercent` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

Product1 product1 = new Product1
{
    Name = "product name",
    Quantity = 1,
    Price = 10,
    Discount = 0,
    TaxPercent = "0.00",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

