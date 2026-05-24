# Tools Configuration

## Purpose

Configure tools that extend the agent's capabilities to interact with external systems, call APIs, trigger workflows, and complete transactional operations.

---

## Tool Types

| Tool Type | Description | Example |
|-----------|-------------|---------|
| **Built-in actions** | Pre-built Microsoft actions | Email, Calendar, Teams |
| **Connectors** | Power Platform connectors | SharePoint, Dataverse, SQL Server |
| **MCP (Model Context Protocol)** | Custom MCP servers | Internal APIs, proprietary systems |
| **Workflows** | Power Automate flows | Complex business process automation |
| **Custom connectors** | REST API connections | External web services |

---

## Tool Limits

| Metric | Limit | Recommendation |
|--------|-------|----------------|
| **Max tools per agent** | `128` | Keep under `25-30` for optimal performance |
| **Tools per child agent** | `128` | Each child agent has independent set |

---

## Adding a Tool

### Process

1. Navigate to the **Tools** page for your agent
2. Select **Add a tool**
3. Choose tool type:
   - **Model Context Protocol** (MCP)
   - **Power Platform connector**
   - **Workflow (Power Automate)**
4. Configure connection and authentication
5. Configure tool details

---

## MCP Server Configuration

### Configuration Items

| Setting | Type | Description |
|---------|------|-------------|
| **Server Name** | string | Display name for the MCP server |
| **Description** | string | Server purpose and capabilities |
| **Connection Status** | enum | `Connected \| Disconnected \| Error` |
| **Tools** | array | Available tools exposed by the MCP server |
| **Resources** | array | Read-only resources (requires MCP server owner config) |

### Tool Configuration

| Setting | Type | Required | Description |
|---------|------|----------|-------------|
| **Name** | string | Yes | Display name for the tool |
| **Identifier** | string | Yes | Unique identifier (camelCase recommended) |
| **Description** | string | Yes | What the tool does and when to use it |
| **Response Mode** | enum | No | `Generated` or `PassThrough` |

### Input Parameters

| Setting | Type | Required | Description |
|---------|------|----------|-------------|
| **Name** | string | Yes | Parameter name |
| **Description** | string | Yes | What this input is for |
| **Type** | enum | Yes | `String`, `Number`, `Boolean`, `Array`, `Object` |
| **IsRequired** | boolean | No | Whether this input must be provided |
| **IsAutomatic** | boolean | No | Whether agent auto-collects this input |

### Tool Description Examples

| Quality | Example |
|---------|---------|
| **Good** | `"Retrieves employee onboarding status from Workday. Use when HR needs to check if new hire equipment is ready. Returns: employee name, start date, equipment status, system access."` |
| **Bad** | `"Workday connector"` |

> **Best Practice**: Include the return format in descriptions so the agent knows what to expect.

---

## Connector Configuration

### Connection References

| Setting | Type | Description |
|---------|------|-------------|
| **Connection Name** | string | Unique name for this connection |
| **Connection Type** | enum | `Microsoft365`, `Dataverse`, `SharePoint`, etc. |
| **Authentication** | enum | `OAuth2`, `API Key`, `Basic` |

```yaml
connections:
  - name: "SharePoint Connection"
    type: "Microsoft365"
    authType: "OAuth2"
  - name: "Dataverse Connection"
    type: "Dataverse"
    authType: "OAuth2"
```

### Tool Properties

| Property | Required | Description |
|----------|----------|-------------|
| **Name** | Yes | Unique identifier for the tool |
| **Description** | Yes | Informs agent when to use; be specific |
| **Input parameters** | No | Data tool requires from user/context |
| **Output format** | No | What tool returns after execution |
| **Connection** | Yes | Authenticated connection to target system |

---

## Dynamic Tool Configuration

### System Variable: System.ClientPluginActions

Define tools dynamically based on hosting client context:

```yaml
- kind: SetVariable
  id: setVariable_76NZWK
  variable: System.ClientPluginActions
  value: |-
    =[
      {
        Description: "Retrieves the content of a powerpoint slide",
        Identifier: "GetSlideContent",
        Name: "GetSlideContent",
        Response: {mode: "Generated"},
        Inputs: [
          {
            Description: "The page number to retrieve",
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

## Agent Architect Tool Configuration

### Required Tools

| Tool | Purpose | Configuration |
|------|---------|---------------|
| **YAML Blueprint Generator** | Generates structured blueprints | Built-in logic, no external config |
| **Complexity Calculator** | Scores workflow complexity across 5 dimensions | Built-in logic, no external config |

### Optional Tools

| Tool | Purpose | When to Enable |
|------|---------|----------------|
| **Power Automate** | Trigger notification workflows | Escalation requires human notification |
| **Dataverse** | Store/retrieve blueprints | Enterprise stores agent data |
| **SharePoint** | Access enterprise documents | Accessing policy documents |

> **Note**: Agent Architect is primarily a reasoning agent. It does NOT execute actions against enterprise systems. Tools for demonstrations should be documented in blueprint's `recommended_components` section.

---

## Tool Selection Behavior

| Orchestration Mode | Behavior |
|-------------------|----------|
| **Generative** | Agent auto-selects tools based on description; auto-collects inputs; incorporates results |
| **Classic** | Tools must be called explicitly from topic nodes; no auto input collection |

---

## Enterprise Considerations

| Consideration | Implication |
|---------------|-------------|
| **Security** | Tools require authenticated connections; all calls should be audited |
| **Rate limits** | External APIs have limits; consider caching and throttling |
| **Error handling** | Tools may fail; define fallback behavior and error messages |
| **Description quality** | Poor descriptions cause wrong tool selection; be specific |
| **Tool count** | Too many tools (>30) degrades performance; prioritize quality |

---

## Common Failure Modes

| Failure Mode | Root Cause | Prevention |
|-------------|-----------|------------|
| Wrong tool selected | Vague description | Write specific, scenario-based descriptions with return formats |
| Missing inputs | Agent cannot collect required data | Design clear input requirements with descriptions |
| Tool unavailable | Connection issue or auth expiry | Test connections regularly; implement re-authentication |
| Rate limit hit | Too many tool calls | Implement caching, throttling, and batching |
| Generic responses | Tool results not properly used | Add explicit instructions for using tool outputs |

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
| 1.1.0 | 2026-05-24 | Reformat with result-first configuration items |
| 1.0.0 | 2026-05-23 | Updated with real Copilot Studio tools configuration from official documentation |