
# Success 6

*This model accepts additional fields of type object.*

## Structure

`Success6`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Currency` | `string` | Required | - |
| `Balance` | `string` | Required | - |
| `PaymentMethod` | `string` | Required | - |
| `Status` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

Success6 success6 = new Success6
{
    Currency = "CAD",
    Balance = "2.22",
    PaymentMethod = "INTERAC-REQUEST-MONEY",
    Status = "success",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

