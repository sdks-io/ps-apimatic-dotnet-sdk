
# Purchases Error

*This model accepts additional fields of type object.*

## Structure

`PurchasesError`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PurchaseId` | `string` | Required | - |
| `Client` | [`Client2`](../../doc/models/client-2.md) | Required | - |
| `UpdatedOn` | `int` | Required | - |
| `Type` | `string` | Required | - |
| `ForceRecurring` | `bool` | Required | - |
| `CreatedOn` | `int` | Required | - |
| `Purchase` | [`Purchase2`](../../doc/models/purchase-2.md) | Required | - |
| `IssuerDetails` | [`IssuerDetails1`](../../doc/models/issuer-details-1.md) | Required | - |
| `TransactionData` | [`TransactionData1`](../../doc/models/transaction-data-1.md) | Required | - |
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
| `RefundAvailability` | `string` | Required | - |
| `RefundableAmount` | `int` | Required | - |
| `SuccessRedirect` | `string` | Required | - |
| `FailureRedirect` | `string` | Required | - |
| `CancelRedirect` | `string` | Required | - |
| `SuccessCallback` | `string` | Required | - |
| `Platform` | `string` | Required | - |
| `CreatedFromIp` | `string` | Required | - |
| `CheckoutUrl` | `string` | Required | - |
| `DirectPostUrl` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

PurchasesError purchasesError = new PurchasesError
{
    PurchaseId = "64bfd7c9f63e36669499e779",
    Client = new Client2
    {
        BankAccount = "",
        BankCode = "",
        Email = "example@paysecure.net",
        Phone = "",
        FullName = "",
        DateOfBirth = "",
        PersonalCode = "",
        StreetAddress = "test test",
        Country = "IN",
        City = "123",
        ZipCode = "234567",
        ShippingStreetAddress = "",
        ShippingCountry = "",
        ShippingCity = "",
        ShippingZipCode = "",
        Cc = new List<string>
        {

        },
        Bcc = new List<string>
        {

        },
        LegalName = "",
        BrandName = "",
        RegistrationNumber = "",
        TaxNumber = "",
        StateCode = "ca",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    UpdatedOn = 1690294251,
    Type = "purchase",
    ForceRecurring = false,
    CreatedOn = 1690294220,
    Purchase = new Purchase2
    {
        Currency = "USD",
        Products = new List<Product2>
        {
            new Product2
            {
                Name = "dk",
                Quantity = 1,
                Price = 100,
                Discount = 0,
                TaxPercent = "0.00",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
        },
        Total = 100,
        Language = "en",
        Notes = "",
        Debt = 0,
        TotalFormatted = 1,
        RequestClientDetails = new List<string>
        {

        },
        Timezone = "America/Edmonton",
        EmailMessage = "",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    IssuerDetails = new IssuerDetails1
    {
        Website = "",
        LegalStreetAddress = "",
        LegalCountry = "",
        LegalCity = "",
        LegalZipCode = "",
        BankAccounts = new List<BankAccount>
        {
            new BankAccount
            {
                BankAccountProp = "",
                BankCode = "",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
        },
        LegalName = "shoes",
        BrandName = "shoes",
        RegistrationNumber = "",
        TaxNumber = "",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    TransactionData = new TransactionData1
    {
        PaymentMethod = "",
        Flow = "payform",
        Extra = new Extra
        {
            ExpiryMonth = "10",
            Amount = 100,
            CardIssuer = "1-800-432-3117",
            MaskedPan = "411111XXXXXX1111",
            CardBrand = "VISA",
            CardIssuerCountry = "US",
            CardholderName = "dk",
            ExpiryYear = "23",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        Country = "",
        Attempts = new List<Attempt>
        {
            new Attempt
            {
                ClientIp = "149.86.53.48",
                Type = "execute",
                PaymentMethod = "VISA",
                Flow = "payform",
                Successful = false,
                Country = "US",
                ProcessingTime = 1690294279,
                Extra = new Extra
                {
                    ExpiryMonth = "10",
                    Amount = 100,
                    CardIssuer = "1-800-432-3117",
                    MaskedPan = "411111XXXXXX1111",
                    CardBrand = "VISA",
                    CardIssuerCountry = "US",
                    CardholderName = "dk",
                    ExpiryYear = "23",
                    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
                },
                Error = new Error
                {
                    Message = "Transaction Failed",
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
            Timestamp = 1690294220,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new StatusHistory
        {
            Status = "pending_execute",
            Timestamp = 1690294251,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new StatusHistory
        {
            Status = "error",
            Timestamp = 1690294299,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new StatusHistory
        {
            Status = "viewed",
            Timestamp = 1690294382,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ViewedOn = 1690299845,
    IsTest = false,
    BrandId = "bd69e8a5-adcf-40de-9e43-2b87cb129a5e",
    SendReceipt = false,
    IsRecurringToken = false,
    SkipCapture = false,
    ReferenceGenerated = "PS188",
    Issued = "2023-07-25",
    Due = 1690294220,
    RefundUpto = 0,
    CcDescriptor = "",
    RefundAvailability = "NONE",
    RefundableAmount = 0,
    SuccessRedirect = "https://google.com",
    FailureRedirect = "https://yahoo.com",
    CancelRedirect = "",
    SuccessCallback = "",
    Platform = "API",
    CreatedFromIp = "149.86.53.48",
    CheckoutUrl = "http://18.214.100.20/payments/64bfd7c9f63e36669499e779/",
    DirectPostUrl = "http://18.214.100.20/api/v1/p/64bfd7c9f63e36669499e779/",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

