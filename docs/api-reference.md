# Create a ticket

`POST /v1/tickets`

Creates one ticket in the workspace associated with the API token. A successful request returns `201 Created`.

!!! warning "Illustrative endpoint"
    `api.supportflow.example` is a placeholder hostname. This request cannot be executed against a real SupportFlow service.

## Authentication

In this example contract, an administrator creates a token under **Settings → API tokens** with the `tickets:write` scope. Send the token in the `Authorization: Bearer <token>` header.

Treat tokens as secrets. Do not commit real tokens to a repository.

## Request body

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `subject` | string | Yes | Ticket title. 1–200 characters after trimming whitespace. |
| `description` | string | Yes | Issue details. 1–10,000 characters after trimming whitespace. |
| `priority` | string | No | `low`, `normal`, or `high`. Defaults to `normal`. |

## Example request

The multiline example uses Bash shell syntax.

```bash
curl --request POST 'https://api.supportflow.example/v1/tickets' \
  --header 'Authorization: Bearer YOUR_API_TOKEN' \
  --header 'Content-Type: application/json' \
  --data '{
    "subject": "Unable to reset password",
    "description": "The reset email has not arrived after 10 minutes.",
    "priority": "normal"
  }'
```

## Example response

**201 Created**

```json
{
  "id": "tkt_1042",
  "subject": "Unable to reset password",
  "description": "The reset email has not arrived after 10 minutes.",
  "priority": "normal",
  "status": "open",
  "created_at": "2026-12-15T10:30:00Z"
}
```

Store the returned `id` for tracking. Locate the ticket in the workspace to verify creation. The `created_at` timestamp uses UTC.

## Error response

```json
{
  "error": {
    "code": "validation_error",
    "message": "subject is required",
    "field": "subject"
  }
}
```

Validation errors include `field` when a specific request field is responsible. Malformed JSON errors, authentication errors, and authorization errors omit it.

| HTTP status | Error code | Meaning |
| --- | --- | --- |
| `400` | `validation_error` | Invalid JSON, missing required field, or unsupported value. |
| `401` | `unauthorized` | Missing, expired, or invalid token. |
| `403` | `forbidden` | Token lacks permission to create tickets. |

See [Troubleshooting](troubleshooting.md) for corrective actions.

!!! caution "Avoid duplicate tickets"
    If a request times out, check the workspace for a matching ticket before retrying. This example does not define idempotency, so repeated requests can create duplicates.
