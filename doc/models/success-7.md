
# Success 7

*This model accepts additional fields of type object.*

## Structure

`Success7`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PurchaseId` | `string` | Required | - |
| `Client` | [`Client26`](../../doc/models/client-26.md) | Required | - |
| `UpdatedOn` | `int` | Required | - |
| `Type` | `string` | Required | - |
| `PaymentMethod` | `string` | Required | - |
| `AmountUnit` | `string` | Required | - |
| `ErrorMsg` | `string` | Required | - |
| `RedirectType` | `string` | Required | - |
| `ForceRecurring` | `bool` | Required | - |
| `CreatedOn` | `int` | Required | - |
| `MerchantRef` | `string` | Required | - |
| `MerchantName` | `string` | Required | - |
| `Purchase` | [`Purchase17`](../../doc/models/purchase-17.md) | Required | - |
| `IssuerDetails` | [`IssuerDetails11`](../../doc/models/issuer-details-11.md) | Required | - |
| `TransactionData` | `object` | Required | - |
| `Status` | `string` | Required | - |
| `StatusHistory` | [`List<StatusHistory>`](../../doc/models/status-history.md) | Required | - |
| `IsTest` | `bool` | Required | - |
| `BrandId` | `string` | Required | - |
| `SendReceipt` | `bool` | Required | - |
| `IsRecurringToken` | `bool` | Required | - |
| `SkipCapture` | `bool` | Required | - |
| `ReferenceGenerated` | `string` | Required | - |
| `Issued` | `string` | Required | - |
| `Due` | `int` | Required | - |
| `RefundUpto` | `int` | Required | - |
| `CcDescriptor` | `string` | Required | - |
| `FraudScore` | `string` | Required | - |
| `TrustScore` | `string` | Required | - |
| `RefundAvailability` | `string` | Required | - |
| `RefundableAmount` | `double` | Required | - |
| `SuccessRedirect` | `string` | Required | - |
| `PendingRedirect` | `string` | Required | - |
| `FailureRedirect` | `string` | Required | - |
| `CancelRedirect` | `string` | Required | - |
| `SuccessCallback` | `string` | Required | - |
| `FailureCallback` | `string` | Required | - |
| `Platform` | `string` | Required | - |
| `CreatedFromIp` | `string` | Required | - |
| `CheckoutUrl` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

Success7 success7 = new Success7
{
    PurchaseId = "65f9368cb905381ba207b3c4",
    Client = new Client26
    {
        Email = "test@gmail.com",
        FullName = "Test test",
        TaxNumber = "39933551809",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    UpdatedOn = 1710831244,
    Type = "purchase",
    PaymentMethod = "PIX",
    AmountUnit = "MAJOR",
    ErrorMsg = "",
    RedirectType = "POST",
    ForceRecurring = false,
    CreatedOn = 1710831244,
    MerchantRef = "65f9368cb905381ba207b3c4",
    MerchantName = "test",
    Purchase = new Purchase17
    {
        Currency = "USD",
        Products = new List<Product17>
        {
            new Product17
            {
                Price = 10,
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
        },
        Total = 10,
        Language = "en",
        TotalFormatted = 1,
        Timezone = "MIT",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    IssuerDetails = new IssuerDetails11
    {
        BankAccounts = new List<BankAccount>
        {
            new BankAccount
            {
                BankAccountProp = "",
                BankCode = "",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
        },
        LegalName = "newbrand",
        BrandName = "newbrand",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    TransactionData = ApiHelper.JsonDeserialize<object>("{}"),
    Status = "CREATED",
    StatusHistory = new List<StatusHistory>
    {
        new StatusHistory
        {
            Status = "created",
            Timestamp = 1710831244,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    IsTest = false,
    BrandId = "90ed108b-6753-465d-8a21-e2cc604ff814",
    SendReceipt = false,
    IsRecurringToken = false,
    SkipCapture = false,
    ReferenceGenerated = "PS2696",
    Issued = "2024-03-19",
    Due = 1710831244,
    RefundUpto = 0,
    CcDescriptor = "",
    FraudScore = "NA",
    TrustScore = "NA",
    RefundAvailability = "NONE",
    RefundableAmount = 0,
    SuccessRedirect = "https://test.com/getResponse.jsp?success=true",
    PendingRedirect = "https://test.com/getResponse.jsp?success=pending",
    FailureRedirect = "https://test.com/getResponse.jsp?success=false",
    CancelRedirect = "",
    SuccessCallback = "https://test1.com",
    FailureCallback = "https://test2.com",
    Platform = "API",
    CreatedFromIp = "223.182.100.34",
    CheckoutUrl = "https://api.paysecure.net/payments/65f9368cb905381ba207b3c4/",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

