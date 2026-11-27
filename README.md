# SRE and DevOps Skills

Small, reusable agent skills for everyday build and operations work. This repository starts with one skill; more can be added under `skills/`.

## Current skill

| Skill | Purpose |
| --- | --- |
| [repo-local-build-automation](skills/repo-local-build-automation/SKILL.md) | Help an agent create or maintain a short, repository-specific command for safe local builds. |

The skill teaches an agent to inspect a repository's Makefile, select or add local-only targets, and keep the command tied to those targets. It is guidance for creating automation in a repository, not a universal build executable.

## Example command usage

`project-build --branch=<branch-name> --version=<release-key> --app --cluster=<kind-cluster>`

`project-build --branch=<branch-name> --version=<release-key> --cli`

For example: `project-build --branch=feature/example --version=release-a --app --cluster=my-kind-cluster`.

`project-build` is an illustrative name. Create the command for the chosen repository and define its release keys in that repository's build configuration. The `--cluster` flag applies to app images that should also be loaded into a local Kind cluster. Platform support depends on the repository's scripts and build targets; test Windows, Linux, and macOS separately before claiming support.

## Use

Copy `skills/repo-local-build-automation` into your agent's skills directory, or point your agent at its `SKILL.md`. Ask it to set up a local build command for a repository. Review the generated targets and dry runs before running a full build.

See [PURPOSE.md](PURPOSE.md) for the SRE and DevOps goals behind this collection.
