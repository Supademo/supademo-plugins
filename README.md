# Supademo plugins

Plugins for creating, personalizing, organizing, and analyzing interactive product demos with Supademo.

This repository is generated from Supademo's main repository on every plugin release. Do not edit it by hand: changes made here are overwritten by the next release.

## Packages

| Folder | Package |
| --- | --- |
| [`claude/`](claude/README.md) | The Supademo plugin for Claude: 25 workflow skills and the Supademo MCP connector at `https://mcp.supademo.com/mcp`. |
| [`openai/`](openai/README.md) | The Supademo plugin for ChatGPT and Codex: the same skills, the OpenAI manifest, and its icons. |

## Install in Claude Code

```text
/plugin install supademo --marketplace Supademo/supademo-plugins
```

See the [Claude README](claude/README.md) for account setup, the included workflows, data handling, and support.

## Releases

Each release has the OpenAI plugin ZIP, built from `openai/`, attached.

## License

The plugin files are available under the [MIT License](LICENSE). Access to the Supademo service is governed by its [terms](https://supademo.com/terms).
