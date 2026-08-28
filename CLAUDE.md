# darkroom-wallet

A Midnight wallet built to support development and testing with Darkroom.

## Verify Midnight claims rather than recalling them

Recalled knowledge about Compact, the Midnight SDK, and the surrounding tooling is unreliable here.
Package names, import paths, function signatures, CLI flags, and privacy semantics all move between
releases, and the training data lags them.

Verify before presenting Compact code, SDK usage, or any Midnight-specific claim — run
`/midnight-verify:verify` or dispatch the matching `midnight-verify` agent. Compilation alone proves
nothing: code must compile **and run**.

Read versions off the tools, never off memory:

```sh
compact check                    # compiler version
compact self check               # developer tools version
npm view <package-name> version  # any @midnight-ntwrk/* package
```

## `main` is governed from the organization, and the rules are invisible from here

An organization-level ruleset enforces the following. No file in this repository relaxes it, and
nothing in the working tree reveals it:

- Every change reaches `main` through a pull request, with one approving review.
- Squash is the only permitted merge method, and history on `main` stays linear.
- **The pull request title becomes the commit message on `main`, verbatim.** Write it as a
  Conventional Commit: `<type>(<scope>): <description>`, imperative mood, lower case, no trailing
  full stop.
- Tags matching `v*` cannot be moved or deleted once pushed.

## Pin every GitHub Action to a full commit SHA

An organization policy rejects a workflow that names an action by tag or branch, and permits only
GitHub-authored and verified-creator actions. Write the version as a trailing comment so the pin
stays readable:

```yaml
- uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
```

Reaching for an action outside that set is a decision to raise, not to work around.
