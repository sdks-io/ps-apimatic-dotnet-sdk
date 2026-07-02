
# Product 49

*This model accepts additional fields of type object.*

## Structure

`Product49`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Required | - |
| `Quantity` | `int` | Required | - |
| `Price` | `double` | Required | - |
| `Discount` | `int` | Required | - |
| `TaxPercent` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

Product49 product49 = new Product49
{
    Name = "product name",
    Quantity = 1,
    Price = 5.86,
    Discount = 0,
    TaxPercent = "0.00",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

