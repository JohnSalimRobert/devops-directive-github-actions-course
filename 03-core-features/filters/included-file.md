# GitHub Actions Filters on Pull Requests

## Overview
Filters allow you to control when workflows trigger based on specific conditions, such as which files are modified.

## File Path Filters
Use the `paths` filter to trigger workflows only when specific files change:

```yaml
on:
    pull_request:
        paths:
            - 'src/**'
            - 'docs/**'
```

In this example, the workflow runs only when files in `src/` or `docs/` directories are modified in a PR.

## Excluding Paths
Use `paths-ignore` to skip workflows when certain files change:

```yaml
on:
    pull_request:
        paths-ignore:
            - '*.md'
            - '.github/workflows/**'
```

## Note
Modifying this file (`included-file.md`) can trigger a workflow if it matches the configured `paths` filter in your workflow definition.