# Roles and permissions

SupportFlow uses workspace roles to determine which actions a member can perform. This table defines the illustrative permission model used throughout this guide.

| Action | Administrator | Agent |
| --- | --- | --- |
| Create a workspace | Yes | No |
| Invite workspace members | Yes | No |
| Create tickets | Yes | Yes |
| Assign tickets to workspace agents | Yes | Yes |
| Add internal comments | Yes | Yes |
| Change status or reopen tickets | Yes | Yes |
| Create API tokens | Yes | No |

## Invite an agent

Follow [Set up a workspace](getting-started.md). The invited person must accept the invitation before appearing in the assignee list.

## Request additional access

Contact a workspace administrator and explain which task you need to perform. Do not share another user's credentials or API token.

## API access

API permission is also controlled by the token's scope. Creating a ticket requires `tickets:write`; see [API reference](api-reference.md).
