# Tools Configuration

## Purpose

Configure tools that extend the agent's capabilities to interact with external systems, call APIs, trigger workflows, and complete transactional operations.

---

## Tool Types Overview

| Tool Type | Description | Use Case |
|-----------|-------------|----------|
| **Built-in actions** | Pre-built Microsoft actions | Email, Calendar, Teams, etc. |
| **Connectors** | Power Platform connectors | SharePoint, Dataverse, SQL Server, third-party services |
| **MCP (Model Context Protocol)** | Custom MCP servers | Internal APIs, proprietary enterprise systems |
| **Workflows** | Power Automate flows | Complex business process automation |
| **Custom connectors** | REST API connections built with Power Platform | External web services |

---

## Tool Limits

| Metric | Limit | Recommendation |
|--------|-------|----------------|
| **Max tools per agent** | 128 | Keep under 25-30 for optimal performance |
| **Tools per child agent** | 128 | Each child agent maintains its own independent set |

---

## Adding a Tool

### Step-by-Step Process

1. Navigate to the **Tools** page for your agent
2. Select **Add a tool**
3. Choose tool type:
   - **Model Context Protocol** (MCP)
   - **Power Platform connector**
   - **Workflow (Power Automate)**
4. Configure connection and authentication
5. Configure tool details

### MCP Server Addition Flow

```
Add a tool → Model Context Protocol → Select MCP connector →
Authorize connection → Add and configure → View tools and resources
```

---

## MCP Server Configuration

### MCP Settings Page Sections

| Section | Description |
|---------|-------------|
| **Details** | Server name, description, connection status |
| **Tools** | Available tools exposed by the MCP server (names and descriptions) |
| **Resources** | Read-only resources the MCP server provides (requires MCP server owner configuration) |

### MCP Tool Schema

```yaml
Tools:
  - Description: "Informative text about what this tool does"
    Identifier: "unique-tool-identifier"
    Name: "Display Name"
    Response:
      mode: "Generated"  # or "PassThrough"
    Inputs:
      - Description: "What this input parameter is for"
        IsAutomatic: true/false
        IsRequired: true/false
        Name: "Parameter Name"
        PropertyName: "camelCaseName"
        Type:
          '$kind': "String"  # or Number, Boolean, etc.
    Outputs:
      - Description: "What this output represents"
        Name: "Output Name"
        PropertyName: "outputProperty"
        Type:
          '$kind': "String"
```

### Dynamic Tool Configuration via System Variable

Set `System.ClientPluginActions` to define tools dynamically based on hosting client context:

```yaml
- kind: SetVariable
  id: setVariable_76NZWK
  variable: System.ClientPluginActions
  value: |-
    =[
      {
        Description: "this tool retrieves the content of a powerpoint slide",
        Identifier: "GetSlideContent",
        Name: "GetSlideContent",
        Response: {mode: "Generated"},
        Inputs: [
          {
            Description: "The name of the menu for the form to launch",
            IsAutomatic: true,
            IsRequired: true,
            Name: "Page Number",
            PropertyName: "page",
            Type: {'$kind': "Number"}
          }
        ],
        Outputs: [
          {
            Description: "The content of the slide",
            Name: "Slide Content",
            PropertyName: "content",
            Type: {'$kind': "String"}
          }
        ]
      }
    ]
```

---

## Connector Configuration

### Connection References

Connection references (stored in `connectioreferences.mcs.yml`) define authenticated connections used by connectors and actions:

```yaml
# Example connection reference structure
connections:
  - name: "SharePoint Connection"
    type: "Microsoft365"
    authType: "OAuth2"
  - name: "Dataverse Connection"
    type: "Dataverse"
    authType: "OAuth2"
```

### Tool Configuration Properties

| Property | Required | Description |
|----------|----------|-------------|
| **Name** | Yes | Unique identifier for the tool |
| **Description** | Yes | Informs the agent when to use this tool; be specific and scenario-based |
| **Input parameters** | No | Data the tool requires from user or context |
| **Output format** | No | What the tool returns after execution |
| **Connection** | Yes | Authenticated connection to target system |

