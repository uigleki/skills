# skills

Claude Code skills shared across projects.

## Install

Pick one, so the same skill does not load twice.

### 1. Sync from claude.ai

Works in both local and cloud sessions, and follows this repository.

1. On the [claude.ai plugins page](https://claude.ai/customize/plugins), choose **Add > Add marketplace** and enter `uigleki/skills`.
2. Add the `uigleki-skills` plugin.
3. Turn on **Sync automatically** for the marketplace.
4. Restart Claude Code.

### 2. Install the plugin locally

In Claude Code, on this machine only:

```text
/plugin install uigleki-skills --marketplace uigleki/skills
```

### 3. Copy the skills with `skills`

Also works for other agents, by changing `--agent`:

```bash
pnpx skills add uigleki/skills --skill '*' --global --agent claude-code --yes
```

Run it again to update.

## License

[AGPL-3.0](LICENSE)
