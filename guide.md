# Treffas Claude plugin

This folder is the Claude plugin bundle. It is separate from the Treffas MCP server in `treffas-mcp`. The plugin teaches Claude how to use the connector. The connector stays at `https://mcp.treffas.com/mcp`.

Submit the MCP server as an MCP connector and this folder as a plugin bundle. Anthropic lists them separately.

## What the directory checks

| Requirement | File |
| --- | --- |
| Manifest | `.claude-plugin/plugin.json` |
| Remote connector, HTTPS, no secrets | `.mcp.json` |
| Skills with `name` and `description` | `skills/*/SKILL.md` |
| Listing description, 40 or more words, outside code blocks | `README.md` |
| License | `LICENSE` and `license` in `plugin.json` |
| No macOS or Windows junk files | `.gitignore` |

`name` is `treffas`. It stays lowercase, uses the product name, and does not use a reserved word such as `claude`, `plugin`, or `mcp` as the whole name. Raise `version` on each release.

## Before you submit

1. Put this folder in a GitHub repository. The repository can be private during validation and must be public before the listing goes live.
2. From the parent folder, run `claude plugin validate ./treffas-plugin`.
3. Open [claude.ai/directory/manage](https://claude.ai/directory/manage), choose Submit new, then Plugin bundle.
4. Enter the repository. If this folder is not the repository root, set the plugin path to the folder that contains `.claude-plugin/plugin.json`.
5. Validate, fix every Blocking finding, and validate again.
6. On Data handling, say the plugin reads and writes Treffas account data through `mcp.treffas.com` only, stores nothing itself, and is not for people under 18.

Do not put API tokens, OAuth client secrets, or reviewer passwords in this folder.
