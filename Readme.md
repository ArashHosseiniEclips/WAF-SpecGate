<img width="1120" height="490" alt="workflow" src="https://github.com/user-attachments/assets/ba854d08-8d19-446d-b25d-eee54f821320" />
# WAF-SpecGate

**From Jira request to F5 WAF import — an MCP-assisted workflow for API onboarding.**

WAF-SpecGate takes an OpenAPI 3 JSON specification, converts it into a standardized Excel workbook, and automates the import into F5 WAF. The workflow starts with a request in Jira Service Portal, uses Confluence for context, and connects the analyst agent to a Python automation step.

`OpenAPI 3 JSON` → `Standardized Excel (.xlsx)` → `F5 WAF Import`

## Automation flow

![Animated workflow from client request through Jira, Confluence, MCP, Python, firewall, F5 WAF, and F5 load balancer](docs/workflow.gif)

1. **Request intake:** The client submits a ticket through Jira Service Portal.
2. **Context:** Confluence provides supporting documentation for the request.
3. **Orchestration:** MCP (Model Context Protocol) connects the analyst agent to workflow tools.
4. **Execution:** The analyst agent calls the Python automation via REST API. Python processes the OpenAPI 3 JSON and generates the standardized Excel workbook.
5. **Import:** The automation reaches F5 WAF through the firewall boundary and performs the import. The F5 load balancer is shown as deployment context.

> The animation traces the onboarding workflow, not the live client traffic path. The Excel workbook is an intermediate artifact; the actual import payload depends on the F5 product and configuration.

## Interfaces and formats

- **REST API:** Interface shown between the analyst agent and Python automation.
- **gRPC:** Interface in the project scope; no gRPC hop is assumed in the diagram.
- **MCP:** Tool integration for the analyst agent.
- **OpenAPI 3 JSON / XLSX:** Input specification and standardized intermediate workbook.

## Deployment considerations

Validate the specification before import, scope F5 credentials to the required operations, and test against a non-production target before applying changes to production. Keep credentials and real ticket data out of the repository.
