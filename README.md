# MeshTalk | GitHub Spec Kit starter
This is a project-specific overlay, not a copy of the official CLI or Android source code.
## Install
With Git, uv and Claude Code installed:
```bash
uv tool install specify-cli --from git+https://github.com/github/spec-kit.git
specify init MeshTalk --integration claude
cd MeshTalk
```
If your installed CLI uses older flags, check `specify init --help` and use `--ai claude` where supported. Copy the contents of this ZIP's root into the initialized repository, including hidden `.specify` files. Merge CLAUDE.md if already generated. Do not delete official scripts or templates.
Create/select branch `001-offline-mesh` (or use the installed Spec Kit feature selection mechanism). Run `claude` from repository root.
## Workflow
Use `/speckit.clarify` to review the existing draft, `/speckit.analyze` to check consistency and `/speckit.implement` only after review. Existing constitution/spec/plan/tasks are prewritten; if you regenerate via `/speckit.constitution`, `/speckit.specify`, `/speckit.plan` or `/speckit.tasks`, explicitly instruct the agent to preserve requirements and review diffs. See PROMPTS.md. Optional `/speckit.taskstoissues` after repository setup and approval.
Official project: https://github.com/github/spec-kit
No CLI invocation, Android compilation or physical test was performed in producing this overlay.
