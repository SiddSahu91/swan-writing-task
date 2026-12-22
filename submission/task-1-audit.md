# Task 1: Documentation audit

For this task, I analyzed the following three Swan guides:

- [Account memberships](https://docs.swan.io/topics/accounts/memberships)
- [Add a membership](https://docs.swan.io/topics/accounts/memberships/guide-add-one)
- [Fix a user binding error](https://docs.swan.io/topics/accounts/memberships/guide-fix-binding-error)

After reviewing the guides, I've described my top five suggestions to improve the docs, one area that I'll leave as-is, and a few additional observations across the Swan doc set.

## Priority 1 (Account memberships) - Simplify the overview content and real-life example

**Guide**: [Account memberships](https://docs.swan.io/topics/accounts/memberships)

**Section**: Opening definition and Overview

### Observation

As someone who is new to Swan, I found the overview section a bit vague w.r.t. the concept of account memberships. We can provide a more direct and clearer explanation for an account membership and the person who holds that membership.

There’s also a grammatical error in the introduction: “accounts members.”

The real-life example is relatable, but the second sentence feels slightly repetitive and focuses more on assigning roles than explaining their practical significance.

### Recommended changes

My suggestion is to replace the opening definition, first overview paragraph, and real-world example with the following content:

An account membership defines what a Swan user can view in an account and the actions they can perform on that account.

**Overview**

A Swan user who completes [account onboarding](https://docs.swan.io/topics/onboarding/) becomes the account's first member and legal representative.

Every Swan account has at least one account member: the legal representative. They can invite other Swan users and grant them specific permissions.

Unlike [account holders](https://docs.swan.io/topics/onboarding/account-holders/), account members can be located anywhere in the world.

**Example: Share account access with a family member**

A grandparent wants their grandchild to use their account to buy groceries. The grandparent is both the legal representative and an account member. They can invite their grandchild to become an account member and then grant them the appropriate permissions to make purchases.

### Why this is my first priority

This overview page establishes a reader's understanding of the account memberships concept. A concise, plain-language definition makes the subsequent explanations of invitations, permissions, and membership statuses easier to understand.

**Validation**: Before making these changes, I’ll confirm with a fellow tech writer and relevant product manager that the simplified description preserves the original distinction between the account holder, legal representative, and account member without introducing unintended generalizations.

## Priority 2 - Improve contextual navigation across doc assets

### Observation

Swan's documentation effectively separates conceptual information, partnership requirements, implementation guides, and API reference content. However, readers occasionally need to navigate between these resources independently to understand a complete workflow.

The [Consent](https://docs.swan.io/topics/users/consent/) overview provides an effective existing pattern by connecting regulatory responsibilities, product behavior, implementation guidance, and individual API operations.

### Recommended changes

We can extend this pattern to the account membership docs by introducing contextual, bidirectional links at relevant points in a reader's journey.

For example, connect country-specific membership requirements to the Partnership country coverage page, membership statuses to their corresponding resolution guides, and mutation names in procedural guides to their API reference pages.

#### Change 1: Improve navigation from the conceptual overview

**Guide**: [Account memberships](https://docs.swan.io/topics/accounts/memberships/)

**Placement**: Immediately before the [country requirements for account memberships](https://docs.swan.io/topics/accounts/memberships/#country-req) table

##### Recommended changes

Account membership requirements depend on the account's IBAN country, the member's country of residence, and the permissions assigned to the member.

For more information about account availability and supported features by country, refer to the [Country coverage](https://docs.swan.io/partnership/overview/country-coverage/) guide.

If you want to implement account memberships by using the API, review the following country requirements and then refer to the [Add a membership](https://docs.swan.io/topics/accounts/memberships/guide-add-one/) guide.

##### Why this improves the content

A product manager evaluating Swan's availability in Germany can navigate to Partnership documentation without needing to interpret a table of API fields. A developer can continue reading the requirements and then proceed directly to implementation.

#### Change 2: Connect the procedural guide to the API Reference

**Guide**: [Add a membership](https://docs.swan.io/topics/accounts/memberships/guide-add-one)

**Placement**: Step 1 and Step 2 sections

##### Recommended changes

In the [Step 1: Add the account membership](https://docs.swan.io/topics/accounts/memberships/guide-add-one#api-add) section, replace the existing opening instruction with the following content:

1. Call the [`addAccountMembership`](https://api-reference.swan.io/mutations/add-account-membership/) mutation. Refer to the API Reference for the supported input fields and response types.

At the start of the [Step 2: Get consent to add member](https://docs.swan.io/topics/accounts/memberships/guide-add-one#get-consent) section, add the following content:

When consent is required, the inviter must approve the membership creation before the invitation can proceed.

To understand the consent process and how Swan handles user authentication, refer to the [Consent](https://docs.swan.io/topics/users/consent/) guide.

##### Why this improves the content

The guide currently names the mutation and provides a code example. Linking the mutation directly to its reference page would enable developers to investigate individual fields without searching for the operation separately. And adding a link to the Consent guide would provide relevant details to developers.

#### Change 3: Create a two-way connection between support and developer docs

**Guide**: [Fix a user binding error](https://docs.swan.io/topics/accounts/memberships/guide-fix-binding-error)

**Placement**: Introduction

##### Recommended changes

A user binding error occurs when Swan can’t match or verify an invited account member's information.

Use this guide to resolve binding errors by using the API.

To help a user resolve a binding error through your partner interface or Web Banking, refer to the [Troubleshoot user binding errors](https://docs.swan.io/topics/operations/guide-troubleshoot-binding-errors/) guide.

##### Why this improves the content

Swan's Partner Operations guide already links to the technical guide. Adding the reverse link would help readers who initially land on the developer documentation find a more appropriate troubleshooting resource.

### Why this is my second priority

Readers navigate to Swan’s doc set with different objectives and varying levels of technical knowledge. Contextual links help product managers understand business requirements, support teams identify resolution paths, and developers access implementation details without unnecessary searching.

This approach also promotes content reuse by directing readers to authoritative sources, rather than duplicating information across doc assets.

**Validation**: I would verify all link destinations and section anchors, check whether reciprocal links already exist, and review the proposed links with a fellow tech writer.

## Priority 3 (Account memberships) - Improve the readability and accessibility of the card permissions matrix

**Guide**: [Account memberships](https://docs.swan.io/topics/accounts/memberships)

**Section**: [Managing cards](https://docs.swan.io/topics/accounts/memberships/#permissions-cards)

### Observation

The existing permissions matrix combines two membership management scenarios, three card management permission values, and four card-related actions into a single table. Readers must interpret multiple Boolean values and symbols simultaneously.

Additionally, the default behavior of `canManageCards` is documented under [Country requirements for account memberships > Detailed optional and conditional requirements > Membership permissions](https://docs.swan.io/topics/accounts/memberships/#membership-permissions), rather than alongside the card permissions matrix.

Readers must navigate to a separate section to understand the behavior of the **canManageCards = not provided** column. Explaining this default behavior immediately before the permissions matrix would make the tables more self-contained and easier to interpret.

Furthermore, the dash (`—`) symbol that's used in the table isn't defined in the legend.

### Recommended changes

**Managing cards**

An account member's ability to manage cards depends on the following two membership permissions:

- `canManageCards`: Determines whether the member can manage cards.
- `canManageAccountMembership`: Determines whether the member can manage other account memberships. Combined with the `canManageCards` permission, it also allows a member to manage cards for other members.

If `canManageCards` isn't specified, then it inherits the value of the `canManageAccountMembership` permission.

The following tables show which card-related actions are available based on these permission combinations.

**Note**: The column headings represent the value of the `canManageCards` permission.

**Members with the membership management permission**

```
canManageAccountMembership = true
```

| **Card management action** | **Granted (`true`)** | **Not granted (`false`)** | **Not specified** |
| --- | --- | --- | --- |
| View, add, and update own cards | Yes | No | Yes |
| View, add, and update cards for other members | Yes | No | Yes |
| View own cards only | — | Yes | — |
| Print a physical card from an existing virtual card | — | Yes | — |

**Members without the membership management permission**

```
canManageAccountMembership = false
```

| **Card management action** | **Granted (`true`)** | **Not granted (`false`)** | **Not specified** |
| --- | --- | --- | --- |
| View, add, and update own cards | Yes | No | No |
| View, add, and update cards for other members | No | No | No |
| View own cards only | — | Yes | Yes |
| Print a physical card from an existing virtual card | — | Yes | Yes |

**Note:** Cardholders can view their own transaction history even if they haven't been granted any membership permissions, including `canViewAccount`.

For more information about card management capabilities, refer to the [Cards overview](https://docs.swan.io/topics/cards/) guide. To change an existing member's permissions, follow the [Update a membership](https://docs.swan.io/topics/accounts/memberships/guide-update/) guide.

### Why this is my third priority

Users typically consult permission matrices to answer a specific question, rather than read the entire section sequentially. Grouping information by the membership management permission makes it easier to identify the relevant scenario and understand which actions are available.

The suggested content updates and revised structure also support both developers and non-technical readers by providing more helpful context about managing cards.

**Validation**: Before publishing, I would like to confirm the intended meaning of the dash (`—`) symbol with the Product team and validate the table headings for accessibility with a fellow tech writer.

## Priority 4 (Fix a user binding error) - Show error identification before resolution steps

**Guide**: [Fix a user binding error](https://docs.swan.io/topics/accounts/memberships/guide-fix-binding-error)

**Sections**: Who can fix binding errors, Guide, Mutation, Causes of a user binding error

### Observation

The current guide presents the resolution procedure and mutation example before the table that explains individual binding errors and their causes.

However, readers typically need to identify the information responsible for the error before updating the membership. This requires them to navigate further down the page and then return to the procedure.

### Recommended changes

Reorganize these existing sections to follow a logical troubleshooting journey:

1. [Identify the binding error](https://docs.swan.io/topics/accounts/memberships/guide-fix-binding-error#causes)
2. [Determine who can resolve the error (including the Prerequisites)](https://docs.swan.io/topics/accounts/memberships/guide-fix-binding-error#who-can-fix)
3. [Resolve the binding error](https://docs.swan.io/topics/accounts/memberships/guide-fix-binding-error#guide)
4. [Mutation](https://docs.swan.io/topics/accounts/memberships/guide-fix-binding-error#mutation)

### Why this is my fourth priority

Users typically consult troubleshooting documentation when they are already experiencing a problem. Presenting diagnostic information before resolution steps reduces unnecessary navigation and helps users find the appropriate solution faster.

I assigned this a lower priority because the required information is already available. The improvement primarily reduces navigation effort and makes the troubleshooting workflow more intuitive.

**Validation**: I would review the proposed troubleshooting sequence with the Support team and confirm with them whether we need to retain all existing prerequisites and resolution instructions.

## Priority 5 (Add a membership) - Improve the introduction and prerequisites

**Guide**: [Add a membership](https://docs.swan.io/topics/accounts/memberships/guide-add-one)

**Section**: Introduction and Prerequisites

### Observation

The introduction suggests that the guide covers both API and Web Banking methods. However, the subsequent instructions are exclusively API-oriented.

Additionally, the prerequisite about membership management permission is repeated in consecutive paragraphs. The guide could also direct readers to country-specific requirements before they start constructing their API request.

### Recommended changes

Replace the introduction and prerequisites with the following content:

Invite a new account member, assign permissions, and complete the membership binding process by using the API.

To invite a member through Swan's Web Banking interface instead, refer to the [Add a member to your account](https://support.swan.io/hc/en-150/articles/17648698750877-Add-a-member-to-your-account) guide.

**Prerequisites**

- Obtain a [user access token](https://docs.swan.io/developers/using-api/authentication/#tokens-user) that’s associated with an existing account member who has the `canManageAccountMembership` permission.
- Ensure that the account member already holds the [membership permissions](https://docs.swan.io/topics/accounts/memberships/#permissions) they want to grant.
- Review the [country-specific requirements](https://docs.swan.io/topics/accounts/memberships/#country-req) for account memberships.

### Why this is my fifth priority

Setting clear expectations at the beginning of a procedural guide helps users determine whether the guide addresses their needs and whether they have everything they require to complete the task.

It also avoids unnecessary repetition and provides relevant information at the point of need.

This is not at a higher priority because most of the information is already available in the guide. And my suggestions are to further enhance the readability and usefulness of the guide.

**Validation**: I would review the revised prerequisites with the Product team to ensure that no requirements have been omitted and confirm whether I’ve added the latest Support Center guide for Web Banking users.

## Area I would leave unchanged

### Explaining account memberships with real-world examples

**Guide**: [Account memberships](https://docs.swan.io/topics/accounts/memberships)

**Section**: [Unlimited memberships](https://docs.swan.io/topics/accounts/memberships/#unlimited-memberships)

The section uses Sasha Oliveira's memberships across two different company accounts (supported by a visual illustration) to explain how the same user can hold different permissions on different accounts.

#### Why this section works well

- It translates an abstract permission model into a relatable business scenario.
- This section demonstrates the practical relationship between users, accounts, memberships, and permissions.
- The visual reinforces the written explanation.
- It makes the concept accessible without requiring prior API knowledge.

I would retain this section as-is because it demonstrates effective conceptual documentation: introduce a concept, illustrate it with a realistic example, and reinforce it visually.

## Additional observations (optional)

Here are a few items that I noticed while parsing through the Swan doc set and my suggestions to make the content even better:

- **Improve the explanatory content in the API Reference**: We could make query and mutation descriptions more useful by explaining their purpose, prerequisites, and relevant use cases.

   Where appropriate, we could also provide additional context about input fields, response types, conditional requirements, and possible rejections, including their causes and recommended recovery actions.

   This would complement the schema definitions and reduce the need for developers to consult multiple documentation resources during implementation.

   For example, [Create a service booking REST API](https://docs.zenoti.com/reference/create-a-service-booking).

- **Introduce navigation based on critical user journeys**: As discussed during my conversation with Racene, we could complement the existing product-based navigation with a dedicated section for critical user journeys (CUJs).

   For example, a journey for managing account memberships could bring together relevant partnership requirements, conceptual articles, implementation guides, API Reference content, and troubleshooting resources.

   Rather than replacing the existing information architecture, this approach would provide an alternative entry point for readers who have a specific outcome in mind but aren't yet familiar with Swan's product structure.

- **Make cross-references more resilient to content updates**: We could improve the maintainability of procedural guides by using descriptive references to field names, code blocks, and relevant instructions instead of relying on specific line and step numbers. 

   For example, in the [Add a membership](https://docs.swan.io/topics/accounts/memberships/guide-add-one) guide - **Step 2.1** refers readers to **Step 1.7** for the consent URL, but the instruction specifically addressing that URL is currently in **Step 1.8**.
