---
name: repo-local-build-automation
description: Set up or improve a short, repository-specific command for local app image or CLI builds by inspecting that repository's Makefile and release variants. Use when a developer wants repeatable local builds without publishing artifacts.
---

# Repository local build automation

Create a command whose arguments select a checked-out branch, the intended release line when needed, and an app or CLI build. Keep build recipes in Makefile targets so a later recipe change does not require rewriting the command dispatcher.

## Workflow

1. Inspect the actual Makefile and build scripts in each requested release line. Identify the fastest **correct** local target for the requested artifact. Check whether any prerequisite, script, or target commits, pushes, uploads, deploys, or overwrites files. Never treat a target named `local` as proof that it creates a container image.
2. If there is no local-only image target, add a small Makefile target or maintained Makefile overlay that builds one required platform and loads the image into the local Docker store. Keep version-specific Dockerfile choices in that recipe. Do not route a local request through a publishing target.
3. Make the repository-specific command validate its required branch and release selection before building. Call the Makefile target instead of embedding a second build recipe in the command. Preserve the repository's intended handling of tracked edits and artifact names. Load an image into Kind only when that is part of the requested workflow, and verify the named cluster and loaded image.
4. For a CLI, use the matching release line's local Makefile target and copy the resulting local artifact to the documented destination. Confirm its operating system and architecture from the actual target; do not claim the command is cross-platform because the skill's method is reusable.
5. Validate shell syntax, bad-argument handling, version mismatch, and `make -n` output for every supported release line. Check that dry runs contain no registry push. Run a full build only when the user requests execution; report timing only when measured.

## Public documentation

Show the command's usage for both artifacts: `project-build --branch=<branch-name> --version=<release-key> --app --cluster=<kind-cluster>` and `project-build --branch=<branch-name> --version=<release-key> --cli`. `project-build` is an illustrative name; use the chosen repository's own command name and release keys. Treat these as examples of a repository-specific interface, not a portable command supplied by this skill.

Keep private repository paths, source URLs, credentials, image registries, and real branch names out of public examples. State supported platforms from verified recipes. Document any platform you have not tested as unverified.
