
# Header

*This model accepts additional fields of type object.*

## Structure

`Header`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `EphemeralPublicKey` | `string` | Required | - |
| `PublicKeyHash` | `string` | Required | - |
| `TransactionId` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

Header header = new Header
{
    EphemeralPublicKey = "...",
    PublicKeyHash = "...",
    TransactionId = "...",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

