
# Success 16

*This model accepts additional fields of type object.*

## Structure

`Success16`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PurchaseId` | `string` | Required | - |
| `Client` | [`Client66`](../../doc/models/client-66.md) | Required | - |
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
| `Purchase` | [`Purchase45`](../../doc/models/purchase-45.md) | Required | - |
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

Success16 success16 = new Success16
{
    PurchaseId = "683d6bab12b471481d4f66cf",
    Client = new Client66
    {
        CustomerId = "NA",
        Email = "example22@paysecure.net",
        Phone = "9999999999",
        DateOfBirth = "1800-01-01",
        StreetAddress = "test test",
        Country = "IN",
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
    UpdatedOn = 1748855724,
    Type = "purchase",
    PaymentMethod = "NEOSURF",
    AmountUnit = "MAJOR",
    ErrorMsg = "",
    RedirectType = "GET",
    ForceRecurring = false,
    CreatedOn = 1748855723,
    MerchantRef = "683d6bab12b471481d4f66cf",
    MerchantName = "arunsinghal",
    Purchase = new Purchase45
    {
        Currency = "AUD",
        Products = new List<Product2>
        {
            new Product2
            {
                Name = "dk",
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
        Amount = 1,
        Currency = "AUD",
        NetAmount = 1,
        FeeAmount = 0,
        PendingAmount = 0,
        PendingUnfreezeOn = "pending_unfreeze_on2",
        Description = "",
        PaidOn = 1748855723,
        RemotePaidOn = 1748855723,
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
            MaskedPan = "NEOSURF",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        Country = "",
        Attempts = new List<Attempt5>
        {
            new Attempt5
            {
                ClientIp = "103.59.75.242, 162.158.23.126, 130.176.183.12",
                Type = "execute",
                PaymentMethod = "NEOSURF",
                Flow = "payform",
                Successful = true,
                Country = "NEOSURF",
                ProcessingTime = 1748855723,
                Extra = new Extra10
                {
                    Amount = 1,
                    MaskedPan = "NEOSURF",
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
            Timestamp = 1748855723,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new StatusHistory
        {
            Status = "pending_execute",
            Timestamp = 1748855723,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new StatusHistory
        {
            Status = "payment_in_process",
            Timestamp = 1748855724,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    IsTest = false,
    BrandId = "30f7ce6e-3b7e-46a2-9b50-484fc55be689",
    IsRecurringToken = false,
    ReferenceGenerated = "PS784",
    Issued = "2025-06-02",
    Due = 1748855723,
    RefundUpto = 1749024924,
    CcDescriptor = "",
    FraudScore = "0",
    TrustScore = "0",
    PaidOn = 0,
    RefundAvailability = "NONE",
    RefundableAmount = 1,
    SuccessRedirect = "https://your.success.redirect.com",
    FailureRedirect = "https://your.failure.redirect.com",
    CancelRedirect = "",
    SuccessCallback = "https://your.success.callback.com",
    FailureCallback = "https://your.failure.callback.com",
    Platform = "API",
    CreatedFromIp = "103.59.75.242, 162.158.23.126, 130.176.183.12",
    CheckoutUrl = "https://api.choicepay.ca/payments/683d6bab12b471481d4f66cf/",
    PayoutProcess = false,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

