# Who Owns the Risk

A RACI sheet for AI decisions. It answers one question for each activity: who is accountable?

**Use:** Copy the table, rename the roles to match your organisation, and agree on it in a short meeting. The rows are examples. Add the ones your team needs.

## Roles (rename as needed)

| Code | Role |
|---|---|
| ES | Executive sponsor (management) |
| BO | Business owner of the use case |
| IT | IT and information security |
| LP | Legal and data protection |
| HR | HR and training |
| TL | Team lead |
| US | Users |

## Key

- **R** Responsible: does the work
- **A** Accountable: answers for the result and decides. Exactly one per row
- **C** Consulted: gives input before the decision
- **I** Informed: told after the decision
- **A/R** One role is accountable and does the work

## Sheet

| # | Activity | ES | BO | IT | LP | HR | TL | US |
|---|---|---|---|---|---|---|---|---|
| 1 | Approve the AI policy | A | C | C | R | C | I | I |
| 2 | Keep the AI inventory current | I | A | C | I | | R | C |
| 3 | Approve a new AI tool or use case | I | A/R | C | C | | C | |
| 4 | Assess vendor security and data handling | | C | A/R | C | | | |
| 5 | Decide whether personal or confidential data may go into a tool | I | R | C | A | | C | |
| 6 | Train staff on safe use of AI | | | C | C | A/R | C | I |
| 7 | Detect and report AI incidents | | | A | I | | R | R |
| 8 | Respond to an AI incident | I | C | A/R | C | | C | I |
| 9 | Decide whether to inform customers, authorities or contract partners | A | C | C | R | | | |
| 10 | Accept the remaining risk of an approved use | A | R | C | C | | | |
| 11 | Review policy and inventory at least once a year | A | C | R | R | C | | |

## Check the sheet

1. Does every row have exactly one **A**? If not, nobody owns that decision.
2. Can the person in the **A** column say yes or no without asking someone else? If not, the owner is the wrong role.
3. Is the **A** role aware that they hold it? Tell them.
4. Does the sheet name a role for row 10? Accepting remaining risk is a management decision.
5. Which roles are shared by one person in a small team? Write the name next to the role.

## Questions for the meeting

- If a team pastes customer data into a chat tool tomorrow, who finds out and who decides what happens next?
- Who may approve a new AI tool, and who may not?
- Who pays if a tool causes a loss, and who has authority to stop its use?
- Who tells the customer, and who decides when?

Not legal advice. See `DISCLAIMER.md`. Licence: CC BY 4.0. Credit: AI Governance Toolkit by Arshak Teryan.
