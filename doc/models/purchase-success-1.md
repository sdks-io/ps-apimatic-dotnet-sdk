
# Purchase Success 1

*This model accepts additional fields of type object.*

## Structure

`PurchaseSuccess1`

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
| `ExtraParam` | [`ExtraParam1`](../../doc/models/extra-param-1.md) | Required | - |
| `MerchantRef` | `string` | Required | - |
| `MerchantName` | `string` | Required | - |
| `Purchase` | [`Purchase8`](../../doc/models/purchase-8.md) | Required | - |
| `Payment` | [`Payment3`](../../doc/models/payment-3.md) | Required | - |
| `IssuerDetails` | [`IssuerDetails`](../../doc/models/issuer-details.md) | Required | - |
| `TransactionData` | [`TransactionData6`](../../doc/models/transaction-data-6.md) | Required | - |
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
| `PayInDetails` | [`PayInDetails3`](../../doc/models/pay-in-details-3.md) | Required | - |
| `PaidOn` | `int` | Required | - |
| `ReceivedAmt` | `double` | Required | - |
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
| `PayoutProcess` | `bool` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

PurchaseSuccess1 purchaseSuccess1 = new PurchaseSuccess1
{
    PurchaseId = "6890aba7faa4173bbbbb76c6",
    Client = new Client4
    {
        CustomerId = "NA",
        Email = "seo2009@test.com",
        Phone = "+447755564318",
        FullName = "Test test",
        DateOfBirth = "1970-07-10",
        StreetAddress = "10 New Burlington Street Apt. 214",
        Country = "CA",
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
    UpdatedOn = 1754311599,
    Type = "purchase",
    PaymentMethod = "INTERAC-EXPRESS",
    AmountUnit = "MAJOR",
    ErrorMsg = "",
    RedirectType = "GET",
    ForceRecurring = false,
    CreatedOn = 1754311591,
    ExtraParam = new ExtraParam1
    {
        Reference = "wkdjabf43",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    MerchantRef = "6890aba7faa4173bbbbb76c6",
    MerchantName = "arunsinghal",
    Purchase = new Purchase8
    {
        Currency = "CAD",
        Products = new List<Product1>
        {
            new Product1
            {
                Name = "test",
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
        ExpireInMin = "1440",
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
        Amount = 100,
        Currency = "CAD",
        NetAmount = 100,
        FeeAmount = 0,
        PendingAmount = 0,
        PendingUnfreezeOn = "pending_unfreeze_on2",
        Description = "",
        PaidOn = 1754311592,
        RemotePaidOn = 1754311592,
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
            Amount = 100,
            MaskedPan = "INTERAC-EXPRESS",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        Country = "",
        Attempts = new List<Attempt4>
        {
            new Attempt4
            {
                ClientIp = "103.59.75.176, 104.23.216.90, 18.68.12.74",
                Type = "execute",
                PaymentMethod = "INTERAC-EXPRESS",
                Flow = "payform",
                Successful = true,
                Country = "INTERAC-EXPRESS",
                ProcessingTime = 1754311592,
                Extra = new Extra8
                {
                    Amount = 100,
                    MaskedPan = "INTERAC-EXPRESS",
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
            Timestamp = 1754311591,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new StatusHistory
        {
            Status = "pending_execute",
            Timestamp = 1754311592,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new StatusHistory
        {
            Status = "payment_in_process",
            Timestamp = 1754311599,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    IsTest = false,
    BrandId = "30f7ce6e-3b7e-46a2-9b50-484fc55be689",
    IsRecurringToken = false,
    ReferenceGenerated = "PS1060",
    Issued = "2025-08-04",
    Due = 1754311591,
    RefundUpto = 0,
    CcDescriptor = "",
    FraudScore = "0",
    TrustScore = "0",
    PayInDetails = new PayInDetails3
    {
        Name = "INTERAC E-TRANSFER",
        EmailAddress = "fund@ieft.ca",
        ReferenceNumber = "8g1lya",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    PaidOn = 0,
    ReceivedAmt = 0,
    RefundAvailability = "NONE",
    RefundableAmount = 0,
    SuccessRedirect = "https://your.success.redirect.com",
    FailureRedirect = "https://your.failure.redirect.com",
    CancelRedirect = "",
    SuccessCallback = "https://your.success.callback.com",
    FailureCallback = "https://your.failure.callback.com",
    Platform = "API",
    CreatedFromIp = "103.59.75.176, 104.23.216.90, 18.68.12.74",
    CheckoutUrl = "https://api.choicepay.ca/payments/6890aba7faa4173bbbbb76c6/",
    PayoutProcess = false,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

