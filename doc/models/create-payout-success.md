
# Create Payout Success

*This model accepts additional fields of type object.*

## Structure

`CreatePayoutSuccess`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Type` | `string` | Required | - |
| `PayoutId` | `string` | Required | - |
| `Client` | [`Client12`](../../doc/models/client-12.md) | Required | - |
| `UpdatedOn` | `int` | Required | - |
| `PayoutMethod` | `string` | Required | - |
| `BeneficiaryDetail` | `string` | Required | - |
| `AmountUnit` | `string` | Required | - |
| `Amount` | `int` | Required | - |
| `ErrorMsg` | `string` | Required | - |
| `Issued` | `string` | Required | - |
| `ResponseMsg` | `string` | Required | - |
| `Purpose` | `string` | Required | - |
| `CreatedOn` | `int` | Required | - |
| `CustUniqueId` | `string` | Required | - |
| `AmountInUsd` | `double` | Required | - |
| `MerchantRef` | `string` | Required | - |
| `Instruction` | `string` | Required | - |
| `MerchantId` | `string` | Required | - |
| `UsePrivateKey` | `string` | Required | - |
| `MerchantName` | `string` | Required | - |
| `AgentId` | `int` | Required | - |
| `ParentId` | `int` | Required | - |
| `WhiteId` | `int` | Required | - |
| `Year` | `string` | Required | - |
| `Month` | `string` | Required | - |
| `Day` | `string` | Required | - |
| `Hour` | `int` | Required | - |
| `Bankid` | `string` | Required | - |
| `SetCurr` | `string` | Required | - |
| `PspReference` | `string` | Required | - |
| `Bankmid` | `string` | Required | - |
| `Bankname` | `string` | Required | - |
| `Status` | `string` | Required | - |
| `StatusHistory` | [`List<StatusHistory8>`](../../doc/models/status-history-8.md) | Required | - |
| `ViewedOn` | `string` | Required | - |
| `Currency` | `string` | Required | - |
| `ActionStatus` | [`ActionStatus`](../../doc/models/action-status.md) | Required | - |
| `FxCurrency` | `string` | Required | - |
| `FxAmount` | `string` | Required | - |
| `Referer` | `string` | Required | - |
| `ClientIp` | `string` | Required | - |
| `MerchantIp` | `string` | Required | - |
| `TransFees` | `string` | Required | - |
| `Mdr` | `string` | Required | - |
| `RuleName` | `string` | Required | - |
| `CascadeNum` | `string` | Required | - |
| `ConversionRiskFactorApplied` | `string` | Required | - |
| `FeesDeducted` | `int` | Required | - |
| `Signature` | `string` | Required | - |
| `PuId` | `string` | Required | - |
| `UId` | `int` | Required | - |
| `AuthKey` | `string` | Required | - |
| `CurrencyConversion` | `string` | Required | - |
| `SuccessCallback` | `string` | Required | - |
| `FailureCallback` | `string` | Required | - |
| `SuccessRedirect` | `string` | Required | - |
| `FailureRedirect` | `string` | Required | - |
| `PendingRedirect` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;
using System.Collections.Generic;

CreatePayoutSuccess createPayoutSuccess = new CreatePayoutSuccess
{
    Type = "Payout",
    PayoutId = "69cd1236e36738557e988399",
    Client = new Client12
    {
        Type = "PClientDetails",
        CustomerId = "NA",
        Email = "gouridausa+2@gmail.com",
        Phone = "+14378817874",
        FullName = "Ashish Mistry",
        DateOfBirth = "date_of_birth0",
        StreetAddress = "test test",
        Country = "CA",
        City = "Torronto",
        ZipCode = "234567",
        DocumentId = "documentId6",
        DocumentType = "documentType8",
        SpeiClabe = "spei_clabe0",
        SpeiDebitCard = "spei_debitCard2",
        SpeiMobileNo = "spei_mobileNo8",
        StateCode = "CT",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    UpdatedOn = 1775047222,
    PayoutMethod = "PAYOUT-INTERAC-ETRANSFER",
    BeneficiaryDetail = "beneficiaryDetail4",
    AmountUnit = "MAJOR",
    Amount = 5,
    ErrorMsg = "paid",
    Issued = "2026-04-01",
    ResponseMsg = "responseMsg2",
    Purpose = "Transfer Interac",
    CreatedOn = 1775047222,
    CustUniqueId = "ashishm.21190@gmail.com",
    AmountInUsd = 3.6,
    MerchantRef = "69cd1236e36738557e988399",
    Instruction = "instruction4",
    MerchantId = "merchant_id4",
    UsePrivateKey = "usePrivateKey8",
    MerchantName = "merchantName4",
    AgentId = 0,
    ParentId = 0,
    WhiteId = 0,
    Year = "year6",
    Month = "month4",
    Day = "day4",
    Hour = 12,
    Bankid = "bankid0",
    SetCurr = "CAD",
    PspReference = "pspReference6",
    Bankmid = "bankmid4",
    Bankname = "bankname2",
    Status = "paid",
    StatusHistory = new List<StatusHistory8>
    {
        new StatusHistory8
        {
            Type = "Status",
            Status = "created",
            Timestamp = 1775047222,
            UpdatedBy = "updatedBy8",
            PaidReason = "paidReason4",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new StatusHistory8
        {
            Type = "Status",
            Status = "paid",
            Timestamp = 1775047239,
            UpdatedBy = "updatedBy8",
            PaidReason = "paidReason4",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ViewedOn = "viewedOn4",
    Currency = "CAD",
    ActionStatus = new ActionStatus
    {
        Type = "ApiError",
        Message = "message6",
        ActualMessage = "actualMessage6",
        MerchantName = "merchantName6",
        Code = "success",
        Status = "paid",
        CallbackUrl = "callback_url6",
        Method = "method0",
        BeneficiaryId = "beneficiaryId6",
        ProfileId = "profileId6",
        PayInBankDetail = "payInBankDetail6",
        PixPayload = "pix_payload4",
        PayInDetails = new PayInDetails2
        {
            Type = "PayInDetail",
            Name = "INTERAC E-TRANSFER",
            EmailAddress = "ashishm.21190@gmail.com",
            SecretQa = "q691236367385579883992851",
            SecretAnswer = "a691236367385579883992851",
            ReferenceNumber = "reference_number8",
            PaymentMethod = "payment_method8",
            TransactionExpiry = "transaction_expiry2",
            QrCode = "qrCode0",
            GpayUri = "gpayUri2",
            PhonepeUri = "phonepeUri8",
            PaytmUri = "paytmUri4",
            IntentUri = "intentUri8",
            GeneratedLink = "generatedLink2",
            Instruction = "instruction2",
            PaymentUrl = "paymentUrl2",
            Script = "script2",
            Clabe = "clabe2",
            Beneficiary = "beneficiary0",
            Amount = "amount4",
            LinkExpiresOn = "linkExpiresOn0",
            CardExpiresOn = "cardExpiresOn2",
            SubStatus = "subStatus8",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        Balance = "balance0",
        Vab = "vab6",
        AuthKey = "authKey8",
        MethodExecutionTime = "methodExecutionTime8",
        Password = "password0",
        Salt = "salt8",
        NextCall = "nextCall2",
        NextUrl = "nextURL8",
        Descriptor = "descriptor8",
        CurrentTime = 1775047239,
        CustVerificationString = "custVerificationString0",
        Instructions = "instructions6",
        TrustScore = "trustScore0",
        TrustLevel = "trustLevel4",
        NoOfCustHits = "no_Of_Cust_Hits0",
        NoOfHits = "no_Of_Hits2",
        Referer = "referer8",
        ClientIp = "clientIp0",
        MerchantIp = "merchantIp4",
        IsS2S = "isS2s6",
        Otp = "otp4",
        UserDeviceId = "userDeviceId8",
        IsAllowed = "isAllowed4",
        LogoUrl = "logo_url4",
        TransactionExpireInMin = "transactionExpireInMin2",
        MandateReferenceId = "mandateReferenceId8",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    FxCurrency = "fx_Currency2",
    FxAmount = "fx_Amount4",
    Referer = "referer6",
    ClientIp = "95.217.22.130",
    MerchantIp = "95.217.22.130",
    TransFees = "transFees6",
    Mdr = "MDR8",
    RuleName = "Rule_Not_Applied",
    CascadeNum = "cascade_Num6",
    ConversionRiskFactorApplied = "conversionRiskFactorApplied4",
    FeesDeducted = 0,
    Signature = "signature2",
    PuId = "",
    UId = 0,
    AuthKey = "",
    CurrencyConversion = "currency_conversion2",
    SuccessCallback = "",
    FailureCallback = "",
    SuccessRedirect = "https://success.com",
    FailureRedirect = "https://failure.com",
    PendingRedirect = "https://pending.com",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

