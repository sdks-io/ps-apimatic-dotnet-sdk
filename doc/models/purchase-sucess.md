
# Purchase Sucess

*This model accepts additional fields of type object.*

## Structure

`PurchaseSucess`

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
| `RedirectType` | `string` | Required | - |
| `ForceRecurring` | `bool` | Required | - |
| `CreatedOn` | `int` | Required | - |
| `MerchantRef` | `string` | Required | - |
| `MerchantName` | `string` | Required | - |
| `Purchase` | [`Purchase47`](../../doc/models/purchase-47.md) | Required | - |
| `IssuerDetails` | [`IssuerDetails`](../../doc/models/issuer-details.md) | Required | - |
| `TransactionData` | [`TransactionData`](../../doc/models/transaction-data.md) | Required | - |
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
| `PaidOn` | `int` | Required | - |
| `RefundAvailability` | `string` | Required | - |
| `RefundableAmount` | `int` | Required | - |
| `SuccessRedirect` | `string` | Required | - |
| `PendingRedirect` | `string` | Required | - |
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

PurchaseSucess purchaseSucess = new PurchaseSucess
{
    PurchaseId = "68441c2a7559cf659fd7e835",
    Client = new Client70
    {
        CustomerId = "NA",
        Email = "arun44@gmail.com",
        Phone = "+237679544810",
        FullName = "Olive Tsafack",
        StreetAddress = "test test",
        Country = "KR",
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
    UpdatedOn = 1749294123,
    Type = "purchase",
    PaymentMethod = "VIRTUAL-ACCOUNT",
    AmountUnit = "MAJOR",
    ErrorMsg = "",
    RedirectType = "POST",
    ForceRecurring = false,
    CreatedOn = 1749294123,
    MerchantRef = "68441c2a7559cf659fd7e835",
    MerchantName = "Merchant002",
    Purchase = new Purchase47
    {
        Currency = "KRW",
        Products = new List<Product2>
        {
            new Product2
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
        TaxAmount = 0,
        TaxPercent = 0,
        RequestClientDetails = new List<string>
        {

        },
        Timezone = "MIT",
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
        LegalName = "44",
        BrandName = "44",
        RegistrationNumber = "",
        TaxNumber = "",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    TransactionData = new TransactionData
    {
        PaymentMethod = "",
        Flow = "payform",
        Extra = ApiHelper.JsonDeserialize<object>("{}"),
        Country = "",
        Attempts = new List<string>
        {

        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Status = "CREATED",
    StatusHistory = new List<StatusHistory>
    {
        new StatusHistory
        {
            Status = "created",
            Timestamp = 1749294123,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    IsTest = false,
    BrandId = "c4003b2c-22d4-4dc1-ad0c-c6b54f8c9636",
    SendReceipt = false,
    IsRecurringToken = false,
    SkipCapture = false,
    ReferenceGenerated = "PS19963",
    Issued = "2025-06-07",
    Due = 1749294123,
    RefundUpto = 0,
    CcDescriptor = "",
    FraudScore = "NA",
    TrustScore = "NA",
    PaidOn = 0,
    RefundAvailability = "NONE",
    RefundableAmount = 0,
    SuccessRedirect = "https://your.success.redirect.url",
    PendingRedirect = "https://your.pending.redirect.url",
    FailureRedirect = "https://your.failure.redirect.url",
    CancelRedirect = "",
    SuccessCallback = "https://your.success.callback.url",
    FailureCallback = "https://your.failure.callback.url",
    Platform = "API",
    CreatedFromIp = "183.83.54.51",
    CheckoutUrl = "https://staging.paysecure.net/payments/68441c2a7559cf659fd7e835/",
    PayoutProcess = false,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

