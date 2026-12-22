# Task 2: Manage account memberships

Use this guide to answer questions about membership permissions, invitations, and invitation issues.

For technical information and implementation guidance, see [Account memberships](https://docs.swan.io/topics/accounts/memberships/).

## Key takeaways

- Each account member has their own set of permissions.
- Only members with the membership management permission (`canManageAccountMembership`) can invite other members.
- The `InvitationSent` status doesn't confirm that the invitation email was delivered to the invited member.
- Use your Dashboard to identify membership issues before recommending a resolution.

## Understand membership permissions

A user can have different permissions on different accounts.

| **Permission** | **What the member can do** |
| --- | --- |
| View account (`canViewAccount`) | Access account details, transactions, and beneficiaries. |
| Manage beneficiaries (`canManageBeneficiaries`) | Add, remove, and mark beneficiaries as trusted. |
| Initiate payments (`canInitiatePayments`) | Send credit transfers to trusted beneficiaries. |
| Manage memberships (`canManageAccountMembership`) | Add members and manage their memberships. |
| Manage cards (`canManageCards`) | Manage their own cards. With the `canManageAccountMembership` permission, account members can also manage other members' cards. |

For example, an accountant might only need access to account statements, whereas a finance manager might also need to initiate payments.

### Cardholders without permissions

A member can have a card without having the permission to view the account (`canViewAccount`). They can still view their own card transaction history.

## Help users invite account members

The legal representative of an account or an account member with the `canManageAccountMembership` permission can invite users, but can only grant permissions that they already hold. Depending on your integration, they can send invitations through Swan's Web Banking interface or through your own interface by using Swan's API.

### Understand the invitation process

The following steps apply whether you invite account members through Swan's Web Banking interface or by using the API:

1. An account member with the `canManageAccountMembership` permission creates a membership for the invited user, and then selects their permissions.
2. The inviter provides consent, if required.
3. An invitation notification is sent to the invited member, depending on your integration.
4. The invited member opens the invitation link, signs in or signs up to Swan, and accepts the invitation.
5. Once Swan matches the user's information to their membership and the verification is complete, the member can access the account according to their permissions.

### Invite members through Web Banking

To create an invitation, direct users to **Web Banking** > **Members** > **+ New**.

For detailed instructions, share the [Add a member to your account](https://support.swan.io/hc/en-150/articles/17648698750877-Add-a-member-to-your-account) guide.

### Invite members through your partner interface

Guide users through your partner interface's invitation process. Direct API integrations require an additional action to send the invitation notification.

For implementation details, see the [Add a membership](https://docs.swan.io/topics/accounts/memberships/guide-add-one/) guide.

## Troubleshoot invitation issues

1. Go to **Dashboard** > **Data** > **Account memberships**.
2. Locate the affected membership.
3. Check the membership status to determine the next action.

| **Membership status** | **Action** |
| --- | --- |
| `ConsentPending` | Request the inviter to complete consent. If the invitation contains incorrect information, cancel it and create a new one through an appropriate account member. |
| `InvitationSent` | If the user hasn't received the invitation, check their email address and whether your integration triggered the notification. Ask a member with the `canManageAccountMembership` permission to [resend the invitation](https://docs.swan.io/topics/accounts/memberships/guide-resend-invitation), if supported by your interface. For direct API integrations, the daily resend limit is five per membership. |
| `BindingUserError` | Identify mismatches in the Dashboard, but you can't edit account membership information directly in the Dashboard. Depending on the error, either the invited member or an appropriate account member must take action. Refer to the [Troubleshoot user binding errors](https://docs.swan.io/topics/operations/guide-troubleshoot-binding-errors) guide. |
| `Disabled` | Check whether consent wasn't provided, the invitation expired before consent, or the invited member declined it. A disabled membership can't be restored. |

**Note**: An `Enabled` status indicates that the invitation process is complete and the member can use their membership according to their permissions.

## Contact Swan Support

Raise a [Swan Support request](https://partner-support.swan.io/hc/en-gb/requests/new) if any of the following issues occur:

- An invitation email delivery issue persists.
- A binding error remains after the legal representative corrects the mismatched information and provides consent.
- The membership remains in `BindingUserError` after the user completes identification and email verification.
- A binding error affects the legal representative's membership.

Include the following details in your request:

- Account ID and account membership ID
- Membership status and specific error types, if applicable
- Troubleshooting steps already taken
- Notification request ID (if available) for email delivery issues. For direct API integrations, request your technical team for the `notificationRequestId` if you can't access it.

## Editorial note

### What I chose to include

I approached this guide as a quick reference for partner support teams who need to find answers while assisting users.

I followed the writing style and content structure of Swan's existing Partner Operations guides, especially the [Troubleshoot user binding errors](https://docs.swan.io/topics/operations/guide-troubleshoot-binding-errors) guide.

I made the following editorial decisions:

- Included key takeaways to help readers quickly understand the most important information.
- Used tables to make membership permissions and troubleshooting actions easier to scan and compare.
- Retained permission identifiers and membership status names because support teams might see them in their partner interface or Dashboard.
- Covered both Web Banking and direct API integration scenarios without introducing technical implementation details.
- Added contextual links to conceptual documentation, developer guides, and Support Center articles to provide additional information without duplicating content.

### What I left out

Given the target audience and the scope of this guide, I deliberately excluded the following items:

- API mutations, authentication requirements, code samples, and webhooks
- Detailed country-specific membership requirements
- Advanced card permission combinations
- Detailed membership status transitions
- Account membership suspension and resumption procedures, because they fall outside the scope of invitation troubleshooting
- Individual binding error types and their resolution procedures, because they are already covered in the existing Partner Operations troubleshooting guide

My objective was to provide enough information for support teams to identify an issue, recommend an appropriate action, and determine when to escalate it.

### What I would validate before publishing

| **Area** | **Why validation is needed** | **What I would validate** | **Team** |
| --- | --- | --- | --- |
| Membership permissions | The [Account memberships overview](https://docs.swan.io/topics/accounts/memberships) and [Support Center article](https://support.swan.io/hc/en-150/articles/17648698750877-Add-a-member-to-your-account) describe payment initiation capabilities differently. | Confirm the exact actions that are permitted for the `canInitiatePayments` permission. | Product |
| Invitation notification troubleshooting |	The [Resend membership invitation notification](https://docs.swan.io/topics/accounts/memberships/guide-resend-invitation) guide explains how developers can obtain the `notificationRequestId`, but it doesn't explain how support agents can retrieve it. |	Confirm how support agents can verify notification requests and retrieve their IDs. |	Engineering and Support |
| Invitation failures | The documentation provides API-specific information about resending invitations, but it provides limited guidance for non-technical support teams. | Confirm how support agents can handle expired invitations, resend requests, and applicable resend limits. | Engineering and Support |
| Escalation criteria | This guide uses similar escalation instructions as specified in the [Troubleshoot user binding errors](https://docs.swan.io/topics/operations/guide-troubleshoot-binding-errors) guide. | Confirm that the escalation criteria and required request details align with the relevant support process for this guide. | Support |

Before publishing, I would also ask a partner support representative to use this guide to resolve a few representative customer queries. Their feedback would help me assess the guide's readability, usefulness, and completeness in a real support scenario.
