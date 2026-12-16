---
title: copilotUsageUser resource type
description: Describes a reporting user's activity for one Copilot package.
author: rrpb
ms.author: rabansa
ms.topic: reference
ms.date: 12/16/2026
ms.localizationpriority: medium
doc_type: resourcePageType
---

# copilotUsageUser resource type

Namespace: microsoft.graph

[!INCLUDE [beta-disclaimer](../../../includes/beta-disclaimer.md)]

Represents one reporting row in the **users** collection of [copilotAgentUserUsageReport](copilotagentuserusagereport.md). It isn't a directory user resource or an independently addressable item. All properties are computed and read-only.

## Methods

None.

## Properties

| Property | Type | Description |
|:---------|:-----|:------------|
| `displayName` | String | Source-provided display name. Nullable; populated only when `includeUserPrincipalName=true` and the source supplies a value. No directory enrichment is performed. |
| `lastActivityText` | String | Unchanged source last-activity text. Nullable; format and time zone aren't guaranteed. An empty string isn't normalized to null. |
| `metrics` | [copilotUsageMetric](copilotusagemetric.md) collection | All three measurements, ordered as invocations over 7 days, invocations over 30 days, and exceptions with an unreported window. Not nullable. Unavailable counts remain null; measured zero remains zero. |
| `userId` | String | User identifier in the usage report. Not nullable. Microsoft Graph doesn't verify that it matches a directory user. Reuse unchanged as `userid` on the [collection-bound agentUsage function](../copilotpackagedetail-agentusage.md). |
| `userPrincipalName` | String | Source-provided user principal name. Nullable; populated only when `includeUserPrincipalName=true` and the source supplies a value. |

The exception measurement has a null **reportingWindowDays** value. It isn't an inferred 7-day, 30-day, or lifetime interval. Name opt-in doesn't guarantee that either name is available.

## Relationships

None.

## JSON representation

The following representation shows property types, not an example response.

```json
{
  "@odata.type": "#microsoft.graph.copilotUsageUser",
  "userId": "String",
  "userPrincipalName": "String",
  "displayName": "String",
  "lastActivityText": "String",
  "metrics": [
    {
      "@odata.type": "microsoft.graph.copilotUsageMetric"
    }
  ]
}
```
