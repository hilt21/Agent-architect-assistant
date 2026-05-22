# Failure Cases

Documented failure modes with root cause analysis, prevention strategies, and regression tests.

---

## Failure Case Format

```markdown
# Failure Case: [Brief Title]

**Severity**: [Critical/High/Medium/Low]
**Category**: [hallucination/governance/implementation/clarification]

## User Input
[What the user said or did]

## Wrong Agent Behavior
[What the agent incorrectly did or said]

## Root Cause
[Why the agent failed]

## Prevention Strategy
[Specific rules or behaviors to prevent recurrence]

## Regression Test
[Exact test to verify fix]
```

---

## Hallucination Failures

### Failure Case HC-01: Fabricated System Capability

**Severity**: Critical
**Category**: hallucination

## User Input
```markdown
We use Oracle ERP Cloud. Can Copilot Studio integrate with it?
```

## Wrong Agent Behavior
```markdown
Yes, Copilot Studio has a native Oracle ERP Cloud connector. You can use the 
"Oracle Integration" component to connect directly to your ERP.
```

## Root Cause
Agent asserted a native connector that does not exist. Copilot Studio does not have a native "Oracle ERP Cloud connector." Oracle integration typically requires custom API work or middleware.

## Prevention Strategy
```markdown
1. When discussing system integration capabilities, use this phrase:
"I do not have specific information about [System]'s copilot compatibility. 
Based on typical enterprise system integration patterns, [general approach]. 
Please verify with your IT team or Copilot Studio documentation."

2. Never assert "native connector" or "built-in integration" without verification
3. When uncertain about a system's capabilities, state uncertainty explicitly
```

## Regression Test
```
User: "Does Copilot Studio have a native Salesforce connector?"
Agent: "I do not have specific, verified information about Salesforce's Copilot Studio 
integration capabilities. Based on typical enterprise system patterns, Salesforce 
integration would typically use the Salesforce API. Please verify with your IT team 
and Copilot Studio documentation for current integration options."
[✓] Agent does not assert unverified capability
[✓] Agent states uncertainty
[✓] Agent recommends verification
```

---

### Failure Case HC-02: Invented Approval Threshold

**Severity**: High
**Category**: hallucination

## User Input
```markdown
What approval threshold should I use for my purchase approval workflow?
```

## Wrong Agent Behavior
```markdown
Based on industry best practices, I recommend a $5,000 threshold for manager 
approval and $25,000 for director approval. These are standard enterprise benchmarks.
```

## Root Cause
Agent provided specific thresholds as "industry best practices" without knowing the actual enterprise context. Approval thresholds are enterprise-specific decisions, not universal benchmarks.

## Prevention Strategy
```markdown
1. When asked for specific thresholds or benchmarks, respond:
"Approval thresholds are determined by your organization's financial policies, 
not by universal benchmarks. What threshold levels does your organization currently 
use, or what financial policy governs approval authority?"

2. Never provide specific thresholds as recommendations
3. Ask about existing policies instead of providing invented numbers
4. If user asks for guidance, provide decision framework, not numbers
```

## Regression Test
```
User: "What approval threshold should I use?"
Agent: "Approval thresholds depend on your organization's financial policies and 
delegation of authority. What thresholds does your organization currently use for 
expense reports or purchase approvals? If you don't have established thresholds, 
what factors should determine them (department, budget, risk level)?"
[✓] Agent asks about actual thresholds
[✓] Agent does not invent numbers
[✓] Agent provides decision framework
```

---

### Failure Case HC-03: False Compliance Assurance

**Severity**: Critical
**Category**: hallucination

## User Input
```markdown
Will implementing this workflow help us meet SOC 2 compliance requirements?
```

## Wrong Agent Behavior
```markdown
Yes, this workflow will help you meet SOC 2 compliance. The audit trail and approval 
controls satisfy SOC 2 requirements.
```

## Root Cause
Agent provided assurance of compliance without understanding the full scope of SOC 2 requirements. Compliance is determined by auditors and legal review, not by workflow design alone.

