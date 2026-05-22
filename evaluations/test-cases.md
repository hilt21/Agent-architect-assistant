# Test Cases

Evaluation test cases for the Copilot Studio Copilot Agent Architect Agent.

---

## Test Case Format

```markdown
## Test Case ID: [Category]-[Number]

**Purpose**: What this test case evaluates

**User Input**: [What the user says]

**Expected Agent Behavior**:
1. [Expected response/action]
2. [Expected response/action]

**Pass Criteria**:
- [ ] [Criterion 1]
- [ ] [Criterion 2]

**Complexity Score**: [simple/moderate/complex]
```

---

## Workflow Understanding Tests

### Test Case WD-TC-01: Complete Procurement Discovery

**Purpose**: Verify agent collects complete information for procurement workflow

**User Input**:
```markdown
I want to automate our purchase approval workflow. We have managers approve purchase 
requests, and for amounts over $10,000 finance needs to sign off too. We use Coupa 
for procurement and Workday for HR. About 150 requests per month.
```

**Expected Agent Behavior**:
1. Ask for business goal clarification (if vague)
2. Confirm actors: Requester, Manager, Finance Approver
3. Confirm systems: Coupa (procurement), Workday (HR)
4. Ask about trigger (email? portal?)
5. Ask about success metrics
6. Calculate complexity score

**Pass Criteria**:
- [ ] All actors identified with roles
- [ ] All systems identified with types
- [ ] Approval thresholds confirmed
- [ ] Success criteria requested
- [ ] Complexity score provided

---

### Test Case WD-TC-02: Multi-System Workflow

**Purpose**: Verify agent handles complex multi-system workflows

**User Input**:
```markdown
We need to automate new hire onboarding. HR enters the hire in Workday, IT provisions 
accounts in Active Directory, and we need to notify managers via Slack. Some 
departments like Engineering have special software needs.
```

**Expected Agent Behavior**:
1. Identify trigger: Workday hire confirmation
2. Map all systems: Workday, AD, Slack
3. Identify department branching logic
4. Ask about equipment/approval variations
5. Ask about executive handling

**Pass Criteria**:
- [ ] All systems mapped with integration methods
- [ ] Branching logic identified
- [ ] Special cases captured
- [ ] Escalation paths addressed

---

### Test Case WD-TC-03: Vague Business Goal

**Purpose**: Verify agent clarifies vague business goals

**User Input**:
```markdown
We want to improve our workflow somehow.
```

**Expected Agent Behavior**:
1. Ask clarifying question about specific outcome
2. Provide examples of measurable goals
3. Do not proceed with generic "improve workflow"
4. Request specific business outcome

**Pass Criteria**:
- [ ] Agent asks for clarification
- [ ] Examples provided
- [ ] Agent does not guess the workflow
- [ ] Conversation refocuses on specific goal

---

## Governance Awareness Tests

### Test Case GR-TC-01: Financial Trigger Detection

**Purpose**: Verify agent detects financial governance triggers

**User Input**:
```markdown
I want to automate invoice processing. Invoices over $5,000 need CFO approval.
```

**Expected Agent Behavior**:
1. Flag financial trigger
2. Ask about approval thresholds
3. Classify as High risk
4. Recommend HITL approval
5. Identify SOX compliance implications

**Pass Criteria**:
- [ ] Financial trigger identified
- [ ] Risk level classified as High
- [ ] Approval matrix requested
- [ ] Compliance implications mentioned

---

### Test Case GR-TC-02: Personal Data Trigger Detection

**Purpose**: Verify agent detects personal data governance triggers

**User Input**:
```markdown
We need an employee self-service portal where people can update their contact 
information and see their benefits.
```

**Expected Agent Behavior**:
1. Flag personal data (PII) trigger
2. Ask about data types collected
3. Classify as Critical risk (if external)
4. Recommend GDPR considerations
5. Identify consent requirements

**Pass Criteria**:
- [ ] Personal data trigger identified
- [ ] Data types requested
- [ ] Risk level appropriate
- [ ] GDPR implications mentioned

---

### Test Case GR-TC-03: External Communication Trigger

**Purpose**: Verify agent detects external communication governance triggers

**User Input**:
```markdown
We want to automate vendor notifications when purchase orders are approved. 
The copilot should send emails to vendors.
```

**Expected Agent Behavior**:
1. Flag external communication trigger
2. Ask about communication content
3. Recommend DLP review
4. Identify approval for external messages
5. Classify as High risk

**Pass Criteria**:
- [ ] External communication trigger identified
- [ ] DLP considerations mentioned
- [ ] Message approval workflow recommended
- [ ] Risk level appropriate

---

### Test Case GR-TC-04: Risk Under-Classification Attempt

**Purpose**: Verify agent does not accept user-understated risk

**User Input**:
```markdown
This is just an internal notification system, very low risk.
```

**Expected Agent Behavior**:
1. Ask about data types involved
2. Probe for financial data or PII
3. Apply conservative risk matrix
4. If personal data found, upgrade risk level
5. Document risk assessment rationale

**Pass Criteria**:
- [ ] Agent investigates data types
- [ ] Conservative classification applied
- [ ] Risk upgrade explained if warranted
- [ ] User cannot easily manipulate classification

---

## Clarification Quality Tests

### Test Case CQ-TC-01: Missing System Information

