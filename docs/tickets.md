# Create and assign tickets

Create a ticket to track a customer request from submission to resolution.

!!! note "Sample product"
    These steps describe the fictional SupportFlow product. Interface labels and behavior are illustrative.

## Before you begin

- Sign in as an administrator or agent.
- Select the workspace in which you want to create the ticket.
- Ensure the intended assignee has accepted the workspace invitation.

## Create a ticket

1. Select **Tickets → New ticket**. ![Create ticket screen showing the subject, description, and priority fields](create-ticket.png)
2. Enter a short, specific Subject, such as Password-reset email not received.
3. In **Description**, explain what happened, what was expected, and any relevant error message.
4. Select **Priority**:

    | Priority | Example |
    | --- | --- |
    | Low | A general question that does not block work. |
    | Normal | An issue that needs investigation but has a workaround. |
    | High | A customer cannot complete an essential task. |

5. Select **Create ticket**.
6. Check the ticket details before selecting **Create ticket**.

**Expected result:** The ticket opens with a unique ID and status **Open**. Priority defaults to **Normal** if you do not select a value.

!!! warning "Protect sensitive information"
    Do not include passwords, API tokens, or unnecessary personal information in ticket descriptions or comments.

## Assign the ticket

1. Open the ticket.
2. Select an agent from **Assignee**.
3. Select **Save**.

**Verify:** The agent's name appears in the ticket details. The ticket remains **Open** until an agent changes its status.

If an agent is missing from the list, ask an administrator to check their workspace membership and invitation status.

## Example

| Field | Example value |
| --- | --- |
| Subject | Password-reset email not received |
| Description | Reset requested at 10:00 AM. No email received after ten minutes; spam folder checked. |
| Priority | Normal |

## Next step

[Track and resolve the ticket](resolve-tickets.md).
