# Rocket Skill

Rocket Skill is an agent-agnostic workflow for turning a project's technical documentation into shared context. It works with new and existing repositories. Agents write the first reference, consult it as they work, and update it alongside changes to the project.

## Quick start

1. Clone this repository using the URL under GitHub's **Code** menu, or choose **Download ZIP** and extract it. Keep `SKILL.md` and `references/` together.
2. Give your agent access to both the Rocket Skill folder and the project you want to document. If your tool supports installing skills from a local folder, use the `rocket-skill` folder. You can also point the agent directly to `SKILL.md` in the task prompt.
3. Start a task with this prompt. Substitute the two local paths.

   ```text
   Follow Rocket Skill at <rocket-skill-folder>/SKILL.md. Initialize the technical
   documentation for <project-root> and connect its index to this project's agent
   instructions. Reconcile any existing technical docs in place.
   ```

For a new project, give the agent the brief and any confirmed product or design decisions. For an existing project, point it at the repository root so it can inspect the first-party code and existing docs.

## What it creates

The default location is `docs/technical-documentation/` in the target project. Rocket Skill reuses an equivalent directory, such as `docs/technical-docs/`, when one already exists. The index links to the product and architecture overview, role or audience workflows, security and access rules, system and data flows, and the UI/UX design system where applicable. The new-project workflow starts with an index and confirmed decisions, then grows the reference as features ship.

The index gives newcomers a **Start here** path from a representative workflow to its implementation and tests. A cold-start exercise checks whether someone with no project background can find the governing rule, locate the code, and identify what a change might affect.

## Use it in later iterations

The setup connects the documentation index to the project's agent instructions. Agents use it at task start, after a handoff or context compaction, and when a task moves into another subsystem. Before finishing a change, the agent checks for documentation drift, updates the affected pages alongside the code, and records the documentation impact in the existing PR, handoff, or task summary. The docs link to existing specs and tests so teams can keep using their established development workflows.

If your agent needs an explicit prompt each time, start with this one and append your task.

```text
Use Rocket Skill at <rocket-skill-folder>/SKILL.md for this task. Read the
project's technical documentation index and the linked pages for this work.
Check them against the current source and update affected docs as part of the task.
```

Rocket Skill makes project context recoverable from files. Automatic reloading depends on the agent host's instruction loading and access to the repository. The workflow uses Markdown and has no runtime dependencies.

## Skill files

- [SKILL.md](SKILL.md) contains the instructions agents start with.
- [Setup](references/setup.md) covers new projects and existing codebases.
- [Documentation blueprint](references/blueprint.md) defines the references each project can grow into.
- [Reinforcement and maintenance](references/reinforcement.md) covers agent instruction hooks, ongoing updates, and context recovery.

## License

[MIT](LICENSE)
