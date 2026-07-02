
# Create Pay Out Request 1

*This model accepts additional fields of type object.*

## Structure

`CreatePayOutRequest1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Client` | [`Client17`](../../doc/models/client-17.md) | Required | - |
| `Purpose` | `string` | Required | - |
| `Currency` | `string` | Required | - |
| `PayoutMethod` | `string` | Required | - |
| `Amount` | `int` | Required | - |
| `SuccessCallback` | `string` | Required | - |
| `FailureCallback` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

CreatePayOutRequest1 createPayOutRequest1 = new CreatePayOutRequest1
{
    Client = new Client17
    {
        Email = "ashishm.21190@gmail.com",
        Country = "CA",
        Phone = "+14377717874",
        FullName = "Ashish Mistry",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Purpose = "Transfer Reversed",
    Currency = "CAD",
    PayoutMethod = "PAYOUT-INTERAC-REQUEST-MONEY",
    Amount = 1,
    SuccessCallback = "https://webhook.site/d7660184-d724-480c-bad0-cf0480f5518e",
    FailureCallback = "https://webhook.site/d7660184-d724-480c-bad0-cf0480f5518e",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

