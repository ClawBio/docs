---
title: Migrating from the ClawBio MCP Server
description: How to replace an existing ClawBio MCP client configuration with Agent Skills or the CLI.
---

# Migrating from the ClawBio MCP Server

ClawBio 0.8.0 removed the built-in MCP server (`clawbio mcp`).

## Migrate

1. Remove the ClawBio server entry from your MCP client configuration.
2. Switch to [Agent Skills or direct CLI integration](../contributing/framework-integration.md). For Claude Code plugin setup, see the [quickstart](../index.md#quick-install-already-have-python).
3. Browse the [Skill Library](../skills/index.md) for available skills and their usage.

ClawBio skills that connect to third-party MCP servers can still use those integrations.
