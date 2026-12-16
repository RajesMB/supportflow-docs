# Troubleshooting

| Symptom | Likely cause | Action |
| --- | --- | --- |
| Invitation not received | Incorrect address or email filtering. | Verify the address, check spam, and resend from **Members**. |
| `400 validation_error` | Invalid JSON, missing required field, or unsupported value. | Check the error message and compare the payload with the [request fields](api-reference.md#request-body). |
| `401 unauthorized` | Missing, expired, or invalid token. | Check the Bearer header and replace the token if needed. |
| `403 forbidden` | Token lacks permission. | Ask an administrator for a token with `tickets:write` scope for the correct workspace. |
| Request times out | The client did not receive a response. | Check the workspace for an existing ticket before retrying. |

## Collect details for escalation

Record the time, HTTP status, error code, and steps to reproduce the issue. Remove authorization headers, tokens, and personal data before sharing logs.
