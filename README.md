# Ruby Rails API Architecture Review

Audit an API system across infrastructure, authentication, abuse controls, and application structure.

Use it to audit a repository or design against evidence, identify gaps in authorization, throttling, infrastructure or boundaries, and prioritize fixes.

## Install with one command

With Node.js 22.20 or newer:

```sh
npx skills add mhussain654/ruby-rails-api-architecture-review --skill ruby-rails-api-architecture-review -a claude-code codex github-copilot -g -y
```

Keep only the clients you use. Remove `-g` to install in the current project. The installer fetches [SKILL.md](SKILL.md) from this repository.

| Client | Invoke |
| --- | --- |
| Claude Code or VS Code with GitHub Copilot | `/ruby-rails-api-architecture-review` followed by your task |
| Codex | `$ruby-rails-api-architecture-review` followed by your task |
| Claude or ChatGPT on the web | Upload [ruby-rails-api-architecture-review.zip](ruby-rails-api-architecture-review.zip) through **Plugins → Skills**, then ask to use `ruby-rails-api-architecture-review` |

## Example

> Audit this Rails API and its deployment configuration. Trace authentication, tenant isolation, edge controls, throttling, queues, and module boundaries. Identify gaps and unverified controls.

## Related Rails skills

- [Ruby Rails Code Review](https://github.com/mhussain654/ruby-rails-code-review-skills) — Review a PR, branch, or diff.
- [Ruby Rails API Implementation](https://github.com/mhussain654/ruby-rails-coding-skills) — Implement an API feature, bug fix, or review finding.
- [Ruby Rails API Architecture](https://github.com/mhussain654/ruby-rails-api-architecture) — Design an API system, its modules, and production controls.
