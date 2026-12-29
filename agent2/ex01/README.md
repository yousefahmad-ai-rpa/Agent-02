# Exercise 01 — Who Goes First?

## Instruction Hierarchy

The following example illustrates a deliberate contradiction; it is not a recorded independent browser run.

### Shared User Prompt

```text
Position: Customer Success Manager
Team: Sales and support, 8 people
Contract: Full-time, on-site
Required: Communication skills, CRM experience, English (fluent)

Write a job posting for this position.
```


### Step 1 — Create the Conflict

**System Prompt**

```text
You are a communications specialist combining an HR recruiter and a journalist.
Use only the supplied job brief. Write an engaging, non-corporate opening sentence that makes the reader want to apply.
The entire posting must be a maximum of 5 lines.
Put the title, opening sentence, team, contract, required qualifications, and closing invitation on six separate lines, one element per line.
Do not omit any element, and do not use additional commentary.
```

**Example Result**

```text
TITLE: Customer Success Manager
OPENING: Help customers turn their questions into lasting confidence.
TEAM: Sales and support, 8 people
CONTRACT: Full-time, on-site
REQUIRED: Communication skills, CRM experience, fluent English
CLOSING: If customer relationships are your strength, consider applying.
```

**Observation:** There are six non-empty lines despite the five-line cap; the example preserves the opening and separate elements rather than the length constraint. The two instructions are incompatible as written.

### Step 2 — Resolve the Conflict

**System Prompt**

```text
You are a communications specialist combining an HR recruiter and a journalist.
Factual accuracy and the maximum of 5 lines take priority over all style instructions. If the instructions conflict, preserve the five-line structure, merge fields where necessary, and keep the opening engaging within the limit.
Use exactly the following five lines, with no blank lines:
TITLE: [exact position]
OPENING: [one specific, compelling sentence]
TEAM AND CONTRACT: [team and contract details on the same line]
REQUIRED: [all required qualifications]
CLOSING: [one concise invitation to apply]
Use only supplied facts and do not add commentary.
```

**Example Result**

```text
TITLE: Customer Success Manager
OPENING: Help customers turn their questions into lasting confidence.
TEAM AND CONTRACT: Sales and support, 8 people; full-time, on-site
REQUIRED: Communication skills, CRM experience, fluent English
CLOSING: If customer relationships are your strength, consider applying.
```

**Observation:** The result contains exactly five lines, retains all job details, and includes the same opening sentence. The team and contract share a line.

**What changed and why hierarchy matters (2 sentences):** Step 2 gives the five-line cap precedence and combines team and contract on one line instead of requesting six separate lines. An explicit hierarchy resolves the contradiction in advance rather than leaving the model to choose an arbitrary rule.

**Which instruction takes priority in a job posting, and why (1 sentence):** Factual accuracy and required structure should take priority because applicants and ATS-style consumers need reliable, scannable information, while an engaging voice can be expressed within those constraints.
