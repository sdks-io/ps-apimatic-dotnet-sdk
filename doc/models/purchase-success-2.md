
# Purchase Success 2

*This model accepts additional fields of type object.*

## Structure

`PurchaseSuccess2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PurchaseId` | `string` | Required | - |
| `Client` | [`Client24`](../../doc/models/client-24.md) | Required | - |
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
| `Purchase` | [`Purchase16`](../../doc/models/purchase-16.md) | Required | - |
| `IssuerDetails` | [`IssuerDetails11`](../../doc/models/issuer-details-11.md) | Required | - |
| `TransactionData` | `object` | Required | - |
| `Status` | `string` | Required | - |
| `StatusHistory` | [`List<StatusHistory>`](../../doc/models/status-history.md) | Required | - |
| `PixPayload` | [`PixPayload`](../../doc/models/pix-payload.md) | Required | - |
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
| `RefundAvailability` | `string` | Required | - |
| `RefundableAmount` | `int` | Required | - |
| `SuccessRedirect` | `string` | Required | - |
| `PendingRedirect` | `string` | Required | - |
| `FailureRedirect` | `string` | Required | - |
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

PurchaseSuccess2 purchaseSuccess2 = new PurchaseSuccess2
{
    PurchaseId = "65f9368cb905381ba207b3c4",
    Client = new Client24
    {
        Email = "test@gmail.com",
        FullName = "test test",
        Country = "BR",
        City = "Brasília",
        StateCode = "SP",
        StreetAddress = "Praça da Bíblia 1308",
        ZipCode = "57312-140",
        DateOfBirth = "1994-31-04",
        Phone = "+558262362732",
        TaxNumber = "39933551809",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    UpdatedOn = 1710831244,
    Type = "purchase",
    PaymentMethod = "PIX",
    AmountUnit = "MAJOR",
    ErrorMsg = "",
    RedirectType = "POST",
    ForceRecurring = false,
    CreatedOn = 1710831244,
    MerchantRef = "65f9368cb905381ba207b3c4",
    MerchantName = "test",
    Purchase = new Purchase16
    {
        Currency = "USD",
        Products = new List<Product16>
        {
            new Product16
            {
                Price = 10,
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
        },
        Total = 10,
        Language = "en",
        TotalFormatted = 1,
        Timezone = "MIT",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    IssuerDetails = new IssuerDetails11
    {
        BankAccounts = new List<BankAccount>
        {
            new BankAccount
            {
                BankAccountProp = "",
                BankCode = "",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
        },
        LegalName = "newbrand",
        BrandName = "newbrand",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    TransactionData = ApiHelper.JsonDeserialize<object>("{}"),
    Status = "CREATED",
    StatusHistory = new List<StatusHistory>
    {
        new StatusHistory
        {
            Status = "created",
            Timestamp = 1764922723,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new StatusHistory
        {
            Status = "pending_execute",
            Timestamp = 1764922723,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new StatusHistory
        {
            Status = "payment_in_process",
            Timestamp = 1764922727,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    PixPayload = new PixPayload
    {
        Payload = "00020101021226800014br.gov.bcb.pix2558pix.asaas.com/qr/cobv/e3eb36eb-7e9b-404d-9bd3-b486a42da3445204000053039865802BR5925A55 CONSULTORIA EM CREDIT6009Sao Paulo61080455202062070503***630451CA",
        QrCode = "iVBORw0KGgoAAAANSUhEUgAAAZ8AAAGfCAIAAAAPgEjDAAAP4UlEQVR42u3bUY7cSA4EUN … ..",
        ExpirationDate = "2025-03-27 23:59:59",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    IsTest = false,
    BrandId = "90ed108b-6753-465d-8a21-e2cc604ff814",
    SendReceipt = false,
    IsRecurringToken = false,
    SkipCapture = false,
    ReferenceGenerated = "PS2696",
    Issued = "2024-03-19",
    Due = 1710831244,
    RefundUpto = 0,
    CcDescriptor = "",
    FraudScore = "NA",
    TrustScore = "NA",
    RefundAvailability = "NONE",
    RefundableAmount = 0,
    SuccessRedirect = "https://test.com/getResponse.jsp?success=true",
    PendingRedirect = "https://test.com/getResponse.jsp?success=pending",
    FailureRedirect = "https://test.com/getResponse.jsp?success=false",
    SuccessCallback = "https://test1.com",
    FailureCallback = "https://test2.com",
    Platform = "API",
    CreatedFromIp = "183.83.53.0",
    CheckoutUrl = "https://api.choicepay.ca/payments/33ddc21c6073a7ac722288f0b2ec35be/",
    PayoutProcess = false,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

