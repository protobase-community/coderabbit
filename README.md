# coderabbit

The organization-wide [CodeRabbit](https://coderabbit.ai) review configuration for protobase-community: CodeRabbit applies `.coderabbit.yaml` to every repository in the organization that has no `.coderabbit.yaml` of its own, and merges it into one that sets `inheritance: true`. The review instructions are in the file itself, and CodeRabbit also reads each repository's own CONTRIBUTING.md and AGENTS.md. The prompt-length workflow keeps the file under 10,000 characters, the smallest limit of the instruction fields it holds, on every pull request.
