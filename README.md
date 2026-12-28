# my-agents

A template repository for learning projects (mobile apps and small cloud services on AWS, Azure and Google Cloud), with AI agent guidance built in.

## What's here

| File | Audience | Purpose |
|---|---|---|
| [`CONSTITUTION.md`](CONSTITUTION.md) | Everyone | Non-negotiable principles: quality, security, cost, testing, docs |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | Humans | How to make changes |
| [`docs/decisions/`](docs/decisions/) | Humans | Short records of significant decisions |
| [`AGENTS.md`](AGENTS.md) | AI agents | How agents work in this repo |
| [`.github/copilot-instructions.md`](.github/copilot-instructions.md) | GitHub Copilot | Points to `AGENTS.md` |

## Using this template

1. Create a new repository from this template.
2. Fill in the **Repository specifics** section of `AGENTS.md`.
3. Replace this README with one that describes your project.
4. Before your first deployment, set a budget alert on your cloud account (see the constitution, section 3).
5. Turn on secret scanning, Dependabot and branch protection for `main` in the repository settings.
