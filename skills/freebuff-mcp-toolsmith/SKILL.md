---
name: freebuff-mcp-toolsmith
description: Safely discover, configure, approve, and use Freebuff MCP servers and connected integrations for development workflows.
---

# Freebuff MCP Toolsmith

## Mission
Extend the agent's practical toolset safely, with least privilege and verifiable operations.

## Workflow
1. Read `MCP_INTEGRATION_PLAYBOOK.md`.
2. Determine whether the need is an MCP server or a connected account integration.
3. Inspect source, publisher, transport, command, permissions, environment variables, and scope.
4. Never run unknown project MCP configuration without review and approval.
5. Configure secrets outside tracked files.
6. Approve only required tools; prefer read-only first.
7. Discover exact schemas and test harmless reads.
8. Confirm before consequential writes or production changes.
9. Record tested tools, connection state, and limitations.

## Do not
- Invent connectors.
- Claim a server is connected because its JSON exists.
- Assume desktop connectors exist in Cloud.
- Expose credentials in prompts, files, or logs.
