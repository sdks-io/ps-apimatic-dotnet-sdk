
# Pay in Details 4

*This model accepts additional fields of type object.*

## Structure

`PayInDetails4`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ReferenceNumber` | `string` | Required | - |
| `PaymentMethod` | `string` | Required | - |
| `TransactionExpiry` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

PayInDetails4 payInDetails4 = new PayInDetails4
{
    ReferenceNumber = "9350804722",
    PaymentMethod = "PAYATFAWRY",
    TransactionExpiry = "29 Jun 2024 05:39:59:054 +0000",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

