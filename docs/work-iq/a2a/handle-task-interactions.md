---
title: Handle authentication and input requests in Work IQ A2A
description: Handle sign-in, confirmation, and additional input to resume paused Work IQ A2A tasks.
author: xu-shanshan
ms.author: xushanshan
ms.topic: how-to
ms.localizationpriority: medium
ms.date: 12/07/2026
---

# Handle authentication and input requests in Work IQ A2A

Work IQ A2A tasks can pause for sign-in, confirmation, or additional information. Present the interaction and return the user's response to the same task.

This article covers A2A 1.0 only. Use the [A2A JSON-RPC endpoint](overview.md) with `Authorization: Bearer {access-token}` and `A2A-Version: 1.0` on every request. Don't omit the version header.

## Recognize a paused task

Inspect `result.task.status.state` for `SendMessage`, `result.status.state` for `GetTask`, and `result.statusUpdate.status.state` for streaming status updates. Streaming task snapshots use `result.task.status.state`.

| State | Meaning | Interaction data key |
|---|---|---|
| `TASK_STATE_AUTH_REQUIRED` | Connected-service sign-in is required. | `auth-required` |
| `TASK_STATE_INPUT_REQUIRED` | Confirmation or input is required. | `input-required` |

These states mean waiting, not completion or failure. Display `status.message.parts` text; data parts with `mediaType: application/vnd.ms-workiq.interaction+json` determine the response format.

## Resume the paused checkpoint

Send `auth-response`, `confirmation-response`, or `user-input-response`. Resuming doesn't approve other actions.

Set `message.taskId` to the paused task's `id`; retain its returned `contextId`. Copy current `sourceRequestId` and `actionId`, not earlier identifiers. Don't replace operation parameters.

### Resume after sign-in

Connected-service sign-in appears in the task's `status`:

```json
{
  "state": "TASK_STATE_AUTH_REQUIRED",
  "message": {
    "role": "ROLE_AGENT",
    "messageId": "<pause-message-id>",
    "contextId": "<context-id>",
    "parts": [
      {
        "text": "Authentication is required to proceed."
      },
      {
        "mediaType": "application/vnd.ms-workiq.interaction+json",
        "data": {
          "auth-required": {
            "sourceRequestId": "<source-request-id>",
            "actionId": "<action-id>",
            "signInUrl": "https://example.com/sign-in"
          }
        }
      }
    ]
  }
}
```

Show `signInUrl`. After sign-in, send this request to the same endpoint with both headers:

```json
{
  "jsonrpc": "2.0",
  "id": "<new-request-id>",
  "method": "SendMessage",
  "params": {
    "message": {
      "role": "ROLE_USER",
      "messageId": "<new-message-id>",
      "taskId": "<paused-task-id>",
      "contextId": "<context-id>",
      "parts": [
        {
          "mediaType": "application/vnd.ms-workiq.interaction+json",
          "data": {
            "auth-response": {
              "sourceRequestId": "<source-request-id>",
              "actionId": "<action-id>",
              "status": "Complete"
            }
          }
        }
      ]
    }
  }
}
```

Send `Complete` only after sign-in; the service verifies authentication. Never include credentials. On failed/cancelled sign-in, don't send `Complete`: no failure/cancel response is supported. Leave the task paused or request `CancelTask`.

### Respond to confirmation or input requests

Inspect `input-required.type`. This illustrative streaming confirmation locates prompts and identifiers at `result.statusUpdate.status.message.parts`:

```json
{
  "jsonrpc": "2.0",
  "id": "<stream-request-id>",
  "result": {
    "statusUpdate": {
      "taskId": "<paused-task-id>",
      "contextId": "<context-id>",
      "status": {
        "state": "TASK_STATE_INPUT_REQUIRED",
        "message": {
          "role": "ROLE_AGENT",
          "messageId": "<pause-message-id>",
          "contextId": "<context-id>",
          "parts": [
            { "text": "Send this email?" },
            {
              "mediaType": "application/vnd.ms-workiq.interaction+json",
              "data": {
                "input-required": {
                  "type": "confirmation_required",
                  "prompt": "Send this email?",
                  "requestId": "<confirmation-request-id>",
                  "sourceRequestId": "<source-request-id>",
                  "actionId": "<action-id>"
                }
              }
            }
          ]
        }
      }
    }
  }
}
```

Send the confirmation to the same endpoint with both headers:

