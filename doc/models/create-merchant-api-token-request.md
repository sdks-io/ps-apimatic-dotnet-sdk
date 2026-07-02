
# Create Merchant Api Token Request

*This model accepts additional fields of type object.*

## Structure

`CreateMerchantApiTokenRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ApiLabel` | `string` | Required | - |
| `IsSandbox` | `bool` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

CreateMerchantApiTokenRequest createMerchantApiTokenRequest = new CreateMerchantApiTokenRequest
{
    ApiLabel = "testlabel18",
    IsSandbox = false,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

