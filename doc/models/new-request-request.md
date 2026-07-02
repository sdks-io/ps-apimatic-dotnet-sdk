
# New Request Request

*This model accepts additional fields of type object.*

## Structure

`NewRequestRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Client` | [`Client17`](../../doc/models/client-17.md) | Required | - |
| `Purpose` | `string` | Required | - |
| `Currency` | `string` | Required | - |
| `PayoutMethod` | `string` | Required | - |
| `Amount` | `int` | Required | - |
| `ExtraParam` | [`ExtraParam7`](../../doc/models/extra-param-7.md) | Required | - |
| `SuccessCallback` | `string` | Required | - |
| `FailureCallback` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

NewRequestRequest newRequestRequest = new NewRequestRequest
{
    Client = new Client17
    {
        Email = "ashishm.21190@gmail.com",
        Country = "CA",
        Phone = "7665230591",
        FullName = "Test Person-uk",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Purpose = "testing payout",
    Currency = "AUD",
    PayoutMethod = "PAYOUT-PAYID",
    Amount = 50,
    ExtraParam = new ExtraParam7
    {
        PayId = "KeU6r2egQmQZeqUfkPYC7HSU1EDrn2GYyU",
        BankName = "test bank name",
        AccountName = "arun",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    SuccessCallback = "<https://success.com>",
    FailureCallback = "<https://failure.com>",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

