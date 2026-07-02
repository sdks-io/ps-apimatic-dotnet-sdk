
# Extra Param 26

*This model accepts additional fields of type object.*

## Structure

`ExtraParam26`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Aft` | [`Aft`](../../doc/models/aft.md) | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

ExtraParam26 extraParam26 = new ExtraParam26
{
    Aft = new Aft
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
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

