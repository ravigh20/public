# Security Architecture Review: Vendor-Provided MCP Server Hosted On-Premises

## Executive assessment

The reviewed diagram, **“GAI pro-code agent calling an NT-hosted MCP server,”** is primarily an end-to-end runtime sequence (Ask → Sign in → Hand to agent → Pick and call → Check and fetch → Answer). It is useful for explaining request processing but is not sufficient as the primary **security reference architecture** for a vendor-provided MCP server deployed within enterprise-controlled infrastructure.

The primary architecture view should communicate **trust boundaries, identities, authorization enforcement, control ownership, data flows, and security dependencies**. The sequence should be retained as a separate supporting view.

> **Key distinction:** Enterprise hosting does not automatically make vendor-supplied software trusted. Vendor runtime, enterprise platform, and MCP protocol/tool security must be evaluated independently.

## 1. Issues in the current diagram

| Area | Observed limitation | Recommended improvement |
|---|---|---|
| Process-driven layout | A linear user journey dominates the diagram. | Organize by security domains, components, trust boundaries, and enforcement points. |
| Trust boundaries | The boundaries between the app, agent, gateway, MCP server, and tools are unclear. | Draw and label each trust boundary and allowed crossing. |
| Vendor trust | The MCP implementation appears treated as an internal component. | Distinguish vendor-supplied code from enterprise-managed hosting and controls. |
| Authentication vs. authorization | OAuth, OBO, mTLS, and RBAC are placed along the flow without clear decision/enforcement roles. | Identify token issuers, validators, policy decision points (PDPs), and policy enforcement points (PEPs). |
| Identity propagation | Delegated tokens traverse components without visible audiences, scopes, or trust constraints. | Show user, agent/workload, gateway, MCP runtime, and backend identities separately. |
| MCP tool controls | Registry, kill switch, and RBAC appear as scattered callouts. | Show tool onboarding, allowlisting, per-tool authorization, schema validation, and revocation as a dedicated control set. |
| Control ownership | Numbered markers do not explain implementation or accountability. | Mark vendor-owned, enterprise-owned, shared, and inherited controls. |
| Network protection | Private AKS, firewall, and private endpoints are shown but ingress/egress rules are not explicit. | Show permitted flows, segmentation, DNS, egress policy, and private connectivity. |
| Monitoring | SIEM and telemetry tools appear as peripheral icons. | Identify event producers, required fields, alerting, retention, and incident response ownership. |
| Data security | Data retrieval is shown without classification or exfiltration safeguards. | Show minimization, sensitive-data filtering, tool-response handling, and downstream authorization. |

## 2. Security domains for vendor-provided MCP software

### A. Vendor software and supply-chain security

- Approved vendor and software provenance; signed images/artifacts and SBOM.
- Dependency, vulnerability, and patch management with remediation SLAs.
- Review vendor tool handlers, dependencies, runtime privileges, and filesystem access.
- Restrict vendor support access and any vendor-originated telemetry or callbacks.
- Controlled upgrades, configuration baselines, change approval, and rollback.

### B. Enterprise hosting and platform security

- Isolated deployment and least-privilege workload identity.
- Approved ingress, deny-by-default egress, segmentation, and private endpoints where appropriate.
- Managed secrets, certificates, rotation, and credential-access policies.
- Container/runtime hardening, image scanning, and runtime threat detection.
- Centralized audit collection, alerting, incident response, and recovery procedures.

### C. MCP protocol, tool, and data security

- Authenticate MCP clients and authorize access to MCP capabilities.
- Authorize each tool invocation and, where relevant, each target resource/action.
- Control tool registration, discovery, schema changes, and emergency disablement.
- Validate tool names, arguments, schemas, outputs, and untrusted tool content.
- Mitigate prompt injection, tool poisoning, confused-deputy risks, and exfiltration.
- Ensure backend services independently enforce applicable access rules.

## 3. Recommended primary security architecture layout

Organize the diagram into the following security domains rather than a timeline:

