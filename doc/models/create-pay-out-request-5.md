
# Create Pay Out Request 5

*This model accepts additional fields of type object.*

## Structure

`CreatePayOutRequest5`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Client` | [`Client13`](../../doc/models/client-13.md) | Required | - |
| `PayoutMethod` | `string` | Required | - |
| `Amount` | `int` | Required | - |
| `Currency` | `string` | Required | - |
| `Purpose` | `string` | Required | - |
| `SuccessCallback` | `string` | Required | - |
| `FailureCallback` | `string` | Required | - |
| `ExtraParam` | [`ExtraParam13`](../../doc/models/extra-param-13.md) | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

CreatePayOutRequest5 createPayOutRequest5 = new CreatePayOutRequest5
{
    Client = new Client13
    {
        CustomerId = "684fe5700eb6476b179037aa",
        Email = "customer141@email.uk",
        Phone = "1234567890",
        FullName = "Test Person-uk",
        Country = "SG",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    PayoutMethod = "Payout-virtual-cards",
    Amount = 10,
    Currency = "USD",
    Purpose = "payout to test",
    SuccessCallback = "https://success.com",
    FailureCallback = "https://failure.com",
    ExtraParam = new ExtraParam13
    {
        ProductType = "WELFARE",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

