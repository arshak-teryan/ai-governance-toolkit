# AI Tool Questionnaire

Questions to put to a vendor before a team starts to use its AI tool, or when you review a tool already in use.

**How to use it:** Send the sections that matter for the data involved. Ask for written answers and for documents where they exist. Keep the answers with the inventory row. Treat "we cannot say" as an answer.

Tool: ____________________  Vendor: ____________________  Date: ____________  Reviewer: ____________________

## A. Data handling

1. Which data do you receive from us, and which do you store (inputs, outputs, files, metadata, logs)?
2. Do you use our inputs or outputs to train or improve models? Is that on by default? How do we turn it off, and is the setting enforced for all users?
3. How long do you keep our data? Can we delete it, and how fast is it removed from backups?
4. In which countries is our data stored and processed? Which subprocessors and third-party model providers receive it?
5. Who at your company can see our data, and under which conditions?
6. How is data protected in transit and at rest?

## B. Security

7. Do you support single sign-on and multi-factor authentication? Can we control who has access by role?
8. Do you provide audit logs of user activity? How long are they kept, and can we export them?
9. Which independent audits, tests or reports can you share (for example security assessments or penetration test summaries)?
10. How do you handle vulnerability reports? Do you have a published contact?
11. How fast do you tell us about a security incident, and in what form?

## C. Model and output

12. Which models does the tool use, and which of them come from other providers?
13. How do you handle wrong or invented output? What guidance do you give users?
14. What protections exist against prompt injection and misuse of connected tools or data sources?
15. What do you say about intellectual property in outputs? Do you offer any indemnity, and under which conditions?
16. When the tool makes content (text, images, audio, video), can it be marked as machine-made?

## D. Contract and legal

17. Do you offer a data processing agreement? Can we see it before we sign?
18. Which law applies, and where are disputes decided?
19. What are your liability terms in case of a data or security incident?
20. What happens to our data and our setup when we end the contract? Can we export it?
21. Which documents do you provide about your obligations and ours under the AI rules that apply to this tool?

## E. Operations

22. What support do you provide, and in which hours and languages?
23. What availability do you commit to in writing?
24. How do you announce changes to models, features or terms, and how early?

## F. Reading the answers

**Stop and escalate if:**
- the vendor trains on our data and we cannot turn it off
- the processing location or subprocessors are not disclosed
- there is no data processing agreement although personal data is involved
- there is no way to delete data
- the vendor cannot say how it handles incidents

**Proceed with conditions if** the answers are clear but a risk remains. Write each condition into the inventory ("no customer data", "company account only").

**Decision (circle):** Approved / Approved with conditions / Not approved / More information needed

Decided by (role): ____________________  Review date: ____________

Not legal advice. See `DISCLAIMER.md`. Licence: CC BY 4.0. Credit: AI Governance Toolkit by Arshak Teryan.