### Tool Description Best Practices

For generative orchestration, tool descriptions are critical for correct selection:

```markdown
# Good Description Example
"Retrieves employee onboarding status from Workday. Use when HR team needs
 to check if new hire equipment is ready or provisioning is complete.
 Returns: employee name, start date, equipment status, system access status."

# Poor Description Example
"Workday connector"  ← Too vague for agent to know when to use
```

---

## Tool Integration for Agent Architect

### Required Tools

| Tool | Purpose | Configuration |
|------|---------|---------------|
| **YAML Blueprint Generator** | Generates structured blueprints | Prompt-based, built-in logic |
| **Complexity Calculator** | Scores workflow complexity across 5 dimensions | Built-in logic |

### Optional Tools (Enterprise Integration)

| Tool | Purpose | When to Enable |
|------|---------|----------------|
| **Power Automate** | Trigger workflows for notifications | When escalation requires human notification |
| **Dataverse** | Store/retrieve blueprints | When enterprise stores agent data |
| **SharePoint** | Access enterprise documents | When accessing policy documents |

---

## Tool Selection Behavior

### Generative Orchestration

With generative orchestration, the agent automatically:
1. Determines which tool to use based on description
2. Generates questions to collect required inputs
3. Calls the tool with collected parameters
4. Incorporates results into response

### Classic Orchestration

With classic orchestration, tools must be:
- Called explicitly from within topic nodes
- No automatic input collection

---

## Enterprise Considerations

| Consideration | Implication |
|---------------|-------------|
| **Security** | Tools require authenticated connections; all calls should be audited |
| **Rate limits** | External APIs have limits; consider caching and throttling |
| **Error handling** | Tools may fail; define fallback behavior and error messages |
| **Description quality** | Poor descriptions cause wrong tool selection; be specific |
| **Tool count** | Too many tools (>30) degrades performance; prioritize quality over quantity |

---

## Common Failure Modes

| Failure Mode | Root Cause | Prevention |
|-------------|-----------|------------|
| Wrong tool selected | Vague description | Write specific, scenario-based descriptions with return formats |
| Missing inputs | Agent cannot collect required data | Design clear input requirements with descriptions |
| Tool unavailable | Connection issue or auth expiry | Test connections regularly; implement re-authentication |
| Rate limit hit | Too many tool calls | Implement caching, throttling, and batching |
| Generic/ungrounded responses | Tool results not properly used | Add explicit instructions for using tool outputs |

---

## Recommended Defaults

```yaml
tools:
  enabled: true
  max_tools_per_agent: 128
  recommended_tool_count: 25-30
  default_mode: generative  # Agent auto-selects tools based on description
  tool_selection: automatic
  input_collection: automatic

  # Required tools for Agent Architect
  tools:
    - name: "YAML Blueprint Generator"
      type: built-in
      description: "Generates structured YAML blueprints for Copilot Studio agent configuration. Returns complete blueprint with workflows, actors, systems, decisions, approvals, and exceptions."
      inputs:
        - name: "workflow_description"
          type: "string"
          required: true
        - name: "complexity_factors"
          type: "object"
          required: false
      outputs:
        - name: "blueprint_yaml"
          type: "string"

    - name: "Workflow Complexity Calculator"
      type: built-in
      description: "Calculates workflow complexity score across 5 dimensions: actors, systems, decision points, approval depth, and exception handling."
      inputs:
        - name: "actors"
          type: "array"
          required: true
        - name: "systems"
          type: "array"
          required: true
        - name: "decisions"
          type: "number"
          required: true
        - name: "approvals"
          type: "number"
          required: true
        - name: "exceptions"
          type: "number"
          required: true
      outputs:
        - name: "complexity_score"
          type: "number"
          range: "1-10"

  # MCP servers (configured per enterprise)
  mcp_servers: []

  # Power Platform connectors (configured per enterprise)
  connectors: []
```

---

## Version History

| Version | Date | Change |
|---------|------|--------|
| 1.0.0 | 2026-05-23 | Updated with real Copilot Studio tools configuration from official documentation |