
# Success 13

*This model accepts additional fields of type object.*

## Structure

`Success13`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PurchaseId` | `string` | Required | - |
| `Client` | [`Client4`](../../doc/models/client-4.md) | Required | - |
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
| `TotalRefunded` | `double` | Required | - |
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
| `PayoutProcess` | `bool` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

Success13 success13 = new Success13
{
    PurchaseId = "69ec68f9f76f0f58bd700058",
    Client = new Client4
    {
        CustomerId = "NA",
        Email = "agarapex@gmail.com",
        Phone = "243995980380",
        FullName = "Rahul Agarwal",
        DateOfBirth = "1994-31-04",
        StreetAddress = "10 New Burlington StreetApt. 214",
        Country = "CD",
        City = "Jaipur",
        ZipCode = "W1S 3BE",
        Cc = new List<string>
        {

        },
        Bcc = new List<string>
        {

        },
        StateCode = "RJ",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    UpdatedOn = 1777101049,
    Type = "purchase",
    PaymentMethod = "MOBILEMONEY",
    AmountUnit = "MAJOR",
    ErrorMsg = "",
    ErrorCode = "NA",
    ForceRecurring = false,
    CreatedOn = 1777101049,
    MerchantRef = "69ec68f9f76f0f58bd700058",
    Purchase = new Purchase1
    {
        Currency = "CDF",
        Products = new List<Product1>
        {
            new Product1
            {
                Name = "gaming cards",
                Quantity = 1,
                Price = 1000,
                Discount = 0,
                TaxPercent = "0.00",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
        },
        Total = 1000,
        RequestAmount = 1000,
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
        LegalName = "Testing",
        BrandName = "Testing",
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
            Timestamp = 1777101049,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    IsTest = false,
    BrandId = "59c5ed48-caf9-464a-ba54-26e1e02bc1bc",
    SendReceipt = false,
    IsRecurringToken = false,
    SkipCapture = false,
    ReferenceGenerated = "PS1711",
    Issued = "2026-04-25",
    Due = 1777101049,
    RefundUpto = 0,
    CcDescriptor = "",
    FraudScore = "NA",
    TrustScore = "NA",
    ExtraFee = "0",
    TotalRefunded = 0,
    PaidOn = 0,
    ReceivedAmt = 0,
    TaxAmount = 0,
    Surcharge = 0,
    SurchargeType = "",
    SessionId = "",
    RefundAvailability = "NONE",
    RefundableAmount = 0,
    SuccessRedirect = "https://google.com/",
    FailureRedirect = "https://paysecure.net",
    PendingRedirect = "https://facebook.com",
    CancelRedirect = "",
    SuccessCallback = "https://staging.paysecure.net/merchant",
    FailureCallback = "https://staging.paysecure.net/merchant",
    Platform = "API",
    CreatedFromIp = "2406:b400:75:584c:8889:bfe5:9552:8720",
    CheckoutUrl = "https://api.choicepay.ca/payments/5f95c39387eefc684560013794f41455/",
    PayoutProcess = false,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

