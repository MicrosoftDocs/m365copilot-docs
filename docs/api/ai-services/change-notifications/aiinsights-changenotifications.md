---
title: Get change notifications for Copilot AI insights using Microsoft Graph
description: Learn how to get change notifications for generated AI insights using Microsoft Graph, with or without resource data.
author: slava-tar
ms.author: vtarasov
ms.localizationpriority: high
ms.date: 12/01/2026
ms.topic: reference
doc_type: conceptualPageType
---

# Get change notifications for Copilot AI insights using Microsoft Graph

<!-- markdownlint-disable MD024 -->
<!-- cSpell:ignore slava vtarasov -->

Change notifications enable you to subscribe to Copilot [AI insights](../meeting-insights/callaiinsight-get.md). You can receive notifications whenever an AI-generated summary is available for a recorded meeting. This eliminates the need to continuously poll the AI insights API and wait for the summary to be ready. You can also get the resource data in the notifications, which allows you to avoid calling the API to get the AI insights content.

> [!NOTE]
> If you request a subscription `expirationDateTime` that is more than one hour in the future, you must subscribe to lifecycle notifications by including a `lifecycleNotificationUrl` property in your subscription request; otherwise, your subscription request fails with the following error message: `lifecycleNotificationUrl is a required property for subscription creation on this resource when the expirationDateTime value is set to greater than 1 hour`.

## Subscription requirements

When you [create a subscription](/graph/api/subscription-post-subscriptions) for AI insights:

- Set `changeType` to `created`. The `updated` and `deleted` change types aren't supported.
- Set `expirationDateTime` to no more than 4,320 minutes (three days) from the time you create or renew the subscription. To continue receiving notifications, [renew the subscription](/graph/api/subscription-update) before it expires.
- Set `lifecycleNotificationUrl` to receive [lifecycle notifications](/graph/change-notifications-lifecycle-events), such as `reauthorizationRequired`, that help you keep your subscription active.
- If you use delegated permission, the `{user-id}` in the resource path must be the signed-in user.

You can create subscriptions for AI insights on both the `v1.0` and `beta` endpoints.

## Subscribe to Copilot AI insights for a particular user

To get notifications for Copilot AI insights of a meeting that a particular user is part of, subscribe to `/copilot/users/{user-id}/onlineMeetings/getAllAiInsights`. This resource supports including resource data in the notification.

### Permissions

| Permission type                        | Permissions (from least to most privileged) |
|:---------------------------------------|:--------------------------------------------|
| Delegated (work or school account)     | OnlineMeetingAiInsight.Read.All             |
| Delegated (personal Microsoft account) | Not supported.                              |
| Application                            | OnlineMeetingAiInsight.Read.All             |

### Licensing requirements

