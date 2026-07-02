
# Create Pay Out Request

*This model accepts additional fields of type object.*

## Structure

`CreatePayOutRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Client` | [`Client8`](../../doc/models/client-8.md) | Required | - |
| `PayoutMethod` | `string` | Required | - |
| `Purpose` | `string` | Required | - |
| `Currency` | `string` | Required | - |
| `Amount` | `double` | Required | - |
| `SuccessRedirect` | `string` | Required | - |
| `FailureRedirect` | `string` | Required | - |
| `PendingRedirect` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

CreatePayOutRequest createPayOutRequest = new CreatePayOutRequest
{
    Client = new Client8
    {
        Email = "gouridausa+2@gmail.com",
        StreetAddress = "test test",
        City = "123",
        FullName = "Pay secure",
        ZipCode = "234567",
        Country = "CA",
        StateCode = "CT",
        Phone = "1111111111",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    PayoutMethod = "PAYOUT-INTERAC-ETRANSFER",
    Purpose = "entertainment",
    Currency = "CAD",
    Amount = 18,
    SuccessRedirect = "https://success.com",
    FailureRedirect = "https://failure.com",
    PendingRedirect = "https://pending.com",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

