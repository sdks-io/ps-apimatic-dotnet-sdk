
# Approve Payout with Remarks Request

*This model accepts additional fields of type object.*

## Structure

`ApprovePayoutWithRemarksRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Remarks` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using PaysecureApiDocumentationLive.Standard.Models;
using PaysecureApiDocumentationLive.Standard.Utilities;

ApprovePayoutWithRemarksRequest approvePayoutWithRemarksRequest = new ApprovePayoutWithRemarksRequest
{
    Remarks = "Verified against invoice #4821",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