```json
{
  "jsonrpc": "2.0",
  "id": "<new-request-id>",
  "method": "SendMessage",
  "params": {
    "message": {
      "role": "ROLE_USER",
      "messageId": "<new-message-id>",
      "taskId": "<paused-task-id>",
      "contextId": "<context-id>",
      "parts": [
        {
          "mediaType": "application/vnd.ms-workiq.interaction+json",
          "data": {
            "confirmation-response": {
              "requestId": "<confirmation-request-id>",
              "sourceRequestId": "<source-request-id>",
              "actionId": "<action-id>",
              "confirmationOption": "Allow"
            }
          }
        }
      ]
    }
  }
}
```

Use `Allow` only for explicit approval, `Deny` for rejection. Plain text doesn't authorize actions. On dismissal, leave the task paused or request `CancelTask`. Optional `requestId` comes from this `input-required`; required `sourceRequestId` and `actionId` must uniquely identify one current confirmation. Respond individually.

Structured input's `status`:

```json
{
  "state": "TASK_STATE_INPUT_REQUIRED",
  "message": {
    "role": "ROLE_AGENT",
    "messageId": "<pause-message-id>",
    "contextId": "<context-id>",
    "parts": [
      { "text": "What name should I use?" },
      {
        "mediaType": "application/vnd.ms-workiq.interaction+json",
        "data": {
          "input-required": {
            "type": "user_input_required",
            "requiresContinuation": true,
            "sourceRequestId": "<source-request-id>",
            "actionId": "<action-id>",
            "inputFields": {
              "name": { "type": "String", "isRequired": true }
            }
          }
        }
      }
    ]
  }
}
```

Use `inputFields` names and string values satisfying their constraints:

```json
{
  "jsonrpc": "2.0",
  "id": "<new-request-id>",
  "method": "SendMessage",
  "params": {
    "message": {
      "role": "ROLE_USER",
      "messageId": "<new-message-id>",
      "taskId": "<paused-task-id>",
      "contextId": "<context-id>",
      "parts": [
        {
          "mediaType": "application/vnd.ms-workiq.interaction+json",
          "data": {
            "user-input-response": {
              "sourceRequestId": "<source-request-id>",
              "actionId": "<action-id>",
              "userAction": "Accept",
              "userInputs": {
                "name": "Ada"
              }
            }
          }
        }
      ]
    }
  }
}
```

`Accept` submits values; `Decline` declines the request; `Cancel` cancels the input interaction, not necessarily the task. For `Decline`/`Cancel`, omit `userInputs` or send `{}`; values aren't forwarded:

```json
{
  "jsonrpc": "2.0",
  "id": "<new-request-id>",
  "method": "SendMessage",
  "params": {
    "message": {
      "role": "ROLE_USER",
      "messageId": "<new-message-id>",
      "taskId": "<paused-task-id>",
      "contextId": "<context-id>",
      "parts": [
        {
          "mediaType": "application/vnd.ms-workiq.interaction+json",
          "data": {
            "user-input-response": {
              "sourceRequestId": "<source-request-id>",
              "actionId": "<action-id>",
              "userAction": "Cancel"
            }
          }
        }
      ]
    }
  }
}
```

Conversational input has no `sourceRequestId`, and `requiresContinuation` must be absent or `false`:

```json
{
  "state": "TASK_STATE_INPUT_REQUIRED",
  "message": {
    "role": "ROLE_AGENT",
    "messageId": "<pause-message-id>",
    "contextId": "<context-id>",
    "parts": [
      { "text": "Which meeting do you mean?" },
      {
        "mediaType": "application/vnd.ms-workiq.interaction+json",
        "data": {
          "input-required": {
            "type": "user_input_required"
          }
        }
      }
    ]
  }
}
```

Reply with text on the same task:

```json
{
  "jsonrpc": "2.0",
  "id": "<new-request-id>",
  "method": "SendMessage",
  "params": {
    "message": {
      "role": "ROLE_USER",
      "messageId": "<new-message-id>",
      "taskId": "<paused-task-id>",
      "contextId": "<context-id>",
      "parts": [{ "text": "The 2 PM meeting." }]
    }
  }
}
```

## Handle the next response

Check status: the task might run, pause again, or finish. Sending a response doesn't mean completion.

After timeout/disconnection, recover observations with `GetTask` or `SubscribeToTask`. Don't automatically resend: lost responses don't prove nonacceptance, and identifiers don't guarantee idempotent execution.

## Related content

- [Work IQ A2A overview](overview.md)
- [Work IQ A2A quickstart](quickstart.md)
