---
title: copilotUserAgentUsageReport resource type
description: Describes unpaged agent activity for one reporting user.
author: rrpb
ms.author: rabansa
ms.topic: reference
ms.date: 12/15/2026
ms.localizationpriority: medium
doc_type: resourcePageType
---

# copilotUserAgentUsageReport resource type

Namespace: microsoft.graph

[!INCLUDE [beta-disclaimer](../../../includes/beta-disclaimer.md)]

Represents agent activity returned by the [collection-bound agentUsage function](../copilotpackagedetail-agentusage.md) at `/beta/copilot/admin/catalog/packages/agentUsage?userid={reportingUserId}`.

Inherits from [copilotUsageReport](copilotusagereport.md). This closed complex value has no independent ID, key, or item route. All properties are computed and read-only.

The report is unpaged and has no cursor property. It retains duplicate reporting identifiers and rows with unresolved package identifiers. It isn't a directory relationship, tenant-wide aggregate, assignment list, or installed-package inventory.

## Methods

None.

## Properties

| Property | Type | Description |
|:---------|:-----|:------------|
| `agents` | [copilotUsageAgent](copilotusageagent.md) collection | Source agent activity rows for the reporting user selected by the required custom `userid` query option. Not nullable. |
| `reportType` | [copilotUsageReportType](copilotusagereport.md#copilotusagereporttype-enumeration) | Inherited from **copilotUsageReport**. Not nullable; `userAgents` for this known report type. |

Reuse a reporting **userId** from [copilotUsageUser](copilotusageuser.md). GUID syntax doesn't prove directory existence. A missing `userid` is invalid, not an all-tenant fallback. Source order is retained without a uniqueness or stable-order guarantee.

## Relationships

None.

## JSON representation

The following representation shows property types, not an example response.

```json
{
  "@odata.type": "#microsoft.graph.copilotUserAgentUsageReport",
  "reportType": "String",
  "agents": [
    {
      "@odata.type": "microsoft.graph.copilotUsageAgent"
    }
  ]
}
```
