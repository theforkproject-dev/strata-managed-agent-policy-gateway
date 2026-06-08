# Strata Managed Agent Policy Gateway

Public Tinfoil config repo for the Attexa Managed Agent policy gateway POC.

This config exposes a small REST policy gateway for Claude Managed Agents. The gateway collects Level 2 policy quorum from Fly-hosted policy witnesses and returns a signed quorum-backed decision to the Managed Agent Workbench before `user.tool_confirmation` is sent.

This repo is the public measurement/config surface:

- pinned image digest
- Tinfoil resource config
- exposed HTTP paths
- non-secret runtime settings

The gateway is not an MCP execution gateway. For Claude built-in tools, it provides policy-confirmation enforcement: the Workbench asks the gateway whether a pending tool request should be allowed, denied, or escalated before forwarding confirmation to Anthropic.
