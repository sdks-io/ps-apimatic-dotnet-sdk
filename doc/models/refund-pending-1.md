
# Refund Pending 1

*This model accepts additional fields of type object.*

## Structure

`RefundPending1`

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
| `Payment` | [`Payment`](../../doc/models/payment.md) | Required | - |
| `IssuerDetails` | [`IssuerDetails1`](../../doc/models/issuer-details-1.md) | Required | - |
| `TransactionData` | [`TransactionData3`](../../doc/models/transaction-data-3.md) | Required | - |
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

RefundPending1 refundPending1 = new RefundPending1
{
    PurchaseId = "64bfdb7df63e36669499e82f",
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
    UpdatedOn = 1690302819,
    Type = "purchase",
    ForceRecurring = false,
    CreatedOn = 1690295168,
    Purchase = new Purchase2
    {
        Currency = "USD",
        Products = new List<Product2>
        {
            new Product2
            {
                Name = "dk",
                Quantity = 1,
                Price = 9,
                Discount = 0,
                TaxPercent = "0.00",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
        },
        Total = 9,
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
    Payment = new Payment
    {
        IsOutgoing = false,
        PaymentType = "PURCHASE",
        Amount = 9,
        Currency = "USD",
        NetAmount = 9,
        FeeAmount = 10.2591,
        PendingAmount = 0,
        PendingUnfreezeOn = "pending_unfreeze_on2",
        Description = "",
        PaidOn = 1690295205,
        RemotePaidOn = 1690295205,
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
    TransactionData = new TransactionData3
    {
        PaymentMethod = "",
        Flow = "payform",
        Extra = new Extra
        {
            ExpiryMonth = "10",
            Amount = 9,
            CardIssuer = "1-800-432-3117",
            MaskedPan = "411111XXXXXX1111",
            CardBrand = "VISA",
            CardIssuerCountry = "US",
            CardholderName = "dk",
            ExpiryYear = "23",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        Country = "",
        Attempts = new List<Attempt2>
        {
            new Attempt2
            {
                ClientIp = "149.86.53.48",
                Type = "execute",
                Successful = true,
                ProcessingTime = 1690295205,
                Extra = new Extra5
                {
                    Amount = 9,
                    ExpiryMonth = "10",
                    CardIssuer = "1-800-432-3117",
                    MaskedPan = "411111XXXXXX1111",
                    CardBrand = "VISA",
                    CardIssuerCountry = "US",
                    CardholderName = "dk",
                    ExpiryYear = "23",
                    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
                },
                PaymentMethod = "VISA",
                Flow = "payform",
                Country = "US",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            new Attempt2
            {
                ClientIp = "149.86.53.48",
                Type = "refund",
                Successful = true,
                ProcessingTime = 1690302819,
                Extra = new Extra5
                {
                    Amount = 9,
                    ExpiryMonth = "expiry_month6",
                    CardIssuer = "card_issuer2",
                    MaskedPan = "masked_pan8",
                    CardBrand = "card_brand0",
                    CardIssuerCountry = "card_issuer_country4",
                    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
                },
                PaymentMethod = "payment_method6",
                Flow = "flow8",
                Country = "country0",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Status = "REFUND_IN_PROCESS",
    StatusHistory = new List<StatusHistory>
    {
        new StatusHistory
        {
            Status = "created",
            Timestamp = 1690295168,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new StatusHistory
        {
            Status = "pending_execute",
            Timestamp = 1690295193,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new StatusHistory
        {
            Status = "payment_in_process",
            Timestamp = 1690295205,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new StatusHistory
        {
            Status = "paid",
            Timestamp = 1690296521,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new StatusHistory
        {
            Status = "viewed",
            Timestamp = 1690299929,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new StatusHistory
        {
            Status = "refund_in_process",
            Timestamp = 1690302819,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ViewedOn = 1690299929,
    IsTest = false,
    BrandId = "bd69e8a5-adcf-40de-9e43-2b87cb129a5e",
    SendReceipt = false,
    IsRecurringToken = false,
    SkipCapture = false,
    ReferenceGenerated = "PS192",
    Issued = "2023-07-25",
    Due = 1690295168,
    RefundUpto = 1705843623,
    CcDescriptor = "test-cardeye",
    RefundAvailability = "NONE",
    RefundableAmount = 0,
    SuccessRedirect = "https://google.com",
    FailureRedirect = "https://yahoo.com",
    CancelRedirect = "",
    SuccessCallback = "",
    Platform = "API",
    CreatedFromIp = "149.86.53.48",
    CheckoutUrl = "http://18.214.100.20/payments/64bfdb7df63e36669499e82f/",
    DirectPostUrl = "http://18.214.100.20/api/v1/p/64bfdb7df63e36669499e82f/",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

