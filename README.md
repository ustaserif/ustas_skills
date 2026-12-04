# Ustas Skills for AI Agents

Personal development workflows for Codex and Claude Code.

## Request delivery

[Request delivery](skills/request-delivery/SKILL.md) contains the development rules in Turkish. Use it to investigate a bug, assess a feature request, prepare a release, or draft a Jira comment.

The agent can inspect code and run existing tests. Before editing code, tests, or configuration, it explains the evidence, proposed change, affected projects, and verification plan, then waits for your approval. Jira access is read-only. The agent gives you a draft to post yourself.

## Engineering design

[Engineering design](skills/engineering-design/SKILL.md) covers both designing new systems from scratch and improving existing infrastructure, data structures, and software flows. It defines success for a real use case, checks the codebase for relevant solutions, and draws on external research before choosing a design. Tests guide implementation and help preserve component boundaries as the code is simplified.

## Install

With Node.js 22.20 or later, install the skill from GitHub for both agents across your projects. For a private repository, use an account with read access. [Skills CLI documentation](https://github.com/vercel-labs/skills/blob/main/docs/commands.md#skills-add)

```sh
npx skills add ustaserif/ustas_skills --skill request-delivery --global --agent codex claude-code
```

To try an unpublished change, run this command from the root of your local clone.

```sh
npx skills add . --skill request-delivery --global --agent codex claude-code
```

To install the design skill, use `engineering-design` as the skill name in either command.

## Use

In a new session, use the prompt for your agent. These examples ask it to investigate an intermittent balance issue.

| Agent | Prompt |
| --- | --- |
| Codex | `$request-delivery Aktarma sonrası bakiyenin neden bazen sıfır göründüğünü incele.` |
| Claude Code | `/request-delivery Aktarma sonrası bakiyenin neden bazen sıfır göründüğünü incele.` |

For a Jira issue, provide its key if the agent has read access, or paste the report into the conversation.

For design work, try `$engineering-design Durak listesi ve harita ekranındaki arama akışlarını incele. Ortaklaştırabileceğimiz kuralları ve her ekrana ait kalması gereken durumu tasarla.` In Claude Code, invoke the skill with `/engineering-design`.

## Update

After a change reaches the repository's default branch, update a GitHub installation on your machine.

```sh
npx skills update request-delivery --global
```

If you installed from a local clone, rerun the local install command to pick up your edits. To switch to GitHub as the update source, run the GitHub install command once.