```text
[1. Consumer / Agent Domain]
  User | Business Application | AI Agent | Enterprise Identity
                     |
             [Trust Boundary]
                     v
[2. Enterprise MCP Access / Security Gateway]
  Client authentication | Token validation | Audience/scope checks
  Policy enforcement | Rate limits | Audit | Routing
                     |
             [Trust Boundary]
                     v
[3. Vendor MCP Server Runtime — Enterprise Hosted]
  Vendor-supplied software | Tool registry/handlers | Input/output validation
  Workload identity | Runtime isolation | Tool authorization enforcement
                     |
             [Trust Boundary]
                     v
[4. Enterprise Tools and Data Domain]
  Tool APIs | Backend services | Databases | Resource-level authorization

[5. Cross-Cutting Security Services]
  IAM/PAM | Secrets/PKI | Network controls | SIEM/SOC | DLP
  Vulnerability management | Supply-chain controls | Runtime protection
```

**Important:** This is a logical control layout, not a mandate to deploy a specific gateway or policy product. The actual design must identify which component enforces each requirement and prevent bypass paths.

## 4. Identity and authorization design expectations

1. **Separate identities:** Explicitly distinguish the human user, agent/workload, MCP client, MCP server runtime, and downstream service identity.
2. **Token boundaries:** Document issuer, audience, scopes/roles, lifetime, proof-of-possession or sender constraints where supported, and validation point for each token.
3. **Delegation:** Use OBO only where supported and appropriate. Do not assume a token accepted by the MCP server can be forwarded to a backend unchanged.
4. **Per-tool authorization:** Evaluate permission for the specific tool and operation, not merely access to the MCP endpoint.
5. **Backend enforcement:** Enforce resource-level access at the backend; gateway checks alone must not substitute for data authorization.
6. **Least privilege:** Constrain vendor runtime permissions and service identities to the smallest necessary scope.
7. **mTLS distinction:** mTLS authenticates peers and protects the channel; it does **not** itself authorize a user or agent to invoke a tool.

## 5. Security Authority review questions

1. Which component authenticates the MCP client, and which component validates access tokens?
2. What identity does the vendor MCP server execute under, and what privileges does it hold?
3. Where are tool-level authorization decisions made and enforced?
4. How are end-user identity and delegated authorization propagated across boundaries?
5. Can the vendor runtime bypass the gateway or directly reach enterprise data stores?
6. What outbound connections, telemetry, updates, and support channels can the vendor software initiate?
7. Who approves new tools, schema changes, and tool permission changes?
8. How are tool arguments and outputs validated against injection and exfiltration risks?
9. What prevents compromise of one MCP workload from reaching other workloads, secrets, or systems?
10. Who owns vulnerability remediation, logging, detection, incident response, and emergency shutdown?

## 6. Deliverables expected for approval

| Artifact | Purpose |
|---|---|
| **Security reference architecture (primary)** | Components, trust boundaries, allowed flows, controls, enforcement points, and ownership. |
| **Runtime authentication/authorization sequence (supporting)** | Sign-in, token issuance/exchange, MCP invocation, tool authorization, backend access, and response handling. |
| **Control responsibility matrix** | Enterprise vs. vendor vs. application vs. inherited controls, with evidence and owners. |
| **Data-flow and connectivity matrix** | Source/destination, protocols, ports, identities, data classifications, and egress paths. |
| **Threat model and exception register** | Abuse cases, mitigations, residual risks, and approvals. |

## 7. Suggested feedback to the architecture team

> The current diagram appears more like an end-to-end process flow than a security reference architecture.
>
> For a vendor-provided MCP server hosted within our environment, I suggest restructuring it around architectural components, trust boundaries, security enforcement points, and control ownership.
>
> The diagram should clearly distinguish vendor-managed software capabilities from enterprise-managed infrastructure and security controls. It should also show where authentication, authorization, identity propagation, tool-level access control, network segmentation, data protection, and monitoring are enforced.
>
> The existing flow would be useful as a separate runtime sequence diagram, while the primary security architecture should focus on how the solution is secured rather than the order in which activities occur.

## 8. Decision principle

The primary architecture should answer:

**What are we trusting, what are we protecting, which controls enforce that protection, and who owns those controls?**

The transaction sequence remains useful but should be secondary to these architectural questions.