To access this change notification resource, the user in the resource path must have a [Microsoft 365 Copilot](https://www.microsoft.com/en-us/microsoft-365/copilot) license.

### Example: Subscribe to Copilot AI insights for a particular user

```http
POST https://graph.microsoft.com/v1.0/subscriptions
Content-Type: application/json

{
  "changeType": "created",
  "notificationUrl": "https://webhook.azurewebsites.net/api/resourceNotifications",
  "lifecycleNotificationUrl": "https://webhook.azurewebsites.net/api/lifecycleNotifications",
  "resource": "/copilot/users/{user-id}/onlineMeetings/getAllAiInsights",
  "includeResourceData": true,
  "encryptionCertificate": "{base64encodedCertificate}",
  "encryptionCertificateId": "{customId}",
  "expirationDateTime": "2026-01-02T11:00:00.0000000Z",
  "clientState": "{secretClientState}"
}
```

## Subscribe to Copilot AI insights for a particular meeting

To get notifications for Copilot AI insights for a particular meeting, subscribe to `/copilot/users/{user-id}/onlineMeetings/{online-meeting-id}/aiInsights`. This resource supports including resource data in the notification.

### Permissions

| Permission type                        | Permissions (from least to most privileged) |
|:---------------------------------------|:--------------------------------------------|
| Delegated (work or school account)     | OnlineMeetingAiInsight.Read.All             |
| Delegated (personal Microsoft account) | Not supported.                              |
| Application                            | OnlineMeetingAiInsight.Read.All             |

### Licensing requirements

To access this change notification resource, the user in the resource path must have a [Microsoft 365 Copilot](https://www.microsoft.com/en-us/microsoft-365/copilot) license.

### Example: Subscribe to Copilot AI insights for a particular meeting

```http
POST https://graph.microsoft.com/v1.0/subscriptions
Content-Type: application/json

{
  "changeType": "created",
  "notificationUrl": "https://webhook.azurewebsites.net/api/resourceNotifications",
  "lifecycleNotificationUrl": "https://webhook.azurewebsites.net/api/lifecycleNotifications",
  "resource": "/copilot/users/{user-id}/onlineMeetings/{online-meeting-id}/aiInsights",
  "includeResourceData": true,
  "encryptionCertificate": "{base64encodedCertificate}",
  "encryptionCertificateId": "{customId}",
  "expirationDateTime": "2026-01-02T11:00:00.0000000Z",
  "clientState": "{secretClientState}"
}
```

## Notifications with resource data

To get notifications with resource data, set `includeResourceData` to `true` and provide the `encryptionCertificate` and `encryptionCertificateId` properties when you create the subscription. Before you create the subscription, [configure application access](/graph/change-notifications-with-resource-data#application-configuration-for-notifications) for your app's service principal; otherwise, the notifications contain a `null` validation token.

For notifications with resource data, the payload looks like the following. The IDs in the example have been shortened for readability.

```json
{
  "value": [
    {
      "subscriptionId": "10493aa0...",
      "changeType": "created",
      "clientState": "<<--SpecifiedClientState-->>",
      "subscriptionExpirationDateTime": "2026-01-02T10:30:34.9097561-08:00",
      "resource": "copilot/users/b935e675.../onlineMeetings/YTc3OT.../aiInsights/Z2HWbT...",
      "resourceData": {
        "id": "Z2HWbT...",
        "@odata.type": "#Microsoft.Graph.callAiInsight",
        "@odata.id": "copilot/users/b935e675.../onlineMeetings/YTc3OT.../aiInsights/Z2HWbT..."
      },
      "encryptedContent": {
        "data": "<<--EncryptedContent-->>",
        "dataSignature": "<<--HMAC-SHA256HashOfTheEncryptedContent-->>",
        "dataKey": "<<--EncryptedDataKeyUsedForEncryptingContent-->>",
        "encryptionCertificateId": "<<--IdOfTheCertificateUsedForEncryptingDataKey-->>",
        "encryptionCertificateThumbprint": "<<--ThumbprintOfTheCertificateUsedForEncryptingDataKey-->>"
      },
      "tenantId": "<<--TenantForWhichNotificationWasSent-->>"
    }
  ],
  "validationTokens": [
    "<<--ValidationTokens-->>"
  ]
}
```

For details about how to validate tokens and decrypt the payload, see [Set up change notifications that include resource data](/graph/change-notifications-with-resource-data).

The decrypted notification payload looks like the following. The payload conforms to the [callAiInsight](../meeting-insights/resources/callaiinsight.md) schema and contains the same properties that the [Get callAiInsight](../meeting-insights/callaiinsight-get.md) API returns. As with that API, the `viewpoint` property is specific to the user in the resource path. The payload also includes the `recapUrl` property, a link that opens the meeting recap in Teams; if the link can't be generated, `recapUrl` isn't included.

```json
{
  "id": "Z2HWbT...",
  "callId": "97d0b...",
  "contentCorrelationId": "fb7aa...",
  "createdDateTime": "2025-12-08T05:41:31Z",
  "endDateTime": "2025-12-08T05:41:31Z",
  "meetingNotes": [
    {
      "title": "Introducing Project Objectives and Key Stakeholders",
      "text": "The stakeholders present included representatives from each department involved in the project, ensuring alignment and clear communication channels from the start.",
      "subpoints": [
        {
          "title": "Discussion on action items",
          "text": "Action items were assigned to team members, and a follow-up meeting schedule was established."
        }
      ]
    }
  ],
  "actionItems": [
    {
      "title": "Project Timeline Finalization",
      "text": "Review and finalize the project timeline to ensure alignment with stakeholder expectations and resource availability.",
      "ownerDisplayName": "Bella Smith"
    }
  ],
  "viewpoint": {
    "mentionEvents": [
      {
        "eventDateTime": "2025-12-08T05:30:00Z",
        "transcriptUtterance": "We need to get approval from Sarah Johnson before proceeding with the budget allocation.",
        "speaker": {
          "application": null,
          "device": null,
          "user": {
            "@odata.type": "#microsoft.graph.teamworkUserIdentity",
            "id": "9a760...",
            "displayName": "John Smith",
            "userIdentityType": "aadUser",
            "tenantId": "d1aeb..."
          }
        }
      }
    ]
  },
  "recapUrl": "https://teams.microsoft.com/l/meetingrecap?driveId=b!Dx3...&driveItemId=01QFW...&callId=97d0b...&contentCorrelationId=fb7aa...&recapType=ODSPTranscript"
}
```

## Notifications without resource data

Notifications without resource data give you enough information to make GET calls to get the AI insights content. Subscriptions for notifications without resource data set `includeResourceData` to `false` and don't require an encryption certificate (because Microsoft Graph doesn't send the actual resource data).

The following payload describes the information sent for notifications without resource data. This payload indicates that a new AI summary has been generated. The IDs in the example have been shortened for readability.

```json
{
  "subscriptionId": "10493aa0...",
  "changeType": "created",
  "clientState": "<<--SpecifiedClientState-->>",
  "subscriptionExpirationDateTime": "2026-01-02T10:30:34.9097561-08:00",
  "resource": "copilot/users/b935e675.../onlineMeetings/YTc3OT.../aiInsights/Z2HWbT...",
  "resourceData": {
    "id": "Z2HWbT...",
    "@odata.type": "#Microsoft.Graph.callAiInsight",
    "@odata.id": "copilot/users/b935e675.../onlineMeetings/YTc3OT.../aiInsights/Z2HWbT..."
  }
}
```

To get the meeting notes, action items, and mentions, call the [Get callAiInsight](../meeting-insights/callaiinsight-get.md) API with the `id` from `resourceData`.

## Related content

- [Microsoft Graph change notifications](/graph/change-notifications-overview)
- [Set up change notifications that include resource data](/graph/change-notifications-with-resource-data)