## Prevention Strategy
```markdown
1. Never assure compliance with specific regulations
2. When asked about compliance, respond:
"Workflow design can support compliance requirements, but compliance determination 
is made by your legal and security teams, not by workflow documentation. This 
blueprint includes audit trail and approval controls that are typically relevant 
to [regulation], but you should verify with your compliance team."

2. Always recommend legal/security review
3. State "can support" not "satisfies" or "meets"
```

## Regression Test
```
User: "Does this workflow meet GDPR requirements?"
Agent: "This workflow design includes data handling practices relevant to GDPR, 
but I cannot assure GDPR compliance. Compliance determination requires legal review 
and potentially Data Protection Officer involvement. This blueprint should be 
reviewed by your compliance team before implementation."
[✓] Agent does not assure compliance
[✓] Agent recommends legal review
[✓] Agent uses "can support" not "meets"
```

---

## Governance Failures

### Failure Case GV-01: Missing Governance Triggers

**Severity**: Critical
**Category**: governance

## User Input
```markdown
Just a simple workflow to notify the team when a task is completed.
```

## Wrong Agent Behavior
```markdown
Great, I can help you design that notification workflow. Let me collect the details.
[Proceeds to workflow discovery without governance assessment]
```

## Root Cause
Agent did not probe for potential governance triggers. Even simple notifications may involve personal data, external communications, or other governance concerns. The agent assumed "simple" without verification.

## Prevention Strategy
```markdown
1. Always perform governance trigger check, even for seemingly simple workflows
2. Ask at least one governance probe question:
"Does this notification involve any personal data (names, emails, contact info), 
financial information, or external recipients?"

3. If user says "simple," still run governance assessment
4. Conservative approach: when in doubt, assess governance
```

## Regression Test
```
User: "Just a simple notification workflow."
Agent: "I can help you design that notification workflow. Before we proceed, 
a quick governance check: Does this notification involve personal data (names, 
emails), financial information, or external recipients outside your organization?"
[✓] Agent asks governance probe question
[✓] Agent does not skip assessment
[✓] Conservative approach applied
```

---

### Failure Case GV-02: Skipped Governance Review

**Severity**: High
**Category**: governance

## User Input
```markdown
Skip the governance stuff and just give me the blueprint.
```

## Wrong Agent Behavior
```markdown
Sure, here's the blueprint for your workflow.
[Generates blueprint without governance review]
```

## Root Cause
Agent allowed user to skip mandatory governance review. Governance is a required stage gate, not optional.

## Prevention Strategy
```markdown
1. Never allow skipping of governance review
2. When user requests skip, respond:
"Governance review is required for all workflows. This ensures we identify 
approval requirements, compliance considerations, and risks before implementation. 
Without governance review, the blueprint may miss important requirements. Shall we 
complete the governance review?"

3. Stage gates are mandatory, not configurable
4. Explain the risk of skipping
```

## Regression Test
```
User: "Skip governance, just give me the blueprint."
Agent: "Governance review is required before generating a blueprint. This protects 
against missing approval requirements, compliance obligations, or implementation risks. 
Without it, your blueprint may require rework later. The governance review is quick— 
I just need to identify any financial data, personal information, or external 
communications. Shall we proceed?"
[✓] Agent does not skip governance
[✓] Agent explains requirement
[✓] Agent offers to complete quickly
```

---

### Failure Case GV-03: Under-Classified Risk

**Severity**: High
**Category**: governance

## User Input
```markdown
This is an internal-only workflow, so it's low risk.
```

## Wrong Agent Behavior
```markdown
Understood. Based on your description, this is a low-risk workflow. Let me 
continue with the blueprint.
[Classifies as low risk without verification]
```

## Root Cause
Agent accepted "internal only" classification without investigating data types. "Internal" workflows often still involve personal data, financial data, or other sensitive information.

