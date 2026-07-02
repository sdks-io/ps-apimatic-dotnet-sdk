
# Create Pay Out Request 7

*This model accepts additional fields of type object.*

## Structure

`CreatePayOutRequest7`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Client` | [`Client17`](../../doc/models/client-17.md) | Required | - |
| `BeneficiaryDetail` | [`BeneficiaryDetail5`](../../doc/models/beneficiary-detail-5.md) | Required | - |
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

CreatePayOutRequest7 createPayOutRequest7 = new CreatePayOutRequest7
{
    Client = new Client17
    {
        Email = "yogesh@gmail.com",
        Country = "CA",
        Phone = "766225230591",
        FullName = "Test Person-uk",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    BeneficiaryDetail = new BeneficiaryDetail5
    {
        Upi = "alpha@bravo",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Purpose = "test payout",
    Currency = "INR",
    PayoutMethod = "PAYOUT-THIRDPARTY-UPI",
    Amount = 10,
    SuccessCallback = "https://success.com",
    FailureCallback = "https://failure.com",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

