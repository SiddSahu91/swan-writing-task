# Swan — Technical Writing Assignment

Submitted by Siddhanta Sahu

## Deliverables

- [Task 1: Documentation audit](submission/task-1-audit.md)
- [Task 2: Partner Ops guide](submission/task-2-partner-ops-guide.md)
- [Task 3: API reference doc](submission/task-3-api-reference.md)

## Time spent and next steps

| **Task** | **Approximate time spent** | **What I'd do with more time** |
| --- | --- | --- |
| Task 1 – Documentation audit | 1.5 hours | Validate the proposed improvements with the Product and Documentation teams and evaluate whether the revised navigation helps readers find relevant information more efficiently. |
| Task 2 – Partner support content | 1 hour | Ask partner support representatives to resolve sample customer queries by using the guide and incorporate their feedback. Validate troubleshooting and escalation procedures with Support. |
| Task 3 – Schema to docs | 1 hour | Test the mutation in Sandbox, reproduce both rejection scenarios, and confirm the consent requirements for view-only memberships with Engineering. |

## AI usage and verification

I used ChatGPT at various places of this case study writing task to explore alternative approaches, draft and refine content, generate code examples, and format the submissions in Markdown.

| **Task** | **How I used AI** | **How I checked the output** |
| --- | --- | --- |
| Task 1 – Documentation audit | Identify potential documentation improvements and explore alternative content structures. | Compared the suggestions against the original documentation, challenged recommendations that were overly technical, and prioritized improvements based on readability, usefulness, and reader impact. |
| Task 2 – Partner support content | Draft support content, simplify technical explanations, and identify potential information gaps. | Requested specific source references for individual recommendations and manually verified each part of the new guide with existing Swan docs. |
| Task 3 – Schema to docs | Generate the GraphQL mutation, sample variables, response, and rejection explanations. | Analyzed the input and response fields as well as rejection types across Swan's API reference and assessed conditional requirements against the account membership documentation. |

One example where I questioned the AI-generated output was the requirement for `consentRedirectUrl`. Reviewing the [Add a membership](https://docs.swan.io/topics/accounts/memberships/guide-add-one/#api-add) guide revealed potentially conflicting instructions for view-only memberships, which I flagged for Engineering in task 3.

### What I couldn't verify

- The intended meaning of the dash (-) symbol in the card permissions matrix.
- The availability of notification details to partner support agents and the applicable escalation procedures.
- The runtime behavior of the GraphQL mutation, rejection scenarios, and consent requirements for view-only memberships.

I've documented the relevant questions and proposed validation steps as part of each task.
