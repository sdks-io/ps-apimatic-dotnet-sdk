
# Purchase Success

*This model accepts additional fields of type object.*

## Structure

`PurchaseSuccess`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PurchaseId` | `string` | Required | - |
| `Client` | [`Client9`](../../doc/models/client-9.md) | Required | - |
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
| `Purchase` | [`Purchase8`](../../doc/models/purchase-8.md) | Required | - |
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
| `PayInDetails` | [`PayInDetails`](../../doc/models/pay-in-details.md) | Required | - |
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

PurchaseSuccess purchaseSuccess = new PurchaseSuccess
{
    PurchaseId = "67efd0ff97be603f97a3a697",
    Client = new Client9
    {
        CustomerId = "NA",
        Email = "ashishm.21190@gmail.com",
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
        Gender = "MALE",
        AvatarUrl = "https://res.cloudinary.com/w22/image/upload/v1663783641/photos/currencies/ngn.png",
        StateCode = "QLD",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    UpdatedOn = 1743769856,
    Type = "purchase",
    PaymentMethod = "INTERAC-ETRANSFER",
    AmountUnit = "MAJOR",
    ErrorMsg = "",
    RedirectType = "GET",
    ForceRecurring = false,
    CreatedOn = 1743769855,
    MerchantRef = "67efd0ff97be603f97a3a697",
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
                Price = 1,
                Discount = 0,
                TaxPercent = "0.00",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
        },
        Total = 1,
        Language = "en",
        Notes = "",
        Debt = 0,
        TotalFormatted = 1,
        ExpireInMin = "43200",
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
        Amount = 1,
        Currency = "CAD",
        NetAmount = 1,
        FeeAmount = 0,
        PendingAmount = 0,
        PendingUnfreezeOn = "pending_unfreeze_on2",
        Description = "",
        PaidOn = 1743769855,
        RemotePaidOn = 1743769855,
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
            Amount = 1,
            MaskedPan = "INTERAC-ETRANSFER",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        Country = "",
        Attempts = new List<Attempt4>
        {
            new Attempt4
            {
                ClientIp = "103.59.75.41, 162.158.88.44, 130.176.93.146",
                Type = "execute",
                PaymentMethod = "INTERAC-ETRANSFER",
                Flow = "payform",
                Successful = true,
                Country = "INTERAC-ETRANSFER",
                ProcessingTime = 1743769855,
                Extra = new Extra8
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
    Status = "PAYMENT_IN_PROCESS",
    StatusHistory = new List<StatusHistory>
    {
        new StatusHistory
        {
            Status = "created",
            Timestamp = 1743769855,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new StatusHistory
        {
            Status = "pending_execute",
            Timestamp = 1743769855,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new StatusHistory
        {
            Status = "payment_in_process",
            Timestamp = 1743769856,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new StatusHistory
        {
            Status = "viewed",
            Timestamp = 1744026697,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ViewedOn = 1744026697,
    IsTest = false,
    BrandId = "30f7ce6e-3b7e-46a2-9b50-484fc55be689",
    SendReceipt = false,
    IsRecurringToken = false,
    SkipCapture = false,
    ReferenceGenerated = "PS620",
    Issued = "2025-04-04",
    Due = 1743769855,
    RefundUpto = 0,
    CcDescriptor = "Africhange Technologies",
    FraudScore = "NA",
    TrustScore = "NA",
    PayInDetails = new PayInDetails
    {
        Name = "INTERAC",
        EmailAddress = "transfer@ieft.ca",
        SecretQa = "66a8c78af1fc2f768304bce4",
        SecretAnswer = "ps8766a8af",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    PaidOn = 0,
    ReceivedAmt = 0,
    RefundAvailability = "NONE",
    RefundableAmount = 0,
    SuccessRedirect = "https://your.redirect.url/getResponse.jsp?success=true",
    FailureRedirect = "https://your.redirect.url/getResponse.jsp?success=false",
    CancelRedirect = "",
    SuccessCallback = "https://your.success.callback.url",
    FailureCallback = "https://your.success.failure.url",
    Platform = "API",
    CreatedFromIp = "103.59.75.41, 162.158.88.44, 130.176.93.146",
    CheckoutUrl = "https://api.choicepay.ca/payments/67efd0ff97be603f97a3a697/",
    PayoutProcess = false,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

