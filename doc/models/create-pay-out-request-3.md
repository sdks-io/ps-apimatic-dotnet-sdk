
# Create Pay Out Request 3

*This model accepts additional fields of type object.*

## Structure

`CreatePayOutRequest3`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Client` | [`Client29`](../../doc/models/client-29.md) | Required | - |
| `Purpose` | `string` | Required | - |
| `PayoutMethod` | `string` | Required | - |
| `BrandId` | `string` | Required | - |
| `Amount` | `int` | Required | - |
| `Currency` | `string` | Required | - |
| `SuccessRedirect` | `string` | Required | - |
| `PendingRedirect` | `string` | Required | - |
| `FailureRedirect` | `string` | Required | - |
| `SuccessCallback` | `string` | Required | - |
| `FailureCallback` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

CreatePayOutRequest3 createPayOutRequest3 = new CreatePayOutRequest3
{
    Client = new Client29
    {
        Email = "test@gmail.com",
        FullName = "test test",
        Country = "BR",
        City = "Brasília",
        StateCode = "SP",
        StreetAddress = "Praça da Bíblia 1308",
        ZipCode = "57312-140",
        DateOfBirth = "1994-31-04",
        Phone = "+558262362732",
        DocumentId = " 97c1c590-554b-4449-a0f1-8da9f9756937",
        DocumentType = "evp",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Purpose = "payout to test",
    PayoutMethod = "Payout-PIX",
    BrandId = "{{merchant_brand_id}}",
    Amount = 10,
    Currency = "BRL",
    SuccessRedirect = "https://test.com/getResponse.jsp?success=true",
    PendingRedirect = "https://test.com/getResponse.jsp?success=pending",
    FailureRedirect = "https://test.com/getResponse.jsp?success=false",
    SuccessCallback = "https://test1.com",
    FailureCallback = "https://test2.com",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

