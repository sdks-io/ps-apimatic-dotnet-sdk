
# Reject Payout with Remarks Request

*This model accepts additional fields of type object.*

## Structure

`RejectPayoutWithRemarksRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Remarks` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

RejectPayoutWithRemarksRequest rejectPayoutWithRemarksRequest = new RejectPayoutWithRemarksRequest
{
    Remarks = "Failed KYC verification",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

