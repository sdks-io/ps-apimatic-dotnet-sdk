
# Open Banking Eu Uk

*This model accepts additional fields of type object.*

## Structure

`OpenBankingEuUk`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PurchaseId` | `string` | Required | - |
| `Client` | [`Client88`](../../doc/models/client-88.md) | Required | - |
| `UpdatedOn` | `int` | Required | - |
| `Type` | `string` | Required | - |
| `PaymentMethod` | `string` | Required | - |
| `AmountUnit` | `string` | Required | - |
| `ErrorMsg` | `string` | Required | - |
| `ErrorCode` | `string` | Required | - |
| `RedirectType` | `string` | Required | - |
| `ForceRecurring` | `bool` | Required | - |
| `CreatedOn` | `int` | Required | - |
| `MerchantRef` | `string` | Required | - |
| `MerchantName` | `string` | Required | - |
| `Purchase` | [`Purchase56`](../../doc/models/purchase-56.md) | Required | - |
| `Payment` | [`Payment3`](../../doc/models/payment-3.md) | Required | - |
| `IssuerDetails` | [`IssuerDetails`](../../doc/models/issuer-details.md) | Required | - |
| `TransactionData` | [`TransactionData6`](../../doc/models/transaction-data-6.md) | Required | - |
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
| `PaidOn` | `int` | Required | - |
| `TaxAmount` | `double` | Required | - |
| `Surcharge` | `double` | Required | - |
| `SurchargeType` | `string` | Required | - |
| `SessionId` | `string` | Required | - |
| `RefundAvailability` | `string` | Required | - |
| `RefundableAmount` | `double` | Required | - |
| `SuccessRedirect` | `string` | Required | - |
| `PendingRedirect` | `string` | Required | - |
| `FailureRedirect` | `string` | Required | - |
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

OpenBankingEuUk openBankingEuUk = new OpenBankingEuUk
{
    PurchaseId = "68c3a4a031ee334ef2c02b2a",
    Client = new Client88
    {
        CustomerId = "NA",
        Email = "alpha7.bravo@bravapay.com",
        DateOfBirth = "2004-04-31",
        StreetAddress = "10 New Burlington StreetApt. 214",
        Country = "GB",
        City = "London",
        ZipCode = "SW1A0AA",
        FullName = "shiba sharma",
        Phone = "+447755564318",
        Gender = "male",
        StateCode = "LND",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    UpdatedOn = 1757652134,
    Type = "purchase",
    PaymentMethod = "OPEN-BANKING",
    AmountUnit = "MAJOR",
    ErrorMsg = "",
    ErrorCode = "NA",
    RedirectType = "POST",
    ForceRecurring = false,
    CreatedOn = 1757652128,
    MerchantRef = "68c3a4a031ee334ef2c02b2a",
    MerchantName = "merchantName",
    Purchase = new Purchase56
    {
        Currency = "GBP",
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
            new Product1
            {
                Name = "retail",
                Quantity = 1,
                Price = 11,
                Discount = 0,
                TaxPercent = "0.00",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
        },
        Total = 21,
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
    Payment = new Payment3
    {
        IsOutgoing = false,
        PaymentType = "PURCHASE",
        Amount = 21,
        Currency = "INR",
        NetAmount = 21,
        FeeAmount = 0,
        PendingAmount = 0,
        PendingUnfreezeOn = "pending_unfreeze_on2",
        Description = "",
        PaidOn = 1757652129,
        RemotePaidOn = 1757652129,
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
    TransactionData = new TransactionData6
    {
        PaymentMethod = "",
        Flow = "payform",
        Extra = new Extra8
        {
            Amount = 100,
            MaskedPan = "OPEN-BANKING",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        Country = "",
        Attempts = new List<Attempt4>
        {
            new Attempt4
            {
                ClientIp = "183.83.55.235, 162.158.91.128, 18.68.47.183",
                Type = "execute",
                PaymentMethod = "OPEN-BANKING",
                Flow = "payform",
                Successful = true,
                Country = "OPEN-BANKING",
                ProcessingTime = 1757652129,
                Extra = new Extra8
                {
                    Amount = 100,
                    MaskedPan = "OPEN-BANKING",
                    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
                },
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Status = "PAYMENT_IN_PROCESS",
    StatusHistory = new List<StatusHistory>
    {
        new StatusHistory
        {
            Status = "created",
            Timestamp = 1757652128,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new StatusHistory
        {
            Status = "pending_execute",
            Timestamp = 1757652129,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new StatusHistory
        {
            Status = "payment_in_process",
            Timestamp = 1757652134,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    IsTest = false,
    BrandId = "59c5ed48-caf9-464a-ba54-26e1e02bc1bc",
    SendReceipt = false,
    IsRecurringToken = false,
    SkipCapture = false,
    ReferenceGenerated = "PS93",
    Issued = "2025-09-12",
    Due = 1757652128,
    RefundUpto = 0,
    CcDescriptor = "",
    FraudScore = "0",
    TrustScore = "0",
    PaidOn = 0,
    TaxAmount = 0,
    Surcharge = 0,
    SurchargeType = "",
    SessionId = "",
    RefundAvailability = "NONE",
    RefundableAmount = 0,
    SuccessRedirect = "https://your.success.redirect.com",
    PendingRedirect = "https://your.pending.redirect.com",
    FailureRedirect = "https://your.failure.redirect.com",
    SuccessCallback = "https://your.success.callback.com",
    FailureCallback = "https://your.failure.callback.com",
    Platform = "API",
    CreatedFromIp = "183.83.55.235, 162.158.91.128, 18.68.47.183",
    CheckoutUrl = "https://api.choicepay.ca/payments/63cddfa1a4948aba8e8ee9f319e3428f/",
    PayoutProcess = false,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

