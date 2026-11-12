Here’s the revised feedback to PwC, with **specific examples from their MCP diagram incorporated directly into each feedback point**. The tone is constructive but sets clear expectations.

Hi Team,

Thank you for the work on the MCP security architectures.

I think we can retain the existing diagram format, but we need to make some improvements to ensure these are actionable, consistent, and reusable security reference architectures rather than process flows.

My recommendations are:

1. **Build on the five MCP security patterns already shared.** These should serve as the foundation, with clearly defined common controls, pattern-specific controls, and deviations. For example, the "GAI Pro-Code Agent Calling an NT-Hosted MCP Server" architecture should clearly explain what makes this pattern different from the other four patterns.

2. **Define clear conditions for selecting each MCP pattern.** Each pattern should specify when to use it, prerequisites, assumptions, limitations, and when not to use it. For example, does the NT-hosted MCP pattern apply to both NT-developed and vendor-provided MCP servers deployed within NT infrastructure? What changes if the MCP server is vendor-hosted instead? Application teams should be able to select the appropriate pattern based on defined criteria without ambiguity.

3. **Focus on security architecture rather than process flow.** The current diagram emphasizes the sequence of Ask → Sign in → Hand to Agent → Pick and Call → Check and Fetch → Answer. While this is useful for understanding the interaction, the primary architecture should emphasize components, trust boundaries, security enforcement points, and the controls protecting each interaction.

4. **Clearly show where and how security controls are enforced.** Simply mentioning OAuth, mTLS, RBAC, or other technologies is insufficient. For example, the diagram references MCP RBAC and tool authorization, but it should explicitly identify which component makes the authorization decision, what identity and policies are evaluated, and where enforcement takes place.

5. **Make identity and authorization flows explicit.** The diagram references OBO tokens across the agent, gateway, MCP server, and backend services. It should distinguish user identity, agent/workload identity, and downstream service identity, including token audiences, token exchange boundaries, and where user-level versus application-level authorization is enforced.

6. **Clearly distinguish trust boundaries and control ownership.** For example, when a vendor-provided MCP server is deployed on NT-managed AKS, the architecture should distinguish vendor-supplied software from NT-managed infrastructure. It should also identify who owns runtime security, vulnerability management, network restrictions, secrets, tool governance, and monitoring.

7. **Address MCP-specific security risks and controls.** For example, the diagram includes a tool registry and kill switch, but it should also explain how tools are approved, how unauthorized tool execution is prevented, how tool inputs and outputs are validated, and how malicious or compromised tools are contained.

8. **Make network and data protection controls explicit.** The diagram references private AKS, Azure Firewall, and private connectivity. It should show which connections are permitted, where ingress and egress are controlled, and how sensitive data is protected when moving between the agent, MCP server, and backend systems.

9. **Minimize generic descriptions and focus on architectural decisions.** The objective is not to introduce additional terminology or describe security concepts differently, but to translate our requirements into implementable security controls. For example, stating "authorized tool access" is less useful than identifying the authorization mechanism, policy enforcement point, and required permissions.

10. **Ensure each architecture is independently reviewable and reusable.** Application teams should be able to understand which MCP pattern applies, why it applies, what controls are mandatory, and how to implement them. Security Architecture should be able to validate the implementation objectively without requiring extensive additional interpretation.

I also recommend including a **pattern selection matrix** across all five architectures, covering MCP ownership, hosting location, client type, connectivity, identity model, authorization requirements, data sensitivity, and applicable security controls.

Ultimately, the goal is to establish a consistent set of security reference architectures that help application teams select the right pattern, implement the required controls, and understand the security responsibilities and boundaries.

I suggest refining one existing diagram based on this feedback and using it as the baseline for the remaining patterns.

Thanks!

**The central message:** We should retain PwC's presentation format, but the content must move from describing how the technology works to defining **when each pattern applies, how it must be secured, and how its controls are enforced**.4


Until we have a clear understanding of each MCP pattern, including its applicability, architectural components, trust boundaries, and integration scenarios, it will be difficult to visualize the architecture and comprehensively define the associated security controls and requirements.

The five MCP patterns already shared should serve as the foundation. We should first establish what each pattern represents, when it should be used, and how it differs from the others.

Once these are clearly defined, we can systematically identify the applicable security controls, enforcement points, responsibilities, and implementation requirements.

Otherwise, we risk producing generic diagrams with security terminology rather than actionable and reusable security reference architectures.
