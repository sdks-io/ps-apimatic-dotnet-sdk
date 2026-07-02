
# Beneficiary Detail 5

*This model accepts additional fields of type object.*

## Structure

`BeneficiaryDetail5`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Upi` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

BeneficiaryDetail5 beneficiaryDetail5 = new BeneficiaryDetail5
{
    Upi = "alpha@bravo",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

