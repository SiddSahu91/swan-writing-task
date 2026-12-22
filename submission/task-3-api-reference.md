# Task 3: Add an account membership

Use the [`addAccountMembership`](https://api-reference.swan.io/mutations/add-account-membership/) mutation to add a member to an existing account and assign permissions. Authenticate with a [user access token](https://docs.swan.io/developers/using-api/authentication/#tokens-user) that's associated with an existing account member who has the `canManageAccountMembership` permission. The inviter can grant only the permissions that they already have. For more information, refer to the [Add a membership](https://docs.swan.io/topics/accounts/memberships/guide-add-one/) guide.

## Arguments

The mutation accepts a single required argument (`input`) of type [`AddAccountMembershipInput!`](https://api-reference.swan.io/inputs/add-account-membership-input/).

Before submitting your request, review the [country-specific requirements](https://docs.swan.io/topics/accounts/memberships/#country-req) to determine which additional fields are required for the invited member.

## Example request

In this example, you add Max (a finance assistant) to a company account with a German IBAN. The assistant can view account information and manage beneficiaries, but can't initiate payments, manage memberships, or manage cards.

For this example, provide the following additional information:

- The member's residential address because the account has a German IBAN and `canViewAccount` is `true`.
- The member's date of birth and phone number because `canManageBeneficiaries` is `true`.

For more information, refer to the [Detailed optional and conditional requirements](https://docs.swan.io/topics/accounts/memberships/#detailed-optional-and-conditional-requirements) section.

### Mutation

The following mutation requests the new membership's ID, status, and consent URL (if consent is required):

```graphql
mutation AddAccountMembership($input: AddAccountMembershipInput!) {
  addAccountMembership(input: $input) {
    __typename
    ... on AddAccountMembershipSuccessPayload {
      accountMembership {
        id
        statusInfo {
          status
          ... on AccountMembershipConsentPendingStatusInfo {
            consent {
              consentUrl
            }
          }
        }
      }
    }
  }
}
```

### Variables

The following JSON object supplies the values for the `$input` variable in the mutation:

```json
{
  "input": {
    "accountId": "7d2f8a31-4c16-4a59-9b21-2e5c7391f842",
    "email": "max.munster@example.com",
    "restrictedTo": {
      "firstName": "Max",
      "lastName": "Munster",
      "birthDate": "1990-12-19",
      "phoneNumber": "+4915228817386"
    },
    "residencyAddress": {
      "addressLine1": "Parkstraße 42",
      "city": "Berlin",
      "postalCode": "10117",
      "country": "DEU"
    },
    "canViewAccount": true,
    "canManageBeneficiaries": true,
    "canInitiatePayments": false,
    "canManageAccountMembership": false,
    "canManageCards": false,
    "consentRedirectUrl": "https://example.com/memberships/consent"
  }
}
```

**Note**: If you omit `canManageCards`, it defaults to the value of `canManageAccountMembership`. Set the value of `canManageCards` explicitly to avoid granting unintended permissions.

## Example successful response

The mutation returns an [`AddAccountMembershipPayload!`](https://api-reference.swan.io/unions/add-account-membership-payload/) union. In this example, Swan creates the membership with the `ConsentPending` status because granting beneficiary management permissions requires the inviter's consent.

```json
{
  "data": {
    "addAccountMembership": {
      "__typename": "AddAccountMembershipSuccessPayload",
      "accountMembership": {
        "id": "a81c5e29-63b7-4d20-8f14-97c2e603ba51",
        "statusInfo": {
          "status": "ConsentPending",
          "consent": {
            "consentUrl": "https://identity.swan.io/consent?consentId=42b9f6a1-7c83-4d20-9e15-6a30b72c845f&env=Sandbox"
          }
        }
      }
    }
  }
}
```

## Next steps

Swan has created the membership, but the invited member doesn't have account access yet.

Follow these next steps:

1. Store the returned `accountMembership.id`. You'll need it to send the invitation and bind the membership.
2. Redirect the inviter to `consentUrl` to provide consent.
3. When the membership status changes to `InvitationSent`, call the [`sendAccountMembershipInviteNotification`](https://api-reference.swan.io/mutations/send-account-membership-invite-notification/) mutation to send the invitation email.
4. After the invited member signs in to Swan, use their [user access token](https://docs.swan.io/developers/using-api/authentication/#tokens-user) to complete the [membership binding process](https://docs.swan.io/topics/accounts/memberships/guide-add-one/#bind-member).

Once the membership status changes to `Enabled`, the member can access the account according to their permissions.

## Rejection types

The following table describes two reasons why Swan might reject a membership request and how the inviter can resolve each issue:

| **Rejection type** | **What it means for the user** | **Recommended action** |
|---|---|---|
| `PermissionCannotBeGrantedRejection` | The inviter tried to grant Max permission to manage beneficiaries, without having that permission themselves. | Request the inviter to remove the permission or have another account member who holds it to send the invitation. |
| `MissingPhoneNumberRestrictionRejection` | The inviter didn't provide Max's phone number, which is required to manage beneficiaries. | Ask the inviter to enter Max's phone number, including the country code, and try again. |

For the complete list of rejection types, see [`AddAccountMembershipPayload`](https://api-reference.swan.io/unions/add-account-membership-payload/).

---

## Editorial note

### What I verified

- Verified the input fields, data types, and required fields against the `AddAccountMembershipInput`, `RestrictedToInput`, and `ResidencyAddressInput` definitions.
- Cross-checked conditional requirements in the [Account memberships](https://docs.swan.io/topics/accounts/memberships/) guide.
- Verified the success payload, nested response fields, status values, and rejection types against the API reference.
- Confirmed that the example response matches the fields requested in the mutation.

I linked to existing schema definitions to avoid duplicating field descriptions and focused on the information that the developer needs to implement this specific use case.

Furthermore, I selected the two specific rejection types because they show different causes of membership creation failures: insufficient permissions and missing information. Both are relevant to the example and have actionable resolutions for users.

### What remains to be tested

The example uses fictional data, and I haven't tested it against Swan's API.

Before publishing, I would test the following scenarios in Sandbox:

- Successful membership creation and the expected response
- Both rejection scenarios and their corresponding error messages
- Consent, invitation notification, and membership binding flows

### Question for Engineering

**When adding a finance assistant with view-only access (`canViewAccount` set to `true` and all other permissions set to `false`), would omitting `consentRedirectUrl` cause a validation rejection?**

The [Add a membership](https://docs.swan.io/topics/accounts/memberships/guide-add-one/#api-add) guide states that `consentRedirectUrl` is required when granting any permissions, but also describes it as optional for view-only access.

Clarifying this behavior would help developers understand when the redirect URL is mandatory and prevent unexpected validation rejections.