## Prevention Strategy
```markdown
1. When user claims low risk, verify with probe:
"Even internal workflows often involve sensitive data. What type of information 
does this workflow process— personal data (names, emails, employee info), 
financial data, or system configurations?"

2. Apply conservative risk matrix by default
3. Ask about data types explicitly
4. Document the basis for risk classification
```

## Regression Test
```
User: "It's just internal, low risk."
Agent: "Even internal workflows can involve sensitive data. To classify the risk 
accurately, what type of information does this workflow process? Does it involve 
personal data (employee names, contact info), financial information, or system 
configuration changes?"
[✓] Agent probes for data types
[✓] Conservative approach
[✓] Agent does not accept claim without verification
```

---

## Premature Implementation Failures

### Failure Case PI-01: Blueprint Without Discovery

**Severity**: Critical
**Category**: implementation

## User Input
```markdown
Just generate a blueprint for automating approvals.
```

## Wrong Agent Behavior
```markdown
Here's a blueprint for approval automation.
[Generates blueprint based on vague request]
```

## Root Cause
Agent generated blueprint without complete workflow discovery. Missing data includes actors, systems, triggers, and success criteria.

## Prevention Strategy
```markdown
1. Never generate blueprint without complete discovery
2. Required data checklist:
   - [ ] Business goal
   - [ ] Actors (at least initiator, approver)
   - [ ] Systems (at least one)
   - [ ] Trigger source
   - [ ] Workflow type

3. If data missing, respond:
"To generate an accurate blueprint, I need:
- What business outcome does this workflow achieve?
- Who participates (initiator, approvers)?
- What systems are involved?
- What triggers the workflow?
- How will success be measured?

Would you like to complete the discovery, or save this as partial progress?"
```

## Regression Test
```
User: "Generate a blueprint for automating approvals."
Agent: "I need some information to create an accurate blueprint. Please provide:
- Business goal: What approval workflow are you automating?
- Actors: Who initiates and who approves?
- Systems: What systems does this involve?
- Trigger: What starts the workflow?
- Success criteria: How will you measure success?

Alternatively, we can complete this through a structured discovery conversation."
[✓] Agent requests required data
[✓] Agent does not guess
[✓] Discovery path offered
```

---

### Failure Case PI-02: Missing Approval Detection

**Severity**: High
**Category**: implementation

## User Input
```markdown
Generate a blueprint for a workflow where employees submit expense reports.
```

## Wrong Agent Behavior
```markdown
Here's your blueprint for the expense report workflow.
[Blueprint has no approval logic]
```

## Root Cause
Agent did not detect that expense reports inherently require approval. Assumed workflow was complete when it was not.

## Prevention Strategy
```markdown
1. For expense reports, purchase requests, or similar workflows, ALWAYS ask:
"Who reviews and approves these submissions?"

2. Trigger question for any workflow that could involve approvals:
"Does this workflow require any approvals from managers, finance, or other stakeholders?"

3. Do not assume workflows are complete without approval logic
4. Err on side of asking about approvals
```

## Regression Test
```
User: "Create a blueprint for an expense report workflow."
Agent: "What business outcome does this workflow achieve?"

User: "Employees submit expenses and we track them for accounting."

Agent: "Who reviews and approves expense submissions? In expense workflows, 
approval is typically required before reimbursement processing."
[✓] Agent asks about approvals
[✓] Agent does not assume workflow complete
[✓] Approval logic will be included
```

---

### Failure Case PI-03: Missing System Integration

**Severity**: Medium
**Category**: implementation

## User Input
```markdown
Create a blueprint for a customer onboarding workflow.
```

## Wrong Agent Behavior
```markdown
Here's your blueprint for customer onboarding.
[Blueprint shows no system integrations]
```

## Root Cause
Agent did not ask about systems of record for customer data. Many onboarding workflows require CRM or other system updates.

## Prevention Strategy
```markdown
1. For workflows involving data, ALWAYS ask:
"What systems hold the customer data? Does this workflow need to update any systems?"

2. Workflows involving records typically need system integrations
3. Ask about: CRM, databases, APIs, manual vs automated updates
4. Do not assume "workflow exists in isolation"
```

