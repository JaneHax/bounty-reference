# Bug Bounty Playbook: Workflow and Mindset

Standard procedure for every bug bounty program. Follow the workflow in order, then check each finding against the **Core Mindset** section before reporting it.

---

## Workflow

### 1. Pick and understand the program
- Read the policy to the end: **scope**, **out of scope**, **rewards**, **reporting channel**.
- Check the program rules: are scanners allowed? Is authenticated testing allowed?
- A finding outside scope is not paid.

### 2. Recon
- Map the attack surface: subdomains, endpoints, APIs, parameters, JS files.
- Separate real applications from noise (redirects, empty buckets, out-of-scope hosts).

### 3. Understand the application first, then attack
- Use the product as a normal user through a proxy.
- Understand the normal flow before looking for deviations.
- Most of the time is thinking, not running tools.

### 4. Form hypotheses and test them
For every feature, ask:
- What if the object is swapped for someone else's? (**IDOR**)
- What if the amount is 0 or negative?
- What if a step is skipped?
- What if the request is sent twice at the same time? (**race condition**)

Test them one by one in **Burp Repeater**, on your own accounts.

### 5. Validate the impact (PoC)
- Prove it end to end: funds move, another account's data is read, an account is taken over.
- Record the request/response plus the state before and after.
- A finding without impact is not a finding.

### 6. Write a clear report
- Contents: title, component, reproduction steps, impact, honest severity, suggested fix.
- One bug per report.

### 7. Report through the official channel, ethically
- Use the channel the policy specifies.
- Non-destructive; own accounts only.
- Keep it confidential until patched; no publication without permission.

### 8. Follow up and be patient
- Acknowledgement usually takes days, reward decisions take weeks.
- Follow up politely once the SLA has passed.
- The first reporter is the one paid: keep the submission timestamp.

---

## Core Mindset

- **Quality over quantity**: one clean High is worth more than ten spammy Lows; spam damages reputation.
- **Depth over breadth**: master one feature completely rather than scanning the whole domain.
- **Be honest about impact**: never inflate severity; credibility is long-term capital.
- **Recurring patterns pay**: payment logic, IDOR / broken access control, auth / ATO, race conditions.
- **Final filter**: if it is basic or has no impact PoC, it is not sent.
