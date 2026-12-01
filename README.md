# Ustas Skills for AI Agents

Personal development workflows for Codex and Claude Code.

## Development workflow

[Development workflow](skills/development-workflow/SKILL.md) contains the development rules in Turkish. Use it to investigate a bug, assess a feature request, prepare a release, or draft a Jira comment.

The agent can inspect code and run existing tests. Before editing code, tests, or configuration, it explains the evidence, proposed change, affected projects, and verification plan, then waits for your approval. Jira access is read-only. The agent gives you a draft to post yourself.

## Install

With Node.js 22.20 or later, install the skill from GitHub for both agents across your projects. For a private repository, use an account with read access. [Skills CLI documentation](https://github.com/vercel-labs/skills/blob/main/docs/commands.md#skills-add)

```sh
npx skills add ustaserif/ustas_skills --skill development-workflow --global --agent codex claude-code
```

To try an unpublished change, run this command from the root of your local clone.

```sh
npx skills add . --skill development-workflow --global --agent codex claude-code
```

## Use

In a new session, use the prompt for your agent. These examples ask it to investigate an intermittent balance issue.

| Agent | Prompt |
| --- | --- |
| Codex | `$development-workflow Aktarma sonrası bakiyenin neden bazen sıfır göründüğünü incele.` |
| Claude Code | `/development-workflow Aktarma sonrası bakiyenin neden bazen sıfır göründüğünü incele.` |

For a Jira issue, provide its key if the agent has read access, or paste the report into the conversation.

## Update

After a change reaches the repository's default branch, update a GitHub installation on your machine.

```sh
npx skills update development-workflow --global
```

If you installed from a local clone, rerun the local install command to pick up your edits. To switch to GitHub as the update source, run the GitHub install command once.
