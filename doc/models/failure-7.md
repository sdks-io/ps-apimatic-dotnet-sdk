
# Failure 7

*This model accepts additional fields of type object.*

## Structure

`Failure7`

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
| `MerchantRef` | `string` | Required | - |
| `MerchantName` | `string` | Required | - |
| `Status` | `string` | Required | - |
| `StatusHistory` | [`List<StatusHistory>`](../../doc/models/status-history.md) | Required | - |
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
using System.Collections.Generic;

Failure7 failure7 = new Failure7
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
    Amount = 20,
    ErrorMsg = "errors.wallet.transfer_balance_insufficient",
    CreatedOn = 1710831768,
    MerchantRef = "65f93895c96bae142f7b1765",
    MerchantName = "test",
    Status = "ERROR",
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
            Status = "error",
            Timestamp = 1710831768,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    Currency = "BRL",
    SuccessRedirect = "https://test.com/getResponse.jsp?success=true",
    PendingRedirect = "https://test.com/getResponse.jsp?success=pending",
    FailureRedirect = "https://test.com/getResponse.jsp?success=false",
    SuccessCallback = "https://test1.com",
    FailureCallback = "https://test2.com",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

