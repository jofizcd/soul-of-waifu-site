# Tool Calling & MCP

A tool is an action the character can request through the app. MCP lets the app use actions exposed by a compatible service. Tool setup is separate from model choice: a model can request an action, while access and confirmation determine whether the app runs it.

## Enable one action and check its effect

Open **Settings → Tool Calling & MCP**. Start with one action whose outcome you can recognize. Check whether it needs confirmation, what the request says, and whether it matches your intent. Use a test window or test material first. If you did not expect the request, decline it and review the enabled tool.

<figure class="doc-shot"><a href="assets/tool_calling_and_mcp_settings_1.png" aria-label="Open full-size screenshot — Tool Calling and MCP overview"><img src="assets/tool_calling_and_mcp_settings_1.png" loading="lazy" decoding="async" alt="Tool Calling and MCP overview"></a><figcaption>Tool Calling and MCP overview</figcaption></figure>

Review the available tool groups before adding services.

<figure class="doc-shot"><a href="assets/tool_calling_and_mcp_settings_2.png" aria-label="Open full-size screenshot — Available tool controls"><img src="assets/tool_calling_and_mcp_settings_2.png" loading="lazy" decoding="async" alt="Available tool controls"></a><figcaption>Available tool controls</figcaption></figure>

Read the status and permission together. A listed action may still be unavailable to run.

<figure class="doc-shot"><a href="assets/tool_calling_and_mcp_settings_3.png" aria-label="Open full-size screenshot — Further controls and action status"><img src="assets/tool_calling_and_mcp_settings_3.png" loading="lazy" decoding="async" alt="Further controls and action status"></a><figcaption>Further controls and action status</figcaption></figure>

For additional actions, check the expected effect and whether approval is needed. Leave only what you intend to use enabled.

## MCP connections and access

Add a service you recognize and review what it can access before running anything. Keep credentials private. If the service is unreachable, check it independently. If it is connected but an action does not run, check the enabled action, model, and approval. Review what remains enabled after testing. For desktop screen access, see [Soul Companion](#/course-soul-companion).

<figure class="doc-shot"><a href="assets/tool_calling_and_mcp_settings_4.png" aria-label="Open full-size screenshot — Additional Tool Calling and MCP settings"><img src="assets/tool_calling_and_mcp_settings_4.png" loading="lazy" decoding="async" alt="Additional Tool Calling and MCP settings"></a><figcaption>Additional Tool Calling and MCP settings</figcaption></figure>

In the additional settings, confirm that you selected the service you intended to use.

<figure class="doc-shot"><a href="assets/tool_calling_and_mcp_settings_5.png" aria-label="Open full-size screenshot — Connection and behavior options"><img src="assets/tool_calling_and_mcp_settings_5.png" loading="lazy" decoding="async" alt="Connection and behavior options"></a><figcaption>Connection and behavior options</figcaption></figure>

Before finishing, check which connections and behaviors remain active. Disable a test service when you no longer need it.