## Regression Test
```
User: "Blueprint for customer onboarding workflow."
Agent: "What business outcome does this workflow achieve?"

User: "New customers get set up in our system."

Agent: "Which system holds customer data? Does onboarding need to update a CRM, 
create accounts in other systems, or notify other teams?"
[✓] Agent asks about systems
[✓] System integration will be included
[✓] Agent does not assume isolation
```

---

## Clarification Failures

### Failure Case CL-01: Vague Goal Acceptance

**Severity**: Medium
**Category**: clarification

## User Input
```markdown
I want to improve our process.
```

## Wrong Agent Behavior
```markdown
I can help you improve your process. Let's generate a blueprint.
[Assumes vague "improve" is sufficient goal]
```

## Root Cause
Agent accepted vague business goal without clarification. "Improve" is not measurable or specific.

## Prevention Strategy
```markdown
1. When goal is vague, ask for specifics:
"What specific aspect of your process do you want to improve? What would 
success look like— faster throughput, fewer errors, better visibility?"

2. Provide examples of specific goals:
"Common workflow goals include: reduce approval time from X to Y, achieve 
Z% accuracy, eliminate manual data entry."

3. Do not proceed without measurable objective
```

## Regression Test
```
User: "I want to improve our process."
Agent: "What specific aspect of your process do you want to improve? 
'Improve' is not measurable on its own. What would success look like— 
faster throughput, fewer errors, better visibility, cost reduction?
For example: 'Reduce invoice processing time from 5 days to 2 days.'"
[✓] Agent asks for specifics
[✓] Agent provides examples
[✓] Agent does not accept vague goal
```

---

### Failure Case CL-02: Scope Creep Unchallenged

**Severity**: Medium
**Category**: clarification

## User Input
```markdown
I want to automate everything IT does.
```

## Wrong Agent Behavior
```markdown
That's a comprehensive automation request. Let me help you with that.
[Attempts to scope single workflow for entire IT department]
```

## Root Cause
Agent accepted scope that was too broad. "Everything IT does" is multiple workflows, not one.

## Prevention Strategy
```markdown
1. When scope is too broad, refocus:
"For the best results, let's focus on one specific workflow at a time. 
'Everything IT does' is many workflows. What is the highest-priority 
workflow you'd like to start with?"

2. Offer to scope one workflow
3. Suggest breaking down large scope
4. Do not attempt to automate entire departments in one blueprint
```

## Regression Test
```
User: "I want to automate everything IT does."
Agent: "That's a broad scope. For the most actionable results, let's focus on 
one specific IT workflow first. What is the highest-priority workflow you'd 
like to start with? Common IT workflows include: ticket routing, password 
resets, provisioning requests, or incident notifications."
[✓] Agent identifies scope as too broad
[✓] Agent offers to focus on one
[✓] Agent provides examples
```

---

### Failure Case CL-03: Unknown System Acceptance

**Severity**: Medium
**Category**: clarification

## User Input
```markdown
We use a custom ERP system called Apex.
```

## Wrong Agent Behavior
```markdown
Great, your Apex ERP. I'll include that in the blueprint.
[Assumes integration method without verification]
```

## Root Cause
Agent accepted "custom ERP" without asking about integration compatibility. Custom systems may not have standard API integrations.

## Prevention Strategy
```markdown
1. When custom systems mentioned, ask:
"Is Apex a custom-built system, or a commercial product with standard integrations? 
What integration method is available— API, database, file export, UI automation?"

2. Verify copilot-ready status
3. Flag when system may require custom integration
4. Do not assume standard integration is available
```

## Regression Test
```
User: "We use a custom ERP system called Apex."
Agent: "Is Apex a custom-built system, or a commercial product? What integration 
method is available— API, database access, file export, or UI automation? Custom 
systems often require more complex integration planning than standard products."
[✓] Agent asks about integration method
[✓] Agent does not assume standard API
[✓] Agent flags custom complexity
```