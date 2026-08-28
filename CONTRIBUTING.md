# Contributing

Thanks for considering a contribution. This file applies to every repository in the
`selectivedisclosure` organization unless that repository has its own `CONTRIBUTING.md`.

Read the two sections marked **Required** before you open a pull request. They describe rules that
are mechanically enforced — a pull request that ignores them cannot be merged, regardless of how
good the change is.

## Before you start

For a bug fix or a small, self-contained change, go straight to a pull request.

For anything larger — a new feature, a dependency addition, a change to a public interface — open an
issue first and describe what you intend to do. This is not bureaucracy: it avoids you writing a
change we then have to decline for a reason you had no way to know about.

## Making the change

Fork the repository, then create a branch. Name it `<type>/<short-description>`, where `<type>` is a
[Conventional Commits](https://www.conventionalcommits.org/) type — for example
`feat/add-csv-export` or `fix/handle-empty-input`. If an issue exists, put its number in:
`fix/123-handle-empty-input`.

Individual commits on your branch can be named however you like. They are squashed on merge, so only
the pull request title survives — which is the subject of the next section.

## Required: your pull request title becomes the commit message

Every repository here merges by **squash only**. Merge commits and rebase merges are disabled, and
the squashed commit takes its subject line **verbatim from the pull request title**.

That makes the title the permanent record of your change in `main`'s history. So it must be a valid
Conventional Commit:

```
<type>(<optional scope>): <short description>
```

- `<type>` is one of `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`,
  `chore`.
- The description is imperative mood, lower case, no trailing full stop.
- For a breaking change, add `!` after the type or scope, and explain it in the pull request body.

Good: `fix(parser): reject trailing commas in strict mode`

Not good: `Fixed the parser bug` — wrong mood, wrong case, no type, and it tells a future reader
nothing.

## Required: what has to pass before a maintainer can merge

These are enforced by an organization ruleset. Nobody in a repository can switch them off:

| Requirement | What it means for you |
| --- | --- |
| Pull request required | No pushing to the default branch, ever |
| One approving review | A maintainer reviews before merge |
| Code owner review | If the repository has a `CODEOWNERS` file, the owner of the files you touched must approve |
| Approval of the most recent push | Push new commits after approval and the approval is dismissed. Expected — just re-request review |
| All conversations resolved | Every review comment thread must be resolved, not just replied to |
| Linear history | Do not merge `main` into your branch. Rebase onto it instead |
| Squash merge only | Your commits become one commit |

The branch is deleted automatically once your pull request merges.

## Why your CI has not started

Continuous integration does **not** run automatically on a pull request from a fork. A maintainer has
to approve the run first, on every pull request — not only your first one.

This is deliberate. It stops an untrusted change from executing in our infrastructure before a human
has looked at it. If your checks show as pending with nothing happening, you are not doing anything
wrong and nothing is broken. Wait for a maintainer.

## If your change touches a GitHub Actions workflow

Two organization-wide rules apply, and both will fail your run if you miss them:

**Actions must be pinned to a full commit SHA**, not to a tag or a branch. A tag can be repointed by
whoever owns the action, so pinning to `@v4` is a standing trust of a third party we cannot audit.
Write it like this, with the human-readable version in a trailing comment:

```yaml
- uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
```

**Only GitHub-authored and verified-creator actions are permitted.** If your change needs something
outside that set, open an issue explaining what it does and why nothing already allowed will work. We
can add it to the allow-list — we just want to make that decision consciously.

## Licensing of your contribution

Every repository in this organization is released under the MIT License. By opening a pull request
you agree that your contribution is licensed under the same terms, so that anyone who can use the
project can use your change with it.

You keep the copyright in what you wrote. This grants a licence; it does not transfer ownership.

## Reporting security problems

Do not open a public issue for a security vulnerability. See [SECURITY.md](SECURITY.md) for the
private reporting route.
