
# Trust Score Exists

*This model accepts additional fields of type object.*

## Structure

`TrustScoreExists`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TrustScore` | `int` | Required | - |
| `Deliverable` | `string` | Required | - |
| `Proxy` | `string` | Required | - |
| `Vpn` | `string` | Required | - |
| `Tor` | `string` | Required | - |
| `ActiveVpn` | `string` | Required | - |
| `ActiveTor` | `string` | Required | - |
| `RecentAbuse` | `string` | Required | - |
| `BotStatus` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

TrustScoreExists trustScoreExists = new TrustScoreExists
{
    TrustScore = 0,
    Deliverable = "false",
    Proxy = "false",
    Vpn = "false",
    Tor = "false",
    ActiveVpn = "false",
    ActiveTor = "false",
    RecentAbuse = "false",
    BotStatus = "false",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

