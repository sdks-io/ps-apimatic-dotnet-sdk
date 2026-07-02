
# Purchases Success 2

*This model accepts additional fields of type object.*

## Structure

`PurchasesSuccess2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PurchaseId` | `string` | Required | - |
| `Client` | [`Client35`](../../doc/models/client-35.md) | Required | - |
| `UpdatedOn` | `int` | Required | - |
| `Type` | `string` | Required | - |
| `PaymentMethod` | `string` | Required | - |
| `AmountUnit` | `string` | Required | - |
| `ErrorMsg` | `string` | Required | - |
| `RedirectType` | `string` | Required | - |
| `ForceRecurring` | `bool` | Required | - |
| `CreatedOn` | `int` | Required | - |
| `MerchantRef` | `string` | Required | - |
| `Instruction` | `string` | Required | - |
| `MerchantName` | `string` | Required | - |
| `Purchase` | [`Purchase21`](../../doc/models/purchase-21.md) | Required | - |
| `Payment` | [`Payment3`](../../doc/models/payment-3.md) | Required | - |
| `IssuerDetails` | [`IssuerDetails`](../../doc/models/issuer-details.md) | Required | - |
| `TransactionData` | [`TransactionData6`](../../doc/models/transaction-data-6.md) | Required | - |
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
| `PayInDetails` | [`PayInDetails4`](../../doc/models/pay-in-details-4.md) | Required | - |
| `RefundAvailability` | `string` | Required | - |
| `RefundableAmount` | `double` | Required | - |
| `SuccessRedirect` | `string` | Required | - |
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

PurchasesSuccess2 purchasesSuccess2 = new PurchasesSuccess2
{
    PurchaseId = "667cfc59f0bd8d672c8fc6c8",
    Client = new Client35
    {
        Email = "deepakdeepaksinghal@gmail.com",
        Phone = "+447755564318",
        FullName = "Test test",
        DateOfBirth = "1970-07-10",
        StreetAddress = "10 New Burlington Street Apt. 214",
        Country = "EG",
        City = "London",
        ZipCode = "W1S 3BE",
        Cc = new List<string>
        {

        },
        Bcc = new List<string>
        {

        },
        StateCode = "QLD",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    UpdatedOn = 1719467097,
    Type = "purchase",
    PaymentMethod = "FAWRYPAY",
    AmountUnit = "MAJOR",
    ErrorMsg = "",
    RedirectType = "POST",
    ForceRecurring = false,
    CreatedOn = 1719467097,
    MerchantRef = "667cfc59f0bd8d672c8fc6c8",
    Instruction = "Please use the reference number 9350717665 to pay 10 EGP for this order at Fawrypay store. Complete the payment before 6/29/2024 5:45:00 AM +00:00",
    MerchantName = "merchant002",
    Purchase = new Purchase21
    {
        Currency = "EGP",
        Products = new List<Product1>
        {
            new Product1
            {
                Name = "test",
                Quantity = 1,
                Price = 10,
                Discount = 0,
                TaxPercent = "0.00",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
        },
        Total = 10,
        Language = "en",
        Notes = "",
        Debt = 0,
        TotalFormatted = 1,
        RequestClientDetails = new List<string>
        {

        },
        Timezone = "MIT",
        EmailMessage = "",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Payment = new Payment3
    {
        IsOutgoing = false,
        PaymentType = "PURCHASE",
        Amount = 10,
        Currency = "EGP",
        NetAmount = 10,
        FeeAmount = 0,
        PendingAmount = 0,
        PendingUnfreezeOn = "pending_unfreeze_on2",
        Description = "",
        PaidOn = 1719467097,
        RemotePaidOn = 1719467097,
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
    TransactionData = new TransactionData6
    {
        PaymentMethod = "",
        Flow = "payform",
        Extra = new Extra8
        {
            Amount = 10,
            MaskedPan = "FAWRYPAY",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        Country = "",
        Attempts = new List<Attempt4>
        {
            new Attempt4
            {
                ClientIp = "110.235.229.106",
                Type = "execute",
                PaymentMethod = "FAWRYPAY",
                Flow = "payform",
                Successful = true,
                Country = "FAWRYPAY",
                ProcessingTime = 1719467097,
                Extra = new Extra8
                {
                    Amount = 10,
                    MaskedPan = "FAWRYPAY",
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
            Timestamp = 1719467097,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new StatusHistory
        {
            Status = "pending_execute",
            Timestamp = 1719467097,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new StatusHistory
        {
            Status = "payment_in_process",
            Timestamp = 1719467097,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new StatusHistory
        {
            Status = "viewed",
            Timestamp = 1719467160,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ViewedOn = 1719467160,
    IsTest = false,
    BrandId = "c4003b2c-22d4-4dc1-ad0c-c6b54f8c9636",
    SendReceipt = false,
    IsRecurringToken = false,
    SkipCapture = false,
    ReferenceGenerated = "PS10253",
    Issued = "2024-06-27",
    Due = 1719467097,
    RefundUpto = 1735015500,
    CcDescriptor = "",
    FraudScore = "NA",
    TrustScore = "NA",
    PayInDetails = new PayInDetails4
    {
        ReferenceNumber = "9350717665",
        PaymentMethod = "PAYATFAWRY",
        TransactionExpiry = "29 Jun 2024 05:45:00:245 +0000",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    RefundAvailability = "NONE",
    RefundableAmount = 10,
    SuccessRedirect = "https://your.success.redirect.com/getResponse.jsp?success=true",
    FailureRedirect = "https://your.failure.redirect.com/getResponse.jsp?success=false",
    CancelRedirect = "",
    SuccessCallback = "https://your.success.callback.com",
    FailureCallback = "https://your.failure.callback.com",
    Platform = "API",
    CreatedFromIp = "110.235.229.106",
    CheckoutUrl = "https://api.paysecure.net/payments/667cfb2cf0bd8d672c8fc562/",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

