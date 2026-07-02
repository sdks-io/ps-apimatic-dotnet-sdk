
# Success 8

*This model accepts additional fields of type object.*

## Structure

`Success8`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PayoutId` | `string` | Required | - |
| `Client` | [`Client29`](../../doc/models/client-29.md) | Required | - |
| `UpdatedOn` | `int` | Required | - |
| `PayoutMethod` | `string` | Required | - |
| `AmountUnit` | `string` | Required | - |
| `Amount` | `double` | Required | - |
| `ErrorMsg` | `string` | Required | - |
| `CreatedOn` | `int` | Required | - |
| `MerchantName` | `string` | Required | - |
| `Status` | `string` | Required | - |
| `StatusHistory` | [`List<StatusHistory>`](../../doc/models/status-history.md) | Required | - |
| `Currency` | `string` | Required | - |
| `Purpose` | `string` | Required | - |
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
using System.Collections.Generic;

Success8 success8 = new Success8
{
    PayoutId = "65f93895c96bae142f7b1765",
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
    UpdatedOn = 1710831765,
    PayoutMethod = "Payout-PIX",
    AmountUnit = "MAJOR",
    Amount = 10,
    ErrorMsg = "",
    CreatedOn = 1710831768,
    MerchantName = "test",
    Status = "PAID",
    StatusHistory = new List<StatusHistory>
    {
        new StatusHistory
        {
            Status = "created",
            Timestamp = 1710831765,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new StatusHistory
        {
            Status = "paid",
            Timestamp = 1710831768,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    Currency = "BRL",
    Purpose = "payout to test",
    SuccessRedirect = "https://test.com/getResponse.jsp?success=true",
    PendingRedirect = "https://test.com/getResponse.jsp?success=pending",
    FailureRedirect = "https://test.com/getResponse.jsp?success=false",
    SuccessCallback = "https://test1.com",
    FailureCallback = "https://test2.com",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

