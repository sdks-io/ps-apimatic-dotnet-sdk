
# Applepay Token

*This model accepts additional fields of type object.*

## Structure

`ApplepayToken`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Version` | `string` | Required | - |
| `Data` | `string` | Required | - |
| `Signature` | `string` | Required | - |
| `Header` | [`Header`](../../doc/models/header.md) | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

ApplepayToken applepayToken = new ApplepayToken
{
    Version = "EC_v1",
    Data = "...",
    Signature = "...",
    Header = new Header
    {
        EphemeralPublicKey = "...",
        PublicKeyHash = "...",
        TransactionId = "...",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

