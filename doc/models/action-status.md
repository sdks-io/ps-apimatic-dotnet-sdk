
# Action Status

*This model accepts additional fields of type object.*

## Structure

`ActionStatus`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Type` | `string` | Required | - |
| `Message` | `string` | Required | - |
| `ActualMessage` | `string` | Required | - |
| `MerchantName` | `string` | Required | - |
| `Code` | `string` | Required | - |
| `Status` | `string` | Required | - |
| `CallbackUrl` | `string` | Required | - |
| `Method` | `string` | Required | - |
| `BeneficiaryId` | `string` | Required | - |
| `ProfileId` | `string` | Required | - |
| `PayInBankDetail` | `string` | Required | - |
| `PixPayload` | `string` | Required | - |
| `PayInDetails` | [`PayInDetails2`](../../doc/models/pay-in-details-2.md) | Required | - |
| `Balance` | `string` | Required | - |
| `Vab` | `string` | Required | - |
| `AuthKey` | `string` | Required | - |
| `MethodExecutionTime` | `string` | Required | - |
| `Password` | `string` | Required | - |
| `Salt` | `string` | Required | - |
| `NextCall` | `string` | Required | - |
| `NextUrl` | `string` | Required | - |
| `Descriptor` | `string` | Required | - |
| `CurrentTime` | `int` | Required | - |
| `CustVerificationString` | `string` | Required | - |
| `Instructions` | `string` | Required | - |
| `TrustScore` | `string` | Required | - |
| `TrustLevel` | `string` | Required | - |
| `NoOfCustHits` | `string` | Required | - |
| `NoOfHits` | `string` | Required | - |
| `Referer` | `string` | Required | - |
| `ClientIp` | `string` | Required | - |
| `MerchantIp` | `string` | Required | - |
| `IsS2S` | `string` | Required | - |
| `Otp` | `string` | Required | - |
| `UserDeviceId` | `string` | Required | - |
| `IsAllowed` | `string` | Required | - |
| `LogoUrl` | `string` | Required | - |
| `TransactionExpireInMin` | `string` | Required | - |
| `MandateReferenceId` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

ActionStatus actionStatus = new ActionStatus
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
};
```

