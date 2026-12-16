---
title: copilotUsageMetric resource type
description: Describes a source-reported activity count and its reporting window.
author: rrpb
ms.author: rabansa
ms.topic: reference
ms.date: 12/16/2026
ms.localizationpriority: medium
doc_type: resourcePageType
---

# copilotUsageMetric resource type

Namespace: microsoft.graph

[!INCLUDE [beta-disclaimer](../../../includes/beta-disclaimer.md)]

Represents one computed measurement in the **metrics** collection of [copilotUsageUser](copilotusageuser.md) or [copilotUsageAgent](copilotusageagent.md). All properties are read-only.

Unavailable counts are distinct from measured zero. An unreported window doesn't mean a lifetime total.

## Methods

None.

## Properties

| Property | Type | Description |
|:---------|:-----|:------------|
| `name` | [copilotUsageMetricName](#copilotusagemetricname-enumeration) | Measurement kind. Not nullable. |
| `reportingWindowDays` | Int32 | Source reporting interval in days, currently 7 or 30. Nullable. Null means the interval isn't reported, as for user exception counts. |
| `value` | Int64 | Activity count. Nullable. Null means unavailable, not zero. |

### copilotUsageMetricName enumeration

| Value | Description |
|:-------|:------------|
| `invocations` | Invocation count for the specified source reporting window. |
| `sessions` | Session count for the specified source reporting window. |
| `exceptions` | Exception count; an interval is present only when supplied by the source. |
| `unknownFutureValue` | Evolvable enumeration sentinel. Don't use it as a request selector. |

These values identify returned measurements; you can't use them to select metrics in a request.

## Relationships

None.

## JSON representation

The following representation shows property types, not an example response.

```json
{
  "@odata.type": "#microsoft.graph.copilotUsageMetric",
  "name": "String",
  "value": "Int64",
  "reportingWindowDays": "Int32"
}
```
