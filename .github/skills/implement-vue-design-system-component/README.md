# Using the Vue Design System Component Skill

## What it does

The [skill](./SKILL.md) guides an AI coding agent through implementing or
extending a Vue component: reference API review, component code, design tokens,
accessibility, unit tests, Storybook stories, exports, and verification.

It is repository-local, stored at
`.github/skills/implement-vue-design-system-component/SKILL.md`.
It does not install a CLI command or run automatically by itself.

## Use it in VS Code

1. Open this repository in VS Code.
2. Open an AI chat in a mode that can edit files and run checks, such as
   GitHub Copilot's Agent mode.
3. Ask the agent to use the skill by name and describe your component. Include
   the reference documentation URL and any intentional API differences.
4. Review the resulting changes, API/token mapping tables, and check results.

### Build a new component

Copy this into chat:

```text
Use the implement-vue-design-system-component skill to implement BTreeSelect.
Reference: https://ant.design/components/tree-select

Follow AGENTS.md and the skill workflow. Include the component, public exports,
Nuxt auto-registration, unit tests, and Storybook stories. Report API adaptations,
token mappings, accessibility notes, and verification results.
```

Replace the component name and reference URL for another component.

### Extend an existing component

```text
Use the implement-vue-design-system-component skill to extend BSelect.
Reference: https://ant.design/components/select

Scope: improve keyboard navigation and focus return when the popup closes.
Preserve the existing public API and unrelated behavior. Add focused regression
tests and update the Accessibility story. Run the required checks.
```

### Limit the scope explicitly

Add constraints to either prompt when needed:

```text
Only implement the single-selection behavior in this request. Identify omitted
reference features in the parity table; do not claim full API parity.
Do not add dependencies or change existing public APIs without asking first.
```

## If the agent does not discover the skill

Skill support and discovery depend on the AI tool and its settings. Start a new
chat after adding the skill if the current chat does not list it.

You can also attach [SKILL.md](./SKILL.md) using the chat's file attachment
control, or explicitly ask:

```text
Read .github/skills/implement-vue-design-system-component/SKILL.md and follow
its workflow to implement BTreeSelect using
https://ant.design/components/tree-select.
```

Attaching the file provides its instructions even when native skill discovery
is unavailable; it does not enable native skill support. Do not rely on a
`/implement-vue-design-system-component` slash command unless your AI tool
actually exposes one.

## Reuse and share

- **Later in this repository:** use the skill name again in a new request.
- **With teammates:** commit this skill directory so it is available when they
  check out the repository.
- **In another repository:** copy the directory into that repository's supported
  skills location. Adapt the repository-specific paths, theme conventions,
  commands, and Nuxt integration guidance before using it.

The skill is tailored to this design system; it is not installed globally.
For project conventions, see [AGENTS.md](../../../AGENTS.md). For story
structure, see [STORY_FORMAT.md](../../../docs/STORY_FORMAT.md).
