
# Pay in Details 2

*This model accepts additional fields of type object.*

## Structure

`PayInDetails2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Type` | `string` | Required | - |
| `Name` | `string` | Required | - |
| `EmailAddress` | `string` | Required | - |
| `SecretQa` | `string` | Required | - |
| `SecretAnswer` | `string` | Required | - |
| `ReferenceNumber` | `string` | Required | - |
| `PaymentMethod` | `string` | Required | - |
| `TransactionExpiry` | `string` | Required | - |
| `QrCode` | `string` | Required | - |
| `GpayUri` | `string` | Required | - |
| `PhonepeUri` | `string` | Required | - |
| `PaytmUri` | `string` | Required | - |
| `IntentUri` | `string` | Required | - |
| `GeneratedLink` | `string` | Required | - |
| `Instruction` | `string` | Required | - |
| `PaymentUrl` | `string` | Required | - |
| `Script` | `string` | Required | - |
| `Clabe` | `string` | Required | - |
| `Beneficiary` | `string` | Required | - |
| `Amount` | `string` | Required | - |
| `LinkExpiresOn` | `string` | Required | - |
| `CardExpiresOn` | `string` | Required | - |
| `SubStatus` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

PayInDetails2 payInDetails2 = new PayInDetails2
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
};
```

