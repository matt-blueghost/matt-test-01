# matt-test-01

A ColdFusion hello world program.

## Agent Conventions

- **Branch pattern**: `task/ISSUE-{number}-{description}`
- **Commit format**: Conventional commits (`feat(scope): description`, `fix(scope): description`)
- **Default branch**: `main`
- **Autonomy**: `full` — agents work end-to-end; you merge every PR

## Cate Workflow

Issue tracking and agent dispatch are configured in `.cate/workflows.json`.

- **Tracker**: GitHub Issues (project board: matt-test-01, #14)
- **Dispatch label**: `matt-test-01`
- **Status flow**: To Do → In Progress → AI Review → Human Review → Done

### Queue
- Code agents pull from: **To Do**
- Reviewers pull from: **AI Review**
- Human review queue: **Human Review**

## Quality Gates

Guardrails are defined in `.cate/guardrails/`. Run the Guardrail command to configure gates.
