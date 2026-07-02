
# Success 1

*This model accepts additional fields of type object.*

## Structure

`Success1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Status` | `string` | Required | - |
| `CallbackUrl` | `string` | Required | - |
| `Method` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

Success1 success1 = new Success1
{
    Status = "pending",
    CallbackUrl = "http://18.214.100.20/api/v1/payment/64b034ecc6dccf7d329d9eb3/",
    Method = "GET",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

