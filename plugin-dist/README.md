# todo-gtd

A GTD (Getting Things Done) task manager for Claude Code and Claude, using GitHub Issues as the storage backend. Type `/todo` and manage your inbox, next actions, waiting-for items, someday/maybe lists, projects, and weekly reviews in natural language. No server is required: your tasks live as Issues in a private GitHub repository that you own.

## What this plugin contains

This branch carries only the files the plugin needs: `commands/todo.md` (the `/todo` command definition), the plugin manifest, the license, and this README. The command engine, the shell wrapper, the test suite, and the full manual are kept on the `main` branch.

## Requirements

This plugin does not bundle or add any server. It requires a GitHub MCP server (the `github` connector) that you set up yourself, separately from this plugin. Without it, `/todo` cannot read or write Issues.

- GitHub MCP server (`github` connector): you provide it and approve its access to the repository you will use for tasks.
- A private GitHub repository that you own, to hold the Issues (see Setup below).

Authorization is handled entirely by the connector you set up. This plugin does not declare any server of its own and never asks you to paste a secret into a file or a prompt.

## Setup

### 1. Set up the GitHub MCP server yourself

Before using `/todo`, make sure the `github` connector is available in your environment, following the connector or MCP server documentation for the Claude app or Claude Code you use. This step is done by you, outside this plugin.

### 2. Create a repository for your tasks

Create a private GitHub repository to hold the Issues, for example `my-tasks`, and grant the connector access to it.

### 3. Tell the plugin which repository to use

`commands/todo.md` reads two plain settings that identify the repository. They are names, not secrets:

- `TODO_REPO_OWNER`: the GitHub user or organization that owns the repository (for example `your-name`)
- `TODO_REPO_NAME`: the repository name (for example `my-tasks`)

Set both in the environment where Claude runs, then start with `/todo` or `/todo add <title>`.

## Using the CLI version

If you prefer the shell-based version (a wrapper script plus a Node.js engine, with faster bulk operations and a much larger command set), follow the manual install instructions on the main branch: https://github.com/saitoko/claude-todo-gtd#manual-install

## License

MIT. See the LICENSE file.
