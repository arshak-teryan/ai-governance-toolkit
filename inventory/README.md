# AI Use Inventory

A short list of every AI tool a team uses, what data goes in, who owns it and what was decided.

## Files

- `ai-use-inventory.xlsx`: the template with drop-down lists and three fictional example rows
- `ai-use-inventory.csv`: the same columns as plain text

## How to fill it in 60 minutes

1. **Set the tone.** The goal is a clear picture, not blame. Say that people who report a tool they use on their own will not be punished for the past.
2. **Collect.** Ask each team member to name the AI tools they used in the last 30 days. Include chatbots, writing and translation tools, coding assistants, meeting recorders, image tools, browser extensions and AI features inside tools you already pay for.
3. **Enter one row per tool and team.** Keep the wording of the person who uses it.
4. **Classify the data.** For each tool, pick the most sensitive type of data that is entered. If nobody knows, write "unknown". Unknown is a finding.
5. **Name an owner.** Each tool needs one business owner (a role, not a group).
6. **Decide.** Mark each row as approved, approved with conditions, not approved or under review. Set a review date.
7. **Follow up.** Use the AI Tool Questionnaire for rows marked "under review" and for tools with sensitive data.

## Columns

| Column | Meaning |
|---|---|
| ID | Running number |
| Tool | Name of the tool or feature |
| Vendor | Company that provides it |
| Purpose | What the team uses it for |
| Team | Team or department |
| Business owner (role) | The role that answers for this use |
| Approx. users | Number of people using it |
| Account type | Company account, personal account or free tier |
| Most sensitive data entered | Public, internal, confidential, personal data, special-category personal data, customer data, source code, unknown |
| Vendor trains on our data? | Yes, no, unknown |
| Processing location | Region if known, otherwise unknown |
| Integration | Standalone, API, plugin or built into another tool |
| Decision | Approved, approved with conditions, not approved, under review |
| Conditions | What must hold for the approval |
| Decided by (role) | Who made the decision |
| Review date | When it is checked again |
| Notes | Anything else |

## Read the result

- Many rows with "personal account" or "unknown" show where to act first.
- Rows with sensitive data and "vendor trains on our data: yes or unknown" come first.
- A tool without an owner is a risk without an owner. Use `ownership/` to fix that.
