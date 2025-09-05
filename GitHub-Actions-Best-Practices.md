# GitHub Actions Best Practices

**🚧 This document is a work in progress 🚧**

## Objective

We desire a consistent GitHub actions style in our code base. This document
proposes a common set of standards for writing GitHub actions and workflows
within Bets Platform. This list is by no means thorough. If you find a style
worth documenting, add a comment or suggestion for review.

This document is both a **style guide** and a **best practices guide**.

## Input Naming

- Input names should use snake_case (e.g. project_id).
- Names should be specific and if applicable, should contain a suffix indicating
  units or sizing as needed (e.g. storage_size_gb).
- For booleans, default to `false` and name appropriately for intended use case

```yaml
inputs:
  # The logging feature is disable by default and the user needs to enable it
  enable_logging:
    description: "Enable the use of logging"
    required: false
    default: false

  # The cache feature is enabled by default and the user needs to disable it
  disable_cache:
    description: "Disable the use of caching"
    required: false
    default: false
```

## Accessing Inputs

Don't access inputs directly in shell steps, as this introduces a shell injection vulnerability:

> [!CAUTION]
> Don't do this:
> ```yaml
>   steps:
>     - name: 'Check inputs'
>       shell: 'bash'
>       run: |-
>         if [[ -z "${{ inputs.org-members-path }}" &&
>           ...
> ```

Instead, set the inputs as environment variables and access the envvars:

> [!TIP]
> Do this instead:
> ```yaml
>   env:
>     ORG_MEMBERS_PATH: '${{ inputs.org-members-path }}'
>   ...
> 
>   steps:
>     - name: 'Check inputs'
>       shell: 'bash'
>       run: |-
>         if [[ -z "${ORG_MEMBERS_PATH}" &&
>           ...
> ```
