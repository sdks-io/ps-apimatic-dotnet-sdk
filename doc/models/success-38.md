
# Success 38

*This model accepts additional fields of type object.*

## Structure

`Success38`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PurchaseId` | `string` | Required | - |
| `Client` | [`Client103`](../../doc/models/client-103.md) | Required | - |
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
| `Payment` | [`Payment3`](../../doc/models/payment-3.md) | Required | - |
| `IssuerDetails` | [`IssuerDetails`](../../doc/models/issuer-details.md) | Required | - |
| `TransactionData` | [`TransactionData40`](../../doc/models/transaction-data-40.md) | Required | - |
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
| `ExtraFee` | `string` | Required | - |
| `TotalRefunded` | `double` | Required | - |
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

Success38 success38 = new Success38
{
    PurchaseId = "69f8d407ea26ad15715ebb85",
    Client = new Client103
    {
        CustomerId = "NA",
        Email = "recurring@yopmail.com",
        DateOfBirth = "1800-01-01",
        StreetAddress = "120, jaipur",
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
    UpdatedOn = 1777914890,
    Type = "purchase",
    PaymentMethod = "VISA",
    AmountUnit = "MAJOR",
    ErrorMsg = "",
    ErrorCode = "NA",
    ForceRecurring = false,
    CreatedOn = 1777914887,
    MerchantRef = "69f8d407ea26ad15715ebb85",
    Purchase = new Purchase1
    {
        Currency = "USD",
        Products = new List<Product1>
        {
            new Product1
            {
                Name = "gaming cards",
                Quantity = 1,
                Price = 1,
                Discount = 0,
                TaxPercent = "0.00",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
        },
        Total = 1,
        RequestAmount = 1,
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
        Amount = 1,
        Currency = "USD",
        NetAmount = 1,
        FeeAmount = 0,
        PendingAmount = 0,
        PendingUnfreezeOn = "pending_unfreeze_on2",
        Description = "",
        PaidOn = 1777914887,
        RemotePaidOn = 1777914887,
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
    TransactionData = new TransactionData40
    {
        PaymentMethod = "",
        Flow = "payform",
        Extra = new Extra52
        {
            ExpiryMonth = "04",
            Amount = 1,
            CardIssuer = "REVOLUT BANK UAB",
            MaskedPan = "41659827****0724",
            CardBrand = "VISA",
            CardIssuerCountry = "CH",
            CardType = "DEBIT",
            CardholderName = "Amit Hooja",
            ExpiryYear = "31",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        Country = "",
        Attempts = new List<Attempt27>
        {
            new Attempt27
            {
                ClientIp = "183.82.186.156",
                Type = "execute",
                PaymentMethod = "VISA",
                Flow = "payform",
                Successful = true,
                Country = "CH",
                ProcessingTime = 1777914887,
                Extra = new Extra52
                {
                    ExpiryMonth = "04",
                    Amount = 1,
                    CardIssuer = "REVOLUT BANK UAB",
                    MaskedPan = "41659827****0724",
                    CardBrand = "VISA",
                    CardIssuerCountry = "CH",
                    CardType = "DEBIT",
                    CardholderName = "Amit Hooja",
                    ExpiryYear = "31",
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
            Timestamp = 1777914887,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new StatusHistory
        {
            Status = "pending_execute",
            Timestamp = 1777914887,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new StatusHistory
        {
            Status = "paid",
            Timestamp = 1777914890,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    IsTest = false,
    BrandId = "brand_id",
    SendReceipt = false,
    IsRecurringToken = false,
    SkipCapture = false,
    ReferenceGenerated = "PS1738",
    Issued = "2026-05-04",
    Due = 1777914887,
    RefundUpto = 1780503290,
    CcDescriptor = "multitasklist",
    FraudScore = "0",
    TrustScore = "0",
    ExtraFee = "0",
    TotalRefunded = 0,
    PaidOn = 1777914890,
    ReceivedAmt = 0,
    TaxAmount = 0,
    Surcharge = 0,
    SurchargeType = "",
    SessionId = "",
    RefundAvailability = "NONE",
    RefundableAmount = 1,
    SuccessRedirect = "https://staging.paysecure.net/getResponse.jsp?issucces=true",
    FailureRedirect = "https://staging.paysecure.net/getResponse.jsp?issucces=false",
    CancelRedirect = "",
    SuccessCallback = "",
    FailureCallback = "https://staging.paysecure.net/merchant",
    Platform = "API",
    CreatedFromIp = "2406:b400:75:22bd:b48e:a33e:4e26:a542",
    CheckoutUrl = "https://api.choicepay.ca/payments/0bc9c18600980b03a08fb030726428f8/",
    DirectPostUrl = "https://api.choicepay.ca/api/v1/p/69f8d407ea26ad15715ebb85/",
    PayoutProcess = false,
    PaymentType = "recurring",
    MandateId = "69f8cfa1db7ca561ab23fed2",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

