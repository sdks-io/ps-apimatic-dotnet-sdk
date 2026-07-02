
# Purchases 1

*This model accepts additional fields of type object.*

## Structure

`Purchases1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PurchaseId` | `string` | Required | - |
| `Client` | [`Client75`](../../doc/models/client-75.md) | Required | - |
| `UpdatedOn` | `int` | Required | - |
| `Type` | `string` | Required | - |
| `PaymentMethod` | `string` | Required | - |
| `AmountUnit` | `string` | Required | - |
| `ErrorMsg` | `string` | Required | - |
| `RedirectType` | `string` | Required | - |
| `ForceRecurring` | `bool` | Required | - |
| `CreatedOn` | `int` | Required | - |
| `ExtraParam` | [`ExtraParam9`](../../doc/models/extra-param-9.md) | Required | - |
| `MerchantRef` | `string` | Required | - |
| `MerchantName` | `string` | Required | - |
| `Purchase` | [`Purchase49`](../../doc/models/purchase-49.md) | Required | - |
| `Payment` | [`Payment17`](../../doc/models/payment-17.md) | Required | - |
| `IssuerDetails` | [`IssuerDetails`](../../doc/models/issuer-details.md) | Required | - |
| `TransactionData` | [`TransactionData6`](../../doc/models/transaction-data-6.md) | Required | - |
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

Purchases1 purchases1 = new Purchases1
{
    PurchaseId = "6874ce9402f0f25ed8fc66a7",
    Client = new Client75
    {
        CustomerId = "NA",
        Email = "gaurav@gmail.com",
        Phone = "9999999999",
        FullName = "Test test",
        DateOfBirth = "1800-01-01",
        StreetAddress = "test test",
        Country = "US",
        City = "123",
        ZipCode = "234567",
        Cc = new List<string>
        {

        },
        Bcc = new List<string>
        {

        },
        TaxNumber = "39933551809",
        StateCode = "NYC",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    UpdatedOn = 1752485524,
    Type = "purchase",
    PaymentMethod = "CRYPTO-BRIDGE",
    AmountUnit = "MAJOR",
    ErrorMsg = "",
    RedirectType = "GET",
    ForceRecurring = false,
    CreatedOn = 1752485524,
    ExtraParam = new ExtraParam9
    {
        ClientFee = 0.1,
        ToAddress = new List<ToAddress1>
        {
            new ToAddress1
            {
                Symbol = "ETH",
                Network = "ETHEREUM",
                Address = "0xc4db7bBB898B98D15be823454d1dff6C308BC9A4",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            new ToAddress1
            {
                Symbol = "USDC",
                Network = "POLYGON",
                Address = "0xc4cs7bBB898B89D15be823445d1dff6C380BC9D3",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    MerchantRef = "6874ce9402f0f25ed8fc66a7",
    MerchantName = "test",
    Purchase = new Purchase49
    {
        Currency = "USD",
        Products = new List<Product49>
        {
            new Product49
            {
                Name = "product name",
                Quantity = 1,
                Price = 5.86,
                Discount = 0,
                TaxPercent = "0.00",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
        },
        Total = 5.86,
        Language = "en",
        Notes = "",
        Debt = 0,
        TotalFormatted = 1,
        TaxAmount = 0,
        TaxPercent = 0,
        RequestClientDetails = new List<string>
        {

        },
        Timezone = "Asia/Hong_Kong",
        EmailMessage = "",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Payment = new Payment17
    {
        IsOutgoing = false,
        PaymentType = "PURCHASE",
        Amount = 5.86,
        Currency = "USD",
        NetAmount = 5.86,
        FeeAmount = 0,
        PendingAmount = 0,
        PendingUnfreezeOn = "pending_unfreeze_on2",
        Description = "",
        PaidOn = 1752485524,
        RemotePaidOn = 1752485524,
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
        LegalName = "iUnicharge",
        BrandName = "iUnicharge",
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
            Amount = 5.86,
            MaskedPan = "CRYPTO-BRIDGE",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        Country = "",
        Attempts = new List<Attempt4>
        {
            new Attempt4
            {
                ClientIp = "103.59.75.157, 172.69.203.75, 18.68.12.102",
                Type = "execute",
                PaymentMethod = "CRYPTO-BRIDGE",
                Flow = "payform",
                Successful = true,
                Country = "CRYPTO-BRIDGE",
                ProcessingTime = 1752485524,
                Extra = new Extra8
                {
                    Amount = 5.86,
                    MaskedPan = "CRYPTO-BRIDGE",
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
            Timestamp = 1752485524,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new StatusHistory
        {
            Status = "pending_execute",
            Timestamp = 1752485524,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new StatusHistory
        {
            Status = "payment_in_process",
            Timestamp = 1752485524,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    IsTest = false,
    BrandId = "cec67fe3-a01d-4d0d-b100-9fafb200fe15",
    SendReceipt = false,
    IsRecurringToken = false,
    SkipCapture = false,
    ReferenceGenerated = "PS1682",
    Issued = "2025-07-14",
    Due = 1752485524,
    RefundUpto = 0,
    CcDescriptor = "",
    FraudScore = "100",
    TrustScore = "2",
    PaidOn = 0,
    RefundAvailability = "NONE",
    RefundableAmount = 0,
    SuccessRedirect = "https://your.success.redirect.com",
    FailureRedirect = "https://your.failure.redirect.com",
    CancelRedirect = "",
    SuccessCallback = "https://your.success.callback.com",
    FailureCallback = "https://your.failure.callback.com",
    Platform = "API",
    CreatedFromIp = "103.59.75.157, 172.69.203.75, 18.68.12.102",
    CheckoutUrl = "https://api.choicepay.ca/payments/6874ce9402f0f25ed8fc66a7/",
    PayoutProcess = false,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

