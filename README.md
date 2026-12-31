# AIBrain Developer Assistant

A project-aware engineering skill for building and reviewing **AIBrain**, a secure, independent, multi-model personal AI assistant.

It helps developers understand the public AIBrain architecture, plan safe changes, review implementation claims, and work consistently with the project's security boundaries.

## What makes it different

This is not a generic code-review checklist. It focuses on three AIBrain engineering concerns:

1. **Multi-model architecture** — provider-neutral interfaces, routing, bounded fallback, and honest provider capability reporting.
2. **Personal AI foundations** — tenant-isolated memory, explicit adaptation approval, and clear separation between stored metadata and implemented intelligence.
3. **Permission-controlled automation** — authorization-bound actions, conservative handling of uncertain outcomes, and no automatic retry of potentially duplicated external side effects.

## Install

This repository follows the Agent Skills format and includes a root `SKILL.md`.

You can use the repository with compatible skill-loading tools that support GitHub repositories. For example, with the skills CLI:

```bash
npx skills add Ahmadib12/aibrain-developer-assistant
```

Check the CLI's current documentation for supported installation options and client compatibility.

## Repository contents

- `SKILL.md` — skill instructions and operating workflow.
- `references/project-baseline.md` — project facts and current capability boundaries based on the public AIBrain README.
- `references/safe-change-checklist.md` — practical review checklist for code changes.

## Scope and limitations

The skill provides project-aware guidance. It does not itself connect to AIBrain, call model providers, access private repositories, run commands, deploy services, or authorize external actions.

It must not claim that a feature is implemented merely because it appears in the product vision, a design document, a schema, or a registered capability.

## Security principles

- Treat agent activation, task assignment, and coordination as separate from authorization.
- Never infer user consent from silence, context, or a previous unrelated approval.
- Require explicit, appropriately scoped authorization for consequential actions.
- Do not automatically retry an external operation when its outcome may be unknown.
- Keep secrets, private keys, tokens, and personal data out of source control and logs.
- Report uncertainty and unverified claims clearly.

## Source project

- AIBrain: https://github.com/Ahmadib12/AIBrain

The skill's project baseline is intentionally conservative and should be refreshed when the source project's public documentation changes.

## License

MIT. See [LICENSE](LICENSE).
