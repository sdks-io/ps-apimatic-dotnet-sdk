
# Purchases Success 1

*This model accepts additional fields of type object.*

## Structure

`PurchasesSuccess1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PurchaseId` | `string` | Required | - |
| `Client` | [`Client10`](../../doc/models/client-10.md) | Required | - |
| `UpdatedOn` | `int` | Required | - |
| `Type` | `string` | Required | - |
| `PaymentMethod` | `string` | Required | - |
| `AmountUnit` | `string` | Required | - |
| `ErrorMsg` | `string` | Required | - |
| `RedirectType` | `string` | Required | - |
| `ForceRecurring` | `bool` | Required | - |
| `CreatedOn` | `int` | Required | - |
| `MerchantRef` | `string` | Required | - |
| `MerchantName` | `string` | Required | - |
| `Purchase` | [`Purchase9`](../../doc/models/purchase-9.md) | Required | - |
| `Payment` | [`Payment4`](../../doc/models/payment-4.md) | Required | - |
| `IssuerDetails` | [`IssuerDetails`](../../doc/models/issuer-details.md) | Required | - |
| `TransactionData` | [`TransactionData7`](../../doc/models/transaction-data-7.md) | Required | - |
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
| `PayInDetails` | [`PayInDetails`](../../doc/models/pay-in-details.md) | Required | - |
| `PaidOn` | `int` | Required | - |
| `ReceivedAmt` | `int` | Required | - |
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

PurchasesSuccess1 purchasesSuccess1 = new PurchasesSuccess1
{
    PurchaseId = "6790e75fa46a5a5bb0b00e55",
    Client = new Client10
    {
        CustomerId = "NA",
        Email = "ashishm.21190@gmail.com",
        Phone = "+14377717874",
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
        Gender = "MALE",
        StateCode = "QLD",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    UpdatedOn = 1737549752,
    Type = "purchase",
    PaymentMethod = "INTERAC-ETRANSFER",
    AmountUnit = "MAJOR",
    ErrorMsg = "Transaction succeeded-APPROVED",
    RedirectType = "GET",
    ForceRecurring = false,
    CreatedOn = 1737549663,
    MerchantRef = "6790e75fa46a5a5bb0b00e55",
    MerchantName = "arunsinghal",
    Purchase = new Purchase9
    {
        Currency = "CAD",
        Products = new List<Product2>
        {
            new Product2
            {
                Name = "test",
                Quantity = 1,
                Price = 1,
                Discount = 0,
                TaxPercent = "0.00",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
        },
        Total = 2,
        Language = "en",
        Notes = "",
        Debt = 0,
        TotalFormatted = 1,
        ExpireInMin = "43200",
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
        Amount = 1,
        Currency = "CAD",
        NetAmount = 1,
        FeeAmount = 0,
        PendingAmount = 0,
        PendingUnfreezeOn = "pending_unfreeze_on2",
        Description = "",
        PaidOn = 1737549663,
        RemotePaidOn = 1737549663,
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
            Amount = 1,
            MaskedPan = "INTERAC-ETRANSFER",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        Country = "",
        Attempts = new List<Attempt5>
        {
            new Attempt5
            {
                ClientIp = "103.59.75.42, 172.71.186.102, 130.176.183.14",
                Type = "execute",
                PaymentMethod = "INTERAC-ETRANSFER",
                Flow = "payform",
                Successful = true,
                Country = "INTERAC",
                ProcessingTime = 1737549663,
                Extra = new Extra10
                {
                    Amount = 1,
                    MaskedPan = "INTERAC-ETRANSFER",
                    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
                },
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Status = "PAID",
    StatusHistory = new List<StatusHistory>
    {
        new StatusHistory
        {
            Status = "created",
            Timestamp = 1737549663,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new StatusHistory
        {
            Status = "pending_execute",
            Timestamp = 1737549663,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new StatusHistory
        {
            Status = "payment_in_process",
            Timestamp = 1737549664,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new StatusHistory
        {
            Status = "paid 2.0",
            Timestamp = 1737549752,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new StatusHistory
        {
            Status = "viewed",
            Timestamp = 1737549750,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ViewedOn = 1738749942,
    IsTest = false,
    BrandId = "30f7ce6e-3b7e-46a2-9b50-484fc55be689",
    SendReceipt = false,
    IsRecurringToken = false,
    SkipCapture = false,
    ReferenceGenerated = "PS376",
    Issued = "2025-01-22",
    Due = 1737549663,
    RefundUpto = 0,
    CcDescriptor = "Africhange Technologies",
    FraudScore = "NA",
    TrustScore = "NA",
    PayInDetails = new PayInDetails
    {
        Name = "INTERAC",
        EmailAddress = "deposit@ieft.ca",
        SecretQa = "66a8c78af1fc2f768304bce4",
        SecretAnswer = "ps8766a8af",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    PaidOn = 1737549752,
    ReceivedAmt = 2,
    RefundAvailability = "NONE",
    RefundableAmount = 0,
    SuccessRedirect = "https://your.redirect.url/getResponse.jsp?success=true",
    FailureRedirect = "https://your.redirect.url/getResponse.jsp?success=false",
    CancelRedirect = "",
    SuccessCallback = "https://webhook.site/83df9776-3590-4e25-9222-870e931ac868",
    FailureCallback = "https://webhook.site/83df9776-3590-4e25-9222-870e931ac868",
    Platform = "API",
    CreatedFromIp = "103.59.75.42, 172.71.186.102, 130.176.183.14",
    CheckoutUrl = "https://api.choicepay.ca/payments/6790e75fa46a5a5bb0b00e55/",
    PayoutProcess = false,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

