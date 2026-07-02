
# Success 47

*This model accepts additional fields of type object.*

## Structure

`Success47`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PurchaseId` | `string` | Required | - |
| `Client` | [`Client52`](../../doc/models/client-52.md) | Required | - |
| `UpdatedOn` | `int` | Required | - |
| `Type` | `string` | Required | - |
| `PaymentMethod` | `string` | Required | - |
| `AmountUnit` | `string` | Required | - |
| `ErrorMsg` | `string` | Required | - |
| `ErrorCode` | `string` | Required | - |
| `ForceRecurring` | `bool` | Required | - |
| `CreatedOn` | `int` | Required | - |
| `MerchantRef` | `string` | Required | - |
| `Purchase` | [`Purchase1`](../../doc/models/purchase-1.md) | Required | - |
| `IssuerDetails` | [`IssuerDetails`](../../doc/models/issuer-details.md) | Required | - |
| `TransactionData` | [`TransactionData`](../../doc/models/transaction-data.md) | Required | - |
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
| `ExtraFee` | `string` | Required | - |
| `PaidOn` | `int` | Required | - |
| `ReceivedAmt` | `double` | Required | - |
| `TaxAmount` | `double` | Required | - |
| `Surcharge` | `double` | Required | - |
| `SurchargeType` | `string` | Required | - |
| `SessionId` | `string` | Required | - |
| `RefundAvailability` | `string` | Required | - |
| `RefundableAmount` | `double` | Required | - |
| `SuccessRedirect` | `string` | Required | - |
| `FailureRedirect` | `string` | Required | - |
| `PendingRedirect` | `string` | Required | - |
| `CancelRedirect` | `string` | Required | - |
| `SuccessCallback` | `string` | Required | - |
| `FailureCallback` | `string` | Required | - |
| `Platform` | `string` | Required | - |
| `CreatedFromIp` | `string` | Required | - |
| `CheckoutUrl` | `string` | Required | - |
| `DirectPostUrl` | `string` | Required | - |
| `PayoutProcess` | `bool` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

Success47 success47 = new Success47
{
    PurchaseId = "69b32e42250ac73495aefd50",
    Client = new Client52
    {
        CustomerId = "NA",
        Email = "himanshu1@paysecure.net",
        FullName = "OpHM",
        DateOfBirth = "1800-01-01",
        StreetAddress = "SB-124",
        Country = "BR",
        City = "DLJPR",
        ZipCode = "110001",
        Cc = new List<string>
        {

        },
        Bcc = new List<string>
        {

        },
        StateCode = "DL",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    UpdatedOn = 1773350466,
    Type = "purchase",
    PaymentMethod = "MASTER",
    AmountUnit = "MAJOR",
    ErrorMsg = "",
    ErrorCode = "NA",
    ForceRecurring = false,
    CreatedOn = 1773350466,
    MerchantRef = "69b32e42250ac73495aefd50",
    Purchase = new Purchase1
    {
        Currency = "USD",
        Products = new List<Product1>
        {
            new Product1
            {
                Name = "e-commerce",
                Quantity = 1,
                Price = 10,
                Discount = 0,
                TaxPercent = "0.00",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
        },
        Total = 10,
        RequestAmount = 10,
        Language = "en",
        Notes = "",
        Debt = 0,
        TotalFormatted = 1,
        TaxAmount = 0,
        TaxPercent = 0,
        RequestClientDetails = new List<string>
        {

        },
        EmailMessage = "",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    IssuerDetails = new IssuerDetails
    {
        Website = "",
        LegalStreetAddress = "",
        LegalCountry = "",
        LegalCity = "",
        LegalZipCode = "",
        BankAccounts = new List<object>
        {
            ApiHelper.JsonDeserialize<object>("{}"),
        },
        LegalName = "brand",
        BrandName = "brand",
        RegistrationNumber = "",
        TaxNumber = "",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    TransactionData = new TransactionData
    {
        PaymentMethod = "",
        Flow = "payform",
        Extra = ApiHelper.JsonDeserialize<object>("{}"),
        Country = "",
        Attempts = new List<string>
        {

        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Status = "CREATED",
    StatusHistory = new List<StatusHistory>
    {
        new StatusHistory
        {
            Status = "created",
            Timestamp = 1773350466,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    IsTest = false,
    BrandId = "5949f2ac-b5a3-4ee4-b585-ad4cf9a6db18",
    SendReceipt = false,
    IsRecurringToken = false,
    SkipCapture = false,
    ReferenceGenerated = "PS1060",
    Issued = "2026-03-12",
    Due = 1773350466,
    RefundUpto = 0,
    CcDescriptor = "",
    FraudScore = "NA",
    TrustScore = "NA",
    ExtraFee = "0",
    PaidOn = 0,
    ReceivedAmt = 0,
    TaxAmount = 0,
    Surcharge = 0,
    SurchargeType = "",
    SessionId = "",
    RefundAvailability = "NONE",
    RefundableAmount = 0,
    SuccessRedirect = "https://google.com/",
    FailureRedirect = "https://facebook.com/",
    PendingRedirect = "https://paysecure.net",
    CancelRedirect = "",
    SuccessCallback = "https://your.success.callback.com",
    FailureCallback = "https://your.failure.callback.com",
    Platform = "API",
    CreatedFromIp = "110.235.229.171",
    CheckoutUrl = "https://api.choicepay.ca/payments/1b73d31d178113798afa0157c8805ef0/",
    DirectPostUrl = "https://api.choicepay.ca/api/v1/p/69b32e42250ac73495aefd50/",
    PayoutProcess = false,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

