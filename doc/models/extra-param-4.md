
# Extra Param 4

*This model accepts additional fields of type object.*

## Structure

`ExtraParam4`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ApplepayParam` | [`ApplepayParam`](../../doc/models/applepay-param.md) | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

ExtraParam4 extraParam4 = new ExtraParam4
{
    ApplepayParam = new ApplepayParam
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
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

