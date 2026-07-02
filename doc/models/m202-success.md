
# M202 Success

*This model accepts additional fields of type object.*

## Structure

`M202Success`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PurchaseId` | `string` | Required | - |
| `Client` | [`Client70`](../../doc/models/client-70.md) | Required | - |
| `UpdatedOn` | `int` | Required | - |
| `Type` | `string` | Required | - |
| `PaymentMethod` | `string` | Required | - |
| `AmountUnit` | `string` | Required | - |
| `ErrorMsg` | `string` | Required | - |
| `ErrorCode` | `string` | Required | - |
| `SavedCardUsed` | `string` | Required | - |
| `RedirectType` | `string` | Required | - |
| `ForceRecurring` | `bool` | Required | - |
| `CreatedOn` | `int` | Required | - |
| `MerchantRef` | `string` | Required | - |
| `MerchantName` | `string` | Required | - |
| `MerchantType` | `string` | Required | - |
| `Purchase` | [`Purchase1`](../../doc/models/purchase-1.md) | Required | - |
| `IssuerDetails` | [`IssuerDetails`](../../doc/models/issuer-details.md) | Required | - |
| `TransactionData` | [`TransactionData37`](../../doc/models/transaction-data-37.md) | Required | - |
| `Status` | `string` | Required | - |
| `StatusHistory` | [`List<StatusHistory>`](../../doc/models/status-history.md) | Required | - |
| `ViewedOn` | `int` | Required | - |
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
| `CheckoutUrl` | `string` | Required | - |
| `DirectPostUrl` | `string` | Required | - |
| `PayoutProcess` | `bool` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

M202Success m202Success = new M202Success
{
    PurchaseId = "6950e4e3e4a1b008c2fae5c3",
    Client = new Client70
    {
        CustomerId = "69034a5a61b460084d20c23b",
        Email = "rahul+23@paysecure.net",
        Phone = "+919634088561",
        FullName = "Rahul Agarwal",
        StreetAddress = "Vaishali Jaipur",
        Country = "NA",
        City = "jaipur",
        ZipCode = "202020",
        Cc = new List<string>
        {

        },
        Bcc = new List<string>
        {

        },
        StateCode = "RA",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    UpdatedOn = 1766909180,
    Type = "purchase",
    PaymentMethod = "MASTER,VISA,JCB,AMEX,CRYPTO-BRIDGE,FawryPay,INTERAC-E-TRANSFER,INTERAC-REQUEST-MONEY,MOBILEMONEY,NEOSURF,PAYID,PIX,SPEI,THIRDPARTY-UPI,DISCOVER,BANKTRANSFER,VIRTUAL-IBAN,UPI-COLLECT,UPI-QR,VIRTUAL-ACCOUNT,DINERS,NETBANKING,THIRDPARTY-NETBANKING,MAYA,GCASH,INTERAC-EXPRESS,QRPH",
    AmountUnit = "MAJOR",
    ErrorMsg = "This customer can not be processed !",
    ErrorCode = "NA",
    SavedCardUsed = "NO",
    RedirectType = "POST",
    ForceRecurring = false,
    CreatedOn = 1766909155,
    MerchantRef = "6950e4e3e4a1b008c2fae5c3",
    MerchantName = "rahul_test",
    MerchantType = "MERCHANT",
    Purchase = new Purchase1
    {
        Currency = "EUR",
        Products = new List<Product1>
        {
            new Product1
            {
                Name = "NA",
                Quantity = 1,
                Price = 22,
                Discount = 0,
                TaxPercent = "0.00",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
        },
        Total = 22,
        RequestAmount = 22,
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
    TransactionData = new TransactionData37
    {
        PaymentMethod = "",
        Flow = "payform",
        Extra = new Extra52
        {
            ExpiryMonth = "07",
            Amount = 22,
            CardIssuer = "CIAGROUP",
            MaskedPan = "55555555****4444",
            CardBrand = "MASTER",
            CardIssuerCountry = "BR",
            CardType = "DEBIT",
            CardholderName = "rahul",
            ExpiryYear = "30",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        Country = "",
        Attempts = new List<Attempt26>
        {
            new Attempt26
            {
                ClientIp = "183.83.53.214",
                Type = "execute",
                PaymentMethod = "MASTER",
                Flow = "payform",
                Successful = false,
                Country = "BR",
                ProcessingTime = 1766909179,
                Extra = new Extra52
                {
                    ExpiryMonth = "07",
                    Amount = 22,
                    CardIssuer = "CIAGROUP",
                    MaskedPan = "55555555****4444",
                    CardBrand = "MASTER",
                    CardIssuerCountry = "BR",
                    CardType = "DEBIT",
                    CardholderName = "rahul",
                    ExpiryYear = "30",
                    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
                },
                Error = new Error
                {
                    Message = "This customer can not be processed !",
                    Code = "no_mid_found",
                    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
                },
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Status = "ERROR",
    StatusHistory = new List<StatusHistory>
    {
        new StatusHistory
        {
            Status = "created",
            Timestamp = 1766909155,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new StatusHistory
        {
            Status = "pending_execute",
            Timestamp = 1766909179,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new StatusHistory
        {
            Status = "error",
            Timestamp = 1766909180,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new StatusHistory
        {
            Status = "viewed",
            Timestamp = 1766909186,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ViewedOn = 1766909186,
    IsTest = false,
    BrandId = "59c5ed48-caf9-464a-ba54-26e1e02bc1bc",
    SendReceipt = false,
    IsRecurringToken = false,
    SkipCapture = false,
    ReferenceGenerated = "PS334",
    Issued = "2025-12-28",
    Due = 1766909155,
    RefundUpto = 0,
    CcDescriptor = "",
    FraudScore = "0",
    TrustScore = "0",
    ExtraFee = "0",
    PaidOn = 0,
    ReceivedAmt = 0,
    TaxAmount = 0,
    Surcharge = 0,
    SurchargeType = "",
    SessionId = "6950e4ba5205280b71ac2010",
    RefundAvailability = "NONE",
    RefundableAmount = 0,
    SuccessRedirect = "https://google.com/",
    FailureRedirect = "https://google.com/",
    PendingRedirect = "https://google.com/",
    CancelRedirect = "",
    SuccessCallback = "https://your.success.callback.com",
    FailureCallback = "https://your.failure.callback.com",
    Platform = "API",
    CheckoutUrl = "https://api.choicepay.ca/payments/adb6e07f74ec6197ef764909736d478e/",
    DirectPostUrl = "https://api.choicepay.ca/api/v1/p/6950e4e3e4a1b008c2fae5c3/",
    PayoutProcess = false,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

