
# Applepay Param

*This model accepts additional fields of type object.*

## Structure

`ApplepayParam`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ApplepayToken` | [`ApplepayToken`](../../doc/models/applepay-token.md) | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

ApplepayParam applepayParam = new ApplepayParam
{
    ApplepayToken = new ApplepayToken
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
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

