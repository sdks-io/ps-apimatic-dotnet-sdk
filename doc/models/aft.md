
# Aft

*This model accepts additional fields of type object.*

## Structure

`Aft`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountOwnerAddress1` | `string` | Required | - |
| `AccountOwnerAddress2` | `string` | Required | - |
| `AccountOwnerStreet` | `string` | Required | - |
| `AccountOwnerPostalCode` | `string` | Required | - |
| `AccountOwnerCity` | `string` | Required | - |
| `AccountOwnerCountry` | `string` | Required | - |
| `MerchantPostalCode` | `string` | Required | - |
| `MerchantState` | `string` | Required | - |
| `AcceptorLegalName` | `string` | Required | - |
| `SenderAddress` | `string` | Required | - |
| `SenderCity` | `string` | Required | - |
| `SenderState` | `string` | Required | - |
| `SenderCountry` | `string` | Required | - |
| `SenderName` | `string` | Required | - |
| `SenderAccountNumber` | `string` | Required | - |
| `RecipientName` | `string` | Required | - |
| `Bai` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

Aft aft = new Aft
{
    AccountOwnerAddress1 = "test",
    AccountOwnerAddress2 = "test",
    AccountOwnerStreet = "test",
    AccountOwnerPostalCode = "123",
    AccountOwnerCity = "test",
    AccountOwnerCountry = "UK",
    MerchantPostalCode = "123",
    MerchantState = "FRA",
    AcceptorLegalName = "test",
    SenderAddress = "test",
    SenderCity = "test",
    SenderState = "RJ",
    SenderCountry = "FRA",
    SenderName = "test",
    SenderAccountNumber = "test",
    RecipientName = "test",
    Bai = "AA",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

