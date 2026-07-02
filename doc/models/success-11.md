
# Success 11

*This model accepts additional fields of type object.*

## Structure

`Success11`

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
| `RedirectType` | `string` | Required | - |
| `ForceRecurring` | `bool` | Required | - |
| `CreatedOn` | `int` | Required | - |
| `ExtraParam` | `object` | Required | - |
| `MerchantRef` | `string` | Required | - |
| `MerchantName` | `string` | Required | - |
| `Purchase` | [`Purchase26`](../../doc/models/purchase-26.md) | Required | - |
| `Payment` | [`Payment4`](../../doc/models/payment-4.md) | Required | - |
| `IssuerDetails` | [`IssuerDetails`](../../doc/models/issuer-details.md) | Required | - |
| `TransactionData` | [`TransactionData7`](../../doc/models/transaction-data-7.md) | Required | - |
| `Status` | `string` | Required | - |
| `StatusHistory` | [`List<StatusHistory>`](../../doc/models/status-history.md) | Required | - |
| `IsTest` | `bool` | Required | - |
| `BrandId` | `string` | Required | - |
| `IsRecurringToken` | `bool` | Required | - |
| `ReferenceGenerated` | `string` | Required | - |
| `Issued` | `string` | Required | - |
| `Due` | `int` | Required | - |
| `RefundUpto` | `int` | Required | - |
| `CcDescriptor` | `string` | Required | - |
| `FraudScore` | `string` | Required | - |
| `TrustScore` | `string` | Required | - |
| `PayInDetails` | [`PayInDetails7`](../../doc/models/pay-in-details-7.md) | Required | - |
| `PaidOn` | `int` | Required | - |
| `RefundAvailability` | `string` | Required | - |
| `RefundableAmount` | `int` | Required | - |
| `SuccessRedirect` | `string` | Required | - |
| `FailureRedirect` | `string` | Required | - |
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

Success11 success11 = new Success11
{
    PurchaseId = "683d768a22ae19559d740836",
    Client = new Client4
    {
        CustomerId = "NA",
        Email = "ashishm.21190@gmail.com",
        Phone = "9999999999",
        FullName = "Test test",
        DateOfBirth = "1970-07-10",
        StreetAddress = "test test",
        Country = "MX",
        City = "123",
        ZipCode = "234567",
        Cc = new List<string>
        {

        },
        Bcc = new List<string>
        {

        },
        StateCode = "ca",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    UpdatedOn = 1748858506,
    Type = "purchase",
    PaymentMethod = "SPEI",
    AmountUnit = "MAJOR",
    ErrorMsg = "",
    RedirectType = "GET",
    ForceRecurring = false,
    CreatedOn = 1748858506,
    ExtraParam = ApiHelper.JsonDeserialize<object>("{}"),
    MerchantRef = "683d768a22ae19559d740836",
    MerchantName = "arunsinghal",
    Purchase = new Purchase26
    {
        Currency = "MXN",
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
        ExpireInMin = "4320",
        TaxAmount = 0,
        TaxPercent = 0,
        RequestClientDetails = new List<string>
        {

        },
        EmailMessage = "",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Payment = new Payment4
    {
        IsOutgoing = false,
        PaymentType = "PURCHASE",
        Amount = 100,
        Currency = "MXN",
        NetAmount = 100,
        FeeAmount = 0,
        PendingAmount = 0,
        PendingUnfreezeOn = "pending_unfreeze_on2",
        Description = "",
        PaidOn = 1748858506,
        RemotePaidOn = 1748858506,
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
        LegalName = "test6",
        BrandName = "test6",
        RegistrationNumber = "",
        TaxNumber = "",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    TransactionData = new TransactionData7
    {
        PaymentMethod = "",
        Flow = "payform",
        Extra = new Extra10
        {
            Amount = 100,
            MaskedPan = "SPEI",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        Country = "",
        Attempts = new List<Attempt5>
        {
            new Attempt5
            {
                ClientIp = "103.59.75.242, 162.158.22.197, 130.176.183.5",
                Type = "execute",
                PaymentMethod = "SPEI",
                Flow = "payform",
                Successful = true,
                Country = "SPEI",
                ProcessingTime = 1748858506,
                Extra = new Extra10
                {
                    Amount = 100,
                    MaskedPan = "SPEI",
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
            Timestamp = 1748858506,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new StatusHistory
        {
            Status = "pending_execute",
            Timestamp = 1748858506,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new StatusHistory
        {
            Status = "payment_in_process",
            Timestamp = 1748858506,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    IsTest = false,
    BrandId = "{{your_brand_id}}",
    IsRecurringToken = false,
    ReferenceGenerated = "PS786",
    Issued = "2025-06-02",
    Due = 1748858506,
    RefundUpto = 1749891706,
    CcDescriptor = "",
    FraudScore = "0",
    TrustScore = "2",
    PayInDetails = new PayInDetails7
    {
        Clabe = "710969000049618169",
        Beneficiary = "CHOICEPAY LTD.",
        Amount = "100.00",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    PaidOn = 0,
    RefundAvailability = "NONE",
    RefundableAmount = 100,
    SuccessRedirect = "https://your.success.redirect.com",
    FailureRedirect = "https://your.failure.redirect.com",
    CancelRedirect = "",
    SuccessCallback = "https://your.success.callback.com",
    FailureCallback = "https://your.failure.callback.com",
    Platform = "API",
    CreatedFromIp = "103.59.75.242, 162.158.22.197, 130.176.183.5",
    CheckoutUrl = "https://api.choicepay.ca/payments/683d768a22ae19559d740836/",
    PayoutProcess = false,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

