<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/bindable-logotype-white-blue-tm-transparent.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/bindable-logotype-preferred-navy-blue-tm-transparent.svg">
  <img src="./assets/bindable-logotype-preferred-navy-blue-tm-transparent.svg" alt="Bindable AI™" width="280" height="103">
</picture>

Bindable AI is an action governance service for AI agents. It helps you control the actions your agents take and give your customers independently verifiable accountability records.

[Get started](#get-started)

## What Bindable does

Bindable provides three capabilities:

- **Identity:** Give your agent a persistent identity associated with the person or organization accountable for it.
- **Action Review:** Bindable evaluates a proposed action and records its decision before the action can be released.
- **Action Gate:** The Gate releases or blocks the proposed action based on the review and reports the outcome.

Choose an Action Governance mode for each agent. Tracking mode records review decisions and reported outcomes without adding customer-defined action restrictions. Control mode also evaluates proposed actions against customer-defined business conditions. You can switch between the modes at any time.

## What you can do with Bindable

The same integration can support Tracking and Control modes. For example:

| Agent | Tracking mode | Control mode |
| --- | --- | --- |
| **Customer support agent** | Keep a verifiable record of refund requests and their reported Gate outcomes to reconcile with payment records. | Release refunds up to $100 for eligible returns. Block requests that exceed the limit or violate your return policy. |
| **Coding agent** | Review which deployment requests the Gate released before an incident. | Release production deployment requests only when automated tests have passed and the release has been approved. |
| **Personal assistant** | Review purchase requests the Gate released and reconcile them with actual charges. | Release purchases from approved vendors within a defined spending limit. Block purchases outside those conditions. |

## How it fits into your agent stack

Keep your existing agent, model, harness and tools. Add an Action Gate at a point in the action path you control, before a selected tool call, API request or workflow step executes.

The Gate submits the proposed action to Bindable for review and enforces the recorded decision. The Gate governs only actions routed through it. A recorded release does not establish that the downstream operation completed.

![A generic agent harness with user and LLM request and response paths, memory and session state connected to the agent loop, and Bindable Action Gate before selected tool execution. Hosted Action Review sits outside the harness.](./assets/bindable-generic-agent-harness.svg)

### Configurations  
The Gate can be placed at the selected action boundary in different harnesses:

[![Agent harness examples for Claude Code, Codex, Hermes and OpenClaw, and OpenCode, showing Bindable Action Gate before selected tool execution and hosted Action Review outside the harness.](./assets/bindable-in-agent-harnesses.svg)](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses)

These examples show Bindable integrated at tool-call boundaries. You can also embed an Action Gate directly in your application code to govern specific functions and workflow steps before they execute.

## Get started

Bindable's basic service is free, but you need an account to use the service. Two ways to start:

<table>
  <tr>
    <td><a href="https://github.com/bindable-ai/cli"><img src="./assets/bindable-cli-button.svg" alt="Bindable CLI" width="178" height="44"></a></td>
    <td>Start from your terminal. The CLI guides you through the signup process.</td>
  </tr>
  <tr>
    <td><a href="https://developers.bindable-ai.com/register"><img src="./assets/bindable-signup-button.svg" alt="Sign up online" width="178" height="44"></a></td>
    <td>Register directly in your browser.</td>
  </tr>
</table>

### Start with Claude Code

With Python 3.10 or newer and `pipx` installed, run:

```bash
pipx install bindable
bindable setup --client claude-code --name "My agent"
```

Follow the CLI and client prompts to register or sign in and connect your agent. Check the connection with:

```bash
bindable gate status --agent "My agent"
```

See the [Bindable CLI quickstart](https://github.com/bindable-ai/cli#quick-start) for further instructions.

### Integrate with your application

Explore the released implementations in the [Bindable Gate repository](https://github.com/bindable-ai/gate):

- [Python Library Gate](https://github.com/bindable-ai/gate/blob/main/docs/install/steps/python-app.md)
- [Local MCP Gate](https://github.com/bindable-ai/gate/blob/main/docs/install/steps/any-mcp-client.md)
- [OpenClaw and NemoClaw Runtime Plugin](https://github.com/bindable-ai/gate/blob/main/docs/install/steps/openclaw.md)
