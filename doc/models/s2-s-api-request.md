
# S2 S Api Request

*This model accepts additional fields of type object.*

## Structure

`S2SApiRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CardholderName` | `string` | Required | - |
| `CardNumber` | `string` | Required | - |
| `Expires` | `string` | Required | - |
| `Cvc` | `string` | Required | - |
| `RememberCard` | `string` | Required | - |
| `RemoteIp` | `string` | Required | - |
| `UserAgent` | `string` | Required | - |
| `AcceptHeader` | `string` | Required | - |
| `Language` | `string` | Required | - |
| `JavaEnabled` | `bool` | Required | - |
| `JavascriptEnabled` | `bool` | Required | - |
| `ColorDepth` | `int` | Required | - |
| `UtcOffset` | `int` | Required | - |
| `ScreenWidth` | `int` | Required | - |
| `ScreenHeight` | `int` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

S2SApiRequest s2SApiRequest = new S2SApiRequest
{
    CardholderName = "dk",
    CardNumber = "4111111111111111",
    Expires = "10/23",
    Cvc = "345",
    RememberCard = "on",
    RemoteIp = "157.38.242.7",
    UserAgent = "Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/51.0.2704.103 Safari/537.36",
    AcceptHeader = "text/html",
    Language = "en-US",
    JavaEnabled = false,
    JavascriptEnabled = true,
    ColorDepth = 24,
    UtcOffset = 0,
    ScreenWidth = 1920,
    ScreenHeight = 1080,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

