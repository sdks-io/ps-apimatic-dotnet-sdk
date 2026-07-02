
# Create Pay Out Request 4

*This model accepts additional fields of type object.*

## Structure

`CreatePayOutRequest4`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Client` | [`Client37`](../../doc/models/client-37.md) | Required | - |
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

CreatePayOutRequest4 createPayOutRequest4 = new CreatePayOutRequest4
{
    Client = new Client37
    {
        Email = "test@gmail.com",
        Country = "EG",
        Phone = "9586445444",
        FullName = "Test Person-uk",
        DocumentId = "29206260104051",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Purpose = "test payout",
    Currency = "EGP",
    PayoutMethod = "Payout-fawrypay",
    Amount = 20,
    SuccessCallback = "https://success.com",
    FailureCallback = "https://failure.com",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

