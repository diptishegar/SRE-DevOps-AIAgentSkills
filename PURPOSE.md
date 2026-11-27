# Why this skills repository exists

SRE and DevOps work often repeats the same investigation: which build target is safe for a local test, which target publishes an image, and which release line needs a different recipe. A short repository-specific command makes that decision repeatable.

This collection will hold focused skills that help an agent inspect the real source of truth, automate the routine steps, and verify the outcome. The first skill covers local build commands driven by a repository's Makefile. Future skills can cover other recurring tasks without turning this repository into one large tool.

Useful skills should make their inputs and side effects clear, keep credentials and private repository details out of public artifacts, and state what was actually tested. That gives teammates a practical starting point while leaving each repository's build logic in its own maintained recipes.
