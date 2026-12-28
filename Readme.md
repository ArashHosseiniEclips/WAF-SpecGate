<img width="1280" height="820" alt="workflow" src="https://github.com/user-attachments/assets/ec128c66-8d62-45ba-a70b-bc02f19fa371" />

# WAF-SpecGate

**MCP-driven API onboarding for F5 BIG-IP Advanced WAF.**

From a Jira Service Portal request to an approved WAF policy change: validate an OpenAPI 3 JSON specification, generate a standardized Excel workbook for review, and apply the approved change to F5 BIG-IP.

![WAF-SpecGate workflow: Jira intake, MCP tool calls, Python processing, human approval, and F5 WAF deployment. Live traffic follows a separate path through the BIG-IP virtual server.](docs/workflow.gif)

[View the static diagram](docs/workflow.png)

## Reference architecture

The diagram shows the **proposed workflow**. It separates policy management from live API traffic. Product and protocol support should be verified on the target BIG-IP release before deployment.

### Control plane — ticket to approved policy change

1. **Intake.** The requester opens a Jira Service Portal ticket and attaches an OpenAPI 3 JSON file. Jira is the request record; Confluence is the source of runbooks and supporting documentation, not a ticket-routing hop.
2. **Gather context through MCP.** The Analyst Agent runs in an MCP host. An Atlassian MCP connection can read permitted Jira and Confluence context. For Atlassian Cloud, Rovo MCP is one option; verify attachment access separately for your environment.
3. **Process through MCP.** A separate MCP client in the host connects to the SpecGate MCP server. The server exposes scoped tools that invoke Python to validate the input, generate the standardized `.xlsx` workbook, and prepare a proposed policy change. MCP is the tool interface; Python does the validation and transformation. If Python is deployed as a separate service, that backend call can use REST independently of MCP.
4. **Review.** An authorized reviewer checks the workbook, proposed change, and target environment. The deployment service must verify that approval is for that exact change and target. The agent is not the approver.
5. **Apply and verify.** The MCP deploy tool verifies approval before sending the change to the F5 management endpoint through a restricted management firewall. Verify that the WAF policy is associated with the intended virtual server (VIP), then record the outcome and change reference in Jira. The Excel workbook is a review artifact, not an assumed native F5 import format; the F5 adapter uses a format supported by the target deployment.

### Data plane — live API traffic

`API client → BIG-IP virtual server (VIP / load balancing + attached WAF policy) → backend pool`

Jira, Confluence, MCP, the agent, and the management firewall shown above are not hops in this live request path. Any perimeter firewall in your actual network is separate from the management firewall in this diagram. This diagram shows the REST/OpenAPI onboarding path. Native gRPC services typically use Protocol Buffer (`.proto`) definitions; validate HTTP/2 transport and WAF inspection coverage for your exact F5 product, release, and configuration before treating gRPC as supported.

## Deployment safeguards

- Treat ticket text, attachments, and Confluence pages as untrusted data. They should not grant tool permissions or override approval rules.
- Separate read/prepare permissions from deploy permissions. Use least-privilege service credentials and restrict access to the F5 management interface.
- Test in staging, keep the previous policy revision available for rollback, and log the ticket ID, target VIP, and applied policy revision.

## References

- [Model Context Protocol: Architecture overview](https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture)
- [Atlassian Rovo MCP: Jira and Confluence integration](https://developer.atlassian.com/cloud/rovo-mcp/)
- [F5: Associating an Advanced WAF policy with a virtual server](https://clouddocs.f5.com/products/orchestration/terraform/latest/BIG-IP/awaf-integration/awaf-policybuildersingle.html)
- [F5: gRPC Support on BIG-IP](https://my.f5.com/manage/s/article/K61517014)