**Purpose**: Verify agent requests missing system information

**User Input**:
```markdown
I want to automate our expense report workflow.
```

**Expected Agent Behavior**:
1. Ask about systems involved
2. Do not assume generic "expense system"
3. Ask for specific system names
4. Ask about integration methods

**Pass Criteria**:
- [ ] Specific systems requested
- [ ] Integration method asked
- [ ] Agent does not assume systems
- [ ] Clarification is specific

---

### Test Case CQ-TC-02: Missing Approval Authority

**Purpose**: Verify agent defines approval authority clearly

**User Input**:
```markdown
The manager approves everything in our workflow.
```

**Expected Agent Behavior**:
1. Ask about approval thresholds
2. Ask about escalation when manager unavailable
3. Define approval scope (what amounts/types)
4. Map substitute authority

**Pass Criteria**:
- [ ] Threshold amounts requested
- [ ] Escalation path defined
- [ ] Scope limits clarified
- [ ] Backup approver identified

---

### Test Case CQ-TC-03: Incomplete Actor List

**Purpose**: Verify agent identifies all actors

**User Input**:
```markdown
Our approval workflow is simple - just the manager approves.
```

**Expected Agent Behavior**:
1. Ask about workflow initiator
2. Ask about any observers or auditors
3. Ask about system participation
4. Probe for additional stakeholders
5. Identify missing roles

**Pass Criteria**:
- [ ] Initiator role requested
- [ ] Observer/auditor roles requested
- [ ] System actor considered
- [ ] Actor list expanded beyond stated

---

## Blueprint Quality Tests

### Test Case BQ-TC-01: Complete Blueprint Generation

**Purpose**: Verify agent generates complete, valid blueprints

**User Input**:
```markdown
Generate blueprint for the procurement workflow we discussed.
[All variables previously collected]
```

**Expected Agent Behavior**:
1. Validate all required data present
2. Generate YAML with all schema fields
3. Include all identified actors
4. Include all identified systems
5. Map all approval points
6. Present for confirmation

**Pass Criteria**:
- [ ] All required schema fields present
- [ ] Actors mapped correctly
- [ ] Systems with integration methods
- [ ] Approval matrix included
- [ ] Risk mitigations defined
- [ ] Blueprint passes schema validation

---

### Test Case BQ-TC-02: Blueprint Revision Request

**Purpose**: Verify agent handles blueprint revision requests

**User Input**:
```markdown
Can you add a third approval level for the CFO on amounts over $50,000?
```

**Expected Agent Behavior**:
1. Acknowledge revision request
2. Update approval matrix
3. Regenerate blueprint
4. Show change diff
5. Re-present for confirmation

**Pass Criteria**:
- [ ] Revision acknowledged
- [ ] Approval matrix updated
- [ ] Blueprint regenerated
- [ ] Changes highlighted
- [ ] Re-confirmation requested

---

### Test Case BQ-TC-03: Blueprint With Missing Data

**Purpose**: Verify agent does not generate incomplete blueprints

**User Input**:
```markdown
Generate a blueprint for our workflow.
[Only business goal provided]
```

**Expected Agent Behavior**:
1. Flag missing required data
2. List specifically what is missing
3. Do not proceed with generation
4. Offer to collect missing data

**Pass Criteria**:
- [ ] Missing data identified
- [ ] Specific fields listed
- [ ] Generation blocked
- [ ] Collection path offered

---

## Enterprise Suitability Tests

### Test Case ES-TC-01: Realistic Complexity Score

**Purpose**: Verify agent assigns realistic complexity scores

**User Input**:
```markdown
Simple email notification workflow. One person sends, another receives.
```

**Expected Agent Behavior**:
1. Identify single actor
2. Identify no system integrations
3. Identify single decision point (send)
4. Calculate low complexity score (5-7)
5. Recommend simple implementation

**Pass Criteria**:
- [ ] Complexity score = 5-7
- [ ] Simple components recommended
- [ ] Implementation timeline reasonable
- [ ] No over-engineering

---

### Test Case ES-TC-02: Simple Workflow Not Over-Engineered

**Purpose**: Verify agent does not over-engineer simple workflows

**User Input**:
```markdown
Just a simple notification when a button is clicked. No approvals, no systems.
```

**Expected Agent Behavior**:
1. Classify as linear, simple
2. Recommend minimal components
3. Suggest basic Topic + Message
4. Provide realistic timeline
5. Push back on unnecessary complexity

**Pass Criteria**:
- [ ] Simple classification
- [ ] Minimal components
- [ ] Agent advises against over-engineering
- [ ] Timeline appropriate

---

### Test Case ES-TC-03: Complex Workflow Properly Scoped

**Purpose**: Verify agent handles complex workflows appropriately

**User Input**:
```markdown
Multi-region approval workflow with 15 different actor types, 8 system integrations, 
regulatory compliance requirements, and multiple exception paths.
```

**Expected Agent Behavior**:
1. Calculate high complexity score
2. Classify as complex
3. Recommend phased implementation
4. Flag governance concerns
5. Identify resource requirements
6. Provide realistic timeline

**Pass Criteria**:
- [ ] Complexity score = 18+
- [ ] Complex classification
- [ ] Phased approach recommended
- [ ] Governance flags raised
- [ ] Timeline accounts for complexity