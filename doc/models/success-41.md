
# Success 41

*This model accepts additional fields of type object.*

## Structure

`Success41`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PurchaseId` | `string` | Required | - |
| `Client` | [`Client104`](../../doc/models/client-104.md) | Required | - |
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
| `TransactionData` | [`TransactionData41`](../../doc/models/transaction-data-41.md) | Required | - |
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
| `CreatedFromIp` | `string` | Required | - |
| `CheckoutUrl` | `string` | Required | - |
| `DirectPostUrl` | `string` | Required | - |
| `PayoutProcess` | `bool` | Required | - |
| `PaymentType` | `string` | Required | - |
| `MandateId` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

Success41 success41 = new Success41
{
    PurchaseId = "6973ad04fa54ee2cf14f438c",
    Client = new Client104
    {
        CustomerId = "NA",
        Email = "sl68792.bravo@bravapay.com",
        Phone = "0557719399",
        FullName = "Test user",
        DateOfBirth = "2004-07-12",
        StreetAddress = "10 New Burlington StreetApt. 214",
        Country = "CA",
        City = "London",
        ZipCode = "W1S 3BE",
        Cc = new List<string>
        {

        },
        Bcc = new List<string>
        {

        },
        TaxNumber = "+447755564318",
        BankAccountNumber = "1345789678",
        StateCode = "QLD",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    UpdatedOn = 1769188614,
    Type = "purchase",
    PaymentMethod = "VISA",
    AmountUnit = "MAJOR",
    ErrorMsg = "ERROR_PARSING_GROUP_ID",
    ErrorCode = "NA",
    ForceRecurring = false,
    CreatedOn = 1769188612,
    MerchantRef = "6973ad04fa54ee2cf14f438c",
    Purchase = new Purchase1
    {
        Currency = "USD",
        Products = new List<Product1>
        {
            new Product1
            {
                Name = "gaming cards",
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
        LegalName = "zenith",
        BrandName = "zenith",
        RegistrationNumber = "",
        TaxNumber = "",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    TransactionData = new TransactionData41
    {
        PaymentMethod = "",
        Flow = "payform",
        Extra = new Extra52
        {
            ExpiryMonth = "01",
            Amount = 10,
            CardIssuer = "VISION BANK",
            MaskedPan = "42222222*2222",
            CardBrand = "VISA",
            CardIssuerCountry = "SA",
            CardType = "DEBIT",
            CardholderName = "fgjhknms",
            ExpiryYear = "29",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        Country = "",
        Attempts = new List<Attempt28>
        {
            new Attempt28
            {
                ClientIp = "49.36.232.107",
                Type = "execute",
                PaymentMethod = "VISA",
                Flow = "payform",
                Successful = false,
                Country = "VISA",
                ProcessingTime = 1769188612,
                Extra = new Extra57
                {
                    Amount = 10,
                    MaskedPan = "VISA",
                    CardBrand = "VISA",
                    CardIssuerCountry = "VISA",
                    CardholderName = "Test user",
                    ExpiryMonth = "expiry_month6",
                    CardIssuer = "card_issuer2",
                    CardType = "card_type8",
                    ExpiryYear = "expiry_year4",
                    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
                },
                Error = new Error
                {
                    Message = "This customer can not be processed !",
                    Code = "transaction_error",
                    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
                },
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            new Attempt28
            {
                ClientIp = "",
                Type = "execute",
                PaymentMethod = "VISA",
                Flow = "payform",
                Successful = false,
                Country = "SA",
                ProcessingTime = 1769188613,
                Extra = new Extra57
                {
                    Amount = 10,
                    MaskedPan = "42222222*2222",
                    CardBrand = "VISA",
                    CardIssuerCountry = "SA",
                    CardholderName = "fgjhknms",
                    ExpiryMonth = "01",
                    CardIssuer = "VISION BANK",
                    CardType = "DEBIT",
                    ExpiryYear = "29",
                    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
                },
                Error = new Error
                {
                    Message = "ERROR_PARSING_GROUP_ID",
                    Code = "transaction_error",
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
            Timestamp = 1769188612,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new StatusHistory
        {
            Status = "pending_execute",
            Timestamp = 1769188612,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new StatusHistory
        {
            Status = "error",
            Timestamp = 1769188613,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new StatusHistory
        {
            Status = "pending_execute",
            Timestamp = 1769188613,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new StatusHistory
        {
            Status = "error",
            Timestamp = 1769188614,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new StatusHistory
        {
            Status = "viewed",
            Timestamp = 1770016552,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ViewedOn = 1770016552,
    IsTest = false,
    BrandId = "555c458b-e737-4905-adb2-2451d37cbb6e",
    SendReceipt = false,
    IsRecurringToken = false,
    SkipCapture = false,
    ReferenceGenerated = "PS1841",
    Issued = "2026-01-23",
    Due = 1769188612,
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
    SuccessRedirect = "https://staging.paysecure.net/getResponse.jsp?issucces=true",
    FailureRedirect = "https://staging.paysecure.net/getResponse.jsp?issucces=false",
    PendingRedirect = "https://staging.paysecure.net/getResponse.jsp?issucces=pending ",
    CancelRedirect = "",
    SuccessCallback = "https://www.google.com/",
    FailureCallback = "https://staging.paysecure.net/merchant",
    Platform = "API",
    CreatedFromIp = "49.36.232.107",
    CheckoutUrl = "https://test4.paymentsclub.net/payments/a28ed9974a22a4cbd5f2f49cc26cc334/",
    DirectPostUrl = "https://test4.paymentsclub.net/api/v1/p/6973ad04fa54ee2cf14f438c/",
    PayoutProcess = false,
    PaymentType = "internal recurring",
    MandateId = "696bc39a7bc779fac5201357",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

