---
title: copilotAgentUserUsageReport resource type
description: Describes one page of source user activity for a Copilot package.
author: rrpb
ms.author: rabansa
ms.topic: reference
ms.date: 12/16/2026
ms.localizationpriority: medium
doc_type: resourcePageType
---

# copilotAgentUserUsageReport resource type

Namespace: microsoft.graph

[!INCLUDE [beta-disclaimer](../../../includes/beta-disclaimer.md)]

Represents one page of user activity returned by the [package-bound agentUsage function](../copilotpackagedetail-agentusage.md) at `/beta/copilot/admin/catalog/packages/{id}/agentUsage`.

Inherits from [copilotUsageReport](copilotusagereport.md). This closed complex value has no independent ID, key, or item route. All properties are computed and read-only.

## Methods

None.

## Properties

| Property | Type | Description |
|:---------|:-----|:------------|
| `nextPageToken` | String | Compatibility cursor bound to the report type, package, name option, and exact effective page size. Nullable; null marks completion. Token-only callers send it unchanged as the URL-encoded `pageToken` with the same options. |
| `reportType` | [copilotUsageReportType](copilotusagereport.md#copilotusagereporttype-enumeration) | Inherited from **copilotUsageReport**. Not nullable; `agentUsers` for this known report type. |
| `users` | [copilotUsageUser](copilotusageuser.md) collection | Current page of reporting rows. Not nullable. An empty collection alone doesn't mean completion. |

### Continuation annotation

Use `users@odata.nextLink` on the containing report to retrieve the next page. It isn't an additional structural property. Partial pages, including empty partial pages, carry an absolute URL to the next package `agentUsage` request on the same Microsoft Graph endpoint. The link preserves the API version, package identifier, query options, and page size. Final pages omit it.

Follow the returned URL unchanged. Where the link and **nextPageToken** are both present, they describe the same next request. Don't interpret or reuse a cursor in another context.

For more information on paging, see [Continue a package report](../copilotpackagedetail-agentusage.md#continue-a-package-report).

## Relationships

None.

## JSON representation

The following representation shows structural property types. Conditional instance annotations aren't structural properties.

```json
{
  "@odata.type": "#microsoft.graph.copilotAgentUserUsageReport",
  "reportType": "String",
  "users": [
    {
      "@odata.type": "microsoft.graph.copilotUsageUser"
    }
  ],
  "nextPageToken": "String"
}
```
