# Branching Strategy

We use **Git Flow**, plus a `products` branch for diagram deliverables (UML etc.).

Pros:
- Master branch is always stable.
- Hotfixes are possible without bringing new 'develop' code into master.
- Cleaner separation between production code and development code.
- Fixed moments for releases.

Cons:
- Slower development.
- More setup work.
- More Github Actions tests.
- Fewer release moments (overall).

## Branches

| Branch      | Branches off | Merges into            | Purpose                          |
|-------------|--------------|------------------------|----------------------------------|
| `master`    | —            | —                      | Released code, tagged `vX.Y.Z`   |
| `develop`   | `master`     | `release/*`            | Integration of finished work     |
| `products`  | `develop`    | `develop`              | Deliverable diagrams (UML etc.)  |
| `feature/*` | `develop`    | `develop`              | New features and fixes           |
| `release/*` | `develop`    | `master` and `develop` | Preparing a release              |
| `hotfix/*`  | `master`     | `master` and `develop` | Urgent fixes to released code    |

## Rules

- Never commit directly to `master` or `develop`; always use a Pull Request.
- PRs into `develop` and `master` need **2 approvals**. Don't approve your own PR.
- Diagrams go on `products` and reach `master` via `develop` and a release.
- Delete `feature/*`, `release/*` and `hotfix/*` branches after merging.
- Every merge into `master` gets a version tag (`vMAJOR.MINOR.PATCH`).

## Naming

| Type    | Pattern                        | Example                 |
|---------|--------------------------------|-------------------------|
| Feature | `feature/<issue>-<description>`| `feature/42-user-login` |
| Release | `release/<version>`            | `release/1.2.0`         |
| Hotfix  | `hotfix/<version>`             | `hotfix/1.2.1`          |

Use lowercase and hyphens.
