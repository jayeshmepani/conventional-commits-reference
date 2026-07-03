# Git Commit Types — The Ultimate Merged Reference

## Table of Contents

1. What Conventional Commits Is (and Isn't)
2. Commit Message Anatomy
3. The Two Spec-Mandated Types (`feat`, `fix`)
4. The Standard/Angular Eleven Types (full detail)
5. Angular's Official Type + Scope Lists (historical/official source)
6. Breaking Changes
7. Extended / Community / Project-Specific Types (exhaustive)
8. Gitmoji Mapping
9. Type vs. Scope — When to Use Which
10. SemVer / Release-Impact Mapping
11. Real-World Adoption & Usage Frequency
12. Special Conventions & Edge Rules
13. The Ongoing Debates (which types *should* exist)
14. Decision Guide / Flowchart
15. Difficult/Ambiguous Real-World Cases
16. Best Practices for Writing Commits
17. Tooling & Automation (commitlint, Commitizen, semantic-release, hooks)
18. Full Worked Examples
19. Recommended Practical Type Sets (general + Laravel/PHP-oriented)
20. FAQ
21. Sources

---

## 1. What Conventional Commits Is (and Isn't)

Git itself does not define commit types such as `feat`, `fix`, or `chore` — Git only stores a commit message and, by convention, recommends a short title followed by an optional blank line and a detailed body. The typed-prefix format comes entirely from conventions layered on top of Git, the most dominant being **Conventional Commits**, which originated from Angular's internal commit guidelines and was later formalized into the standalone [Conventional Commits specification (v1.0.0)](https://www.conventionalcommits.org/en/v1.0.0/).

Four layers stack on top of each other:

| Layer | What it defines |
|---|---|
| Git | Commit objects and free-form commit messages |
| Conventional Commits spec | Message structure and semantic meaning for `feat`, `fix`, and breaking changes |
| commitlint conventional preset | The familiar 11 allowed types |
| Project-specific convention | Additional types, scopes, release rules, changelog behavior |

It provides:
- Human-readable, consistent history.
- Machine-parsable messages for automated changelogs (via tools like conventional-changelog).
- Automated semantic versioning (e.g., with semantic-release or standard-version).
- A common language that makes it easier to debug issues across project boundaries.
- Easier onboarding for new contributors, since history becomes explorable and structured.

The specification explicitly says types other than `feat`/`fix` are allowed but not mandated, and have **no implicit effect on Semantic Versioning** unless they include a `BREAKING CHANGE`. The Conventional Commits specification explicitly invites teams to define and evolve their own type sets over time, and recommends using SemVer to release your own extensions to the specification.

---

## 2. Commit Message Anatomy

```
<type>[optional scope][optional !]: <description>

[optional body]

[optional footer(s)]
```

| Part | Required? | Purpose |
|---|---|---|
| `type` | Yes | Classifies the change (noun, e.g. `feat`, `fix`) |
| `scope` | No | Identifies the affected subsystem/module, in parentheses, e.g. `feat(parser)` |
| `!` | No | Marks a breaking change |
| `description` | Yes | Short imperative-tense summary, present tense, not capitalized, no trailing period |
| `body` | No | Motivation, context, what/why, contrast with previous behavior; separated by a blank line |
| `footer(s)` | No | `BREAKING CHANGE:`, issue references (`Closes #123`, `Refs: #456`), `Reviewed-by:`, `Co-authored-by:` — follows git-trailer-like format |

Rules from the spec:
- Commits **MUST** be prefixed with a type, followed by a colon and a space.
- The units of information **MUST NOT** be treated case-sensitively, **except** `BREAKING CHANGE`, which **MUST** be uppercase (`BREAKING-CHANGE` is a synonym for it in footers).
- A scope may be added in parentheses right after the type for extra context, e.g. `feat(parser): add ability to parse arrays`.
- Body/footer sections are separated from the header and each other by blank lines.

### Basic examples
```
feat(auth): add passwordless login
fix(api): prevent duplicate payment requests
docs: update ref docs
feat(parser): add ability to parse arrays
```

---

## 3. The Two Spec-Mandated Types

Only two types are actually part of the *core* specification — everything else is convention layered on top.

### `feat` — Feature
- The type `feat` **MUST** be used when a commit adds a new feature to your application or library.
- Correlates with **MINOR** in Semantic Versioning.
- Covers: new user-facing functionality, new API endpoint, new CLI command, new configuration capability, new database-backed module, new filter/report/export/search option/workflow, meaningful extension of existing behavior, new public method/API capability.
- Do **not** use for: fixing existing incorrect behavior, purely reorganizing code, documentation, tests without new functionality, formatting, dependency maintenance.

```
feat: allow provided config object to extend other configs
feat(parser): add ability to parse arrays
feat: provide google sheets adapter
feat(ui): add dark mode to the user interface
feat(api): add support for pagination in user endpoint
```

Version effect example: `2.4.1 → 2.5.0`. A breaking feature becomes major: `feat!: remove legacy authentication flow` → `2.4.1 → 3.0.0`.

### `fix` — Bug fix
- The type `fix` **MUST** be used when a commit represents a bug fix for your application.
- Correlates with **PATCH** in Semantic Versioning.
- Covers: incorrect output, runtime errors, broken validation, wrong query results, security vulnerabilities, race conditions, incorrect permissions, broken UI behavior, invalid redirects, broken integrations, regression fixes.
- Do **not** use for: adding an entirely new capability, refactoring working code, formatting-only changes, documentation text corrections, adding tests alone.

```
fix: correct CSS color for button background
fix: null pointer handling
fix(frontend): remove flickering effect on page refresh
fix: prevent racing of requests
fix(auth): prevent redirect loop on token expiry
```

Version effect example: `2.4.1 → 2.4.2`. A breaking bug fix can still cause a major release: `fix(api)!: reject undocumented date formats`.

---

## 4. The Standard/Angular Eleven Types (Full Detail)

`@commitlint/config-conventional` (based on the Angular convention) recommends `build`, `chore`, `ci`, `docs`, `style`, `refactor`, `perf`, `test`, and others in addition to `feat`/`fix`. This is the set almost every team actually uses in practice, and it's what `commitlint`, `semantic-release`, and `release-please` validate against by default. The current `@commitlint/config-conventional` preset requires lowercase types and rejects unrecognized types unless configured otherwise:

```
build | chore | ci | docs | feat | fix | perf | refactor | revert | style | test
```

### `docs` — Documentation
Updates applied to textual resources: comments within code, README files, typo corrections, API reference guides, architecture docs, installation instructions, contribution guides, changelog text, setup instructions. Commits that **exclusively** affect documentation.

```
docs(readme): add installation and usage examples
docs(api): update JSDoc for new endpoint
docs: correct spelling of CHANGELOG
docs(contributing): add commit message guidelines
```

**Important distinction:** a typo in documentation → `docs: correct spelling in installation guide`. A typo *displayed to users by the application* → `fix(frontend): correct checkout confirmation message`. A new feature on a docs website → `feat(docs-site): add version selector`.

### `style` — Code Style
Changes that do **not** affect the meaning or execution of the code — whitespace, formatting, missing semicolons, indentation, quote style, import ordering, line wrapping, automated-formatter output, linter-driven cosmetic fixes, trailing commas.

```
style: reformat code with ESLint rules
style: apply project code formatting
style(controllers): normalize import ordering
style(blade): fix indentation in navigation template
```

**Very common misunderstanding:** `style` does **not** normally mean visual UI/CSS design changes. A new button design is user-visible behavior → `feat(ui): introduce new primary button design`. Fixing broken mobile spacing → `fix(ui): prevent navigation overlap on small screens`. Running a formatter (Prettier, Pint, PHP-CS-Fixer) → `style: apply Pint formatting`.

### `refactor` — Code Refactoring
A code change that neither fixes a bug nor adds a feature — restructuring, cleaning, or reorganizing for maintainability, readability, or architecture, without changing external behavior. Strictly excludes changes that qualify merely as stylistic or performance-based.

```
refactor(auth): extract token validation service
refactor(user): simplify validation logic in registration
refactor: implement fibonacci number calculation as recursion
refactor: simplify nested loops
```

Covers: extracting methods/classes, renaming internal variables/methods, moving code between classes, removing duplication, simplifying control flow, replacing internal implementations, improving architecture, splitting large services/controllers, reorganizing modules.

Distinction example:
```
refactor(cache): extract cache key generator      → behavior unchanged
fix(cache): include locale in generated cache keys → old behavior was wrong
perf(cache): avoid repeated serialization           → measurable speed goal
```

### `perf` — Performance Improvement
A code change that specifically improves performance without changing external behavior — a specialized subset of `refactor`. Covers: eliminating N+1 queries, adding indexes, reducing memory allocation, improving algorithmic complexity, reducing request latency, caching expensive calculations, lazy loading, reducing bundle size, optimizing rendering, reducing redundant API calls.

```
perf: reduce number of redundant API calls
perf(ui): improve table rendering performance
perf(images): lazy-load hero images below the fold
perf(db): improve query speed
perf: decrease memory footprint using HyperLogLog for unique visitor counts
```

**Disagreement across sources on SemVer effect:** the base Conventional Commits spec does **not** map `perf` to any release level by default; however, semantic-release's default Angular-style commit-analyzer rules treat `perf` as a **PATCH** release alongside `fix`. Treat this as tool-configuration-dependent rather than universal.

### `test` — Tests
Adding missing tests, correcting existing tests, or updating test infrastructure — without changing production code behavior. Covers unit, integration, end-to-end, snapshot updates, test fixtures/factories, test-helper refactoring, coverage improvements, fixing flaky suites.

```
test(cart): add edge cases for zero-quantity items
test(auth): improve token validation tests
test: add load testing script for performance checks
test: cover edge cases for user registration validation
```

Distinction: only tests changed → `test(api): cover invalid pagination input`. Production code changed to fix the underlying issue → `fix(api): reject negative pagination values` (production code + its verifying test are normally the same `fix` commit).

### `build` — Build System
Changes affecting the build system, packaging, bundling, compilation, or **external dependencies** (npm, gulp, webpack, Vite, Rollup, esbuild, Maven, Composer, Docker images used for building).

```
build(deps): bump lodash from 4.17.20 to 4.17.21
build: update webpack configuration for production optimization
build(vite): enable asset source maps
build(composer): require PHP 8.4
```

**`build` vs. `chore` — an acknowledged grey area across the ecosystem.** The commitlint definition says `build` covers build-system/dependency changes, so `build(deps): update spatie/laravel-permission` is technically the "correct" reading. Many real repositories instead use `chore(deps): update spatie/laravel-permission`. Both are valid once a team explicitly adopts one; consistency matters more than the theoretical "right" answer.

### `ci` — Continuous Integration
Changes to CI configuration files and scripts — GitHub Actions, GitLab CI, CircleCI, Jenkins, Travis CI, Bitbucket Pipelines, automated deployment workflows, release automation, CI caching, test-matrix changes, repository bots, coverage-upload workflows, automated security scanning.

```
ci: add GitHub Actions workflow for automated testing
ci: add vault stage to gitlab ci pipeline to fetch api secrets
ci: cache node_modules in GitHub Actions workflow
ci(github): run Laravel tests on PHP 8.4
ci(deploy): prevent production deployment from pull requests
```

`ci` vs `build`: `build(docker): optimize production image layers` changes *how* the image is built; `ci(docker): publish image after tagged releases` changes *when/how CI publishes it*.

### `chore` — General Maintenance
Other changes that don't modify `src`/`test` files, or that represent tasks like the initial commit, modifying `.gitignore`, license-year bumps, editor config, unused-tooling cleanup, administrative metadata, maintenance scripts, release housekeeping, contribution-template updates, non-functional project organization.

```
chore: update .gitignore
chore: initialize repository
chore(repo): update pull request template
chore: clean up unused dependencies from package.json
```

Two documented viewpoints:
1. The official commitlint prompt frames `chore` narrowly — non-src/non-test housekeeping.
2. In practice, many teams (and Angular's own historical usage) apply `chore` far more broadly as a catch-all for "anything that doesn't fit elsewhere," including dependency bumps. This is intentionally somewhat vague per original definitions ("updating grunt tasks etc.; no production code change"), and some later Angular guidelines have de-emphasized it. It remains in commitlint defaults regardless.

**Guidance:** use `chore` as a fallback, not a default. Prefer a more specific type (`docs`, `build(deps)`, `ci`, `refactor`) whenever one clearly applies — this materially improves changelog quality and history searchability.

```
Bad:    chore: update things
Better: build(deps): update Composer dependencies
```

### `revert` — Reverts
Reverts a previous commit; follows a conventional body format referencing the reverted commit's SHA/header and the reason.

```
revert: feat(auth): add OAuth2 login

This reverts commit abc123def456.
Reason: OAuth provider changed requirements; will re-implement later.
```

Angular's guidance recommends beginning a revert with `revert:` followed by the reverted commit's header, and including the reverted hash in the body. Release/changelog behavior for `revert` is **tool-dependent** — the Angular changelog preset can place effective reverts under a dedicated "Reverts" section, and a feature + its later revert may cancel out within the same release window depending on tooling.

---

## 5. Angular's Official Type + Scope Lists (Historical/Official Source)

Angular's own commits historically follow a stricter, explicitly enumerated format:

```
Commit Type:  build | ci | docs | feat | fix | perf | refactor | test
Commit Scope: animations | bazel | benchpress | common | compiler | compiler-cli | core |
              elements | forms | http | language-service | localize | platform-browser |
              platform-browser-dynamic | platform-server | router | service-worker |
              upgrade | zone.js | packaging | changelog | docs-infra | migrations | devtools
```

Notably, this official Angular list **omits `chore` and `style`** from allowed types — a reminder that projects are expected to prune the general vocabulary down to what actually fits them, rather than adopting the full "eleven" wholesale.

**Special scope — `reg` (regression):** one scope carries special meaning: `reg`, short for "regression," used for fixes to bugs that weren't present in the most recently released stable version, e.g. `fix(reg): correct pagination broken in v3.2`.

**Multi-commit features:** if you're implementing a single feature and it makes sense to divide the work into multiple commits, Angular's convention says to mark **one** commit as `feat` and the rest as `chore`, so only one commit drives the version bump/changelog entry.

**Amending non-compliant commits:** if a single commit doesn't follow the spec, the simplest fix — before pushing — is `git commit --amend` with no staged changes, to edit the message. For multiple bad commits, `git rebase -i` lets you rewrite history before it's shared. After a release, cleanup approach depends on your tools/process; a non-compliant commit landing isn't the end of the world.

---

## 6. Breaking Changes

A breaking change is **not a commit type** — it is a modifier that can attach to *any* type (`feat`, `fix`, `chore`, `refactor`, etc.) and correlates with a **MAJOR** version bump in SemVer.

Two (combinable) mechanisms:

**1. The `!` operator**, appended immediately after the type/scope:
```
feat!: send an email to the customer when a product is shipped
feat(api)!: send an email to the customer when a product is shipped
build!: drop support for Node 14
chore!: drop Node 6 from testing matrix
```

**2. The `BREAKING CHANGE:` footer** (must be uppercase; `BREAKING-CHANGE` is a synonym when used as a footer token):
```
feat: allow provided config object to extend other configs

BREAKING CHANGE: `extends` key in config file is now used for extending other config files
```

**3. Both together** (most visible in `git log`):
```
feat(api)!: replace page-number pagination with cursor pagination

BREAKING CHANGE: The page and per_page parameters are no longer accepted.
Clients must send cursor and limit instead.
```

Full footer format some teams use:
```
BREAKING CHANGE: <breaking change summary>
<BLANK LINE>
<breaking change description + migration instructions>
<BLANK LINE>
<BLANK LINE>
Fixes #<issue number>
```

The message body should provide appropriate guidance for developers affected by the breaking change (migration notes, links, etc.).

---

## 7. Extended / Community / Project-Specific Types (Exhaustive)

None of the following are part of the core spec. They are not universally recognized and have no automatic release effect unless your tooling is explicitly configured for them. Many are better used as **scopes** rather than types (see Section 9) — this is noted per entry.

| Type | Description / Typical Use | Recommended Alternative |
|---|---|---|
| **improvement** | Middle ground between `feat` and `refactor` — improves an existing implementation without adding a feature or fixing a bug. | — |
| **wip** | Work-in-progress checkpoint commit, not a finished unit of work; usually pushed to a branch to avoid data loss, then squashed/rewritten before merge. Avoid on shared/main branches — release tooling may ignore non-conforming squash messages. | Squash into a valid final commit before merge |
| **deps / dependencies** | Dependency-only updates. | `build(deps):` or `chore(deps):` |
| **security** | Explicit vulnerability fix or security hardening, split out for auditability. | `fix(security):` unless your workflow needs a dedicated changelog section |
| **config / cfg** | Configuration-file-only changes (`.env`, `config.json`), distinct from build config. | Classify by intent: `feat(config)`, `fix(config)`, `chore(config)` |
| **infra** | Infrastructure changes (Terraform, Pulumi, Ansible, Kubernetes). | `feat(infra)`, `fix(infra)`, `chore(infra)` |
| **ops** | Operational aspects: infrastructure-as-code, deployment scripts, CI/CD pipelines, backups, monitoring, recovery procedures. Contested — see Section 13. | `ci`, `chore`, or `build` depending on nature |
| **deploy** | Deployment configuration/process. | `ci(deploy):` or `fix(deploy):` |
| **release** | Release preparation: version bump, generated changelog, release metadata/packaging. Angular CLI's own repo includes `release` as one of its explicitly allowed extra types. | `chore(release):` |
| **hotfix** | Urgent production correction; usually describes urgency/branch strategy rather than change nature. | `fix:` |
| **migration** | Schema, data, or framework-compatibility migration. | `feat(migration)`, `fix(migration)`, `refactor(migration)` |
| **db / database** | Database-specific changes. | `perf(db)`, `feat(db)`, `fix(db)` |
| **data** | Seed data, fixtures, reference datasets, static data. | `fix(data)`, `feat(data)`, `test(fixtures)` |
| **i18n** | Internationalization infrastructure/translation capability. | `feat(i18n)`, `fix(i18n)` |
| **l10n** | Localization content / translated strings / locale adaptation. | `docs(l10n)`, `fix(l10n)` |
| **a11y** | Accessibility improvements. | `feat(a11y)`, `fix(a11y)` — dedicated type can be valuable if a11y reporting is automated |
| **ui** | User-interface changes. | `feat(ui)`, `fix(ui)`, `refactor(ui)` |
| **ux** | User-experience changes. | `feat(...)`, `fix(...)` scoped to the flow |
| **content** | Application-managed editorial content (useful for content-heavy sites). | — |
| **seo** | Search-engine-optimization changes (meta tags, structured data, sitemaps). | `feat(seo)`, `fix(seo)`, `perf(seo)` |
| **analytics** | Event tracking, measurement, attribution. | `feat(analytics)`, `fix(analytics)` |
| **observability** | Logging, metrics, tracing, dashboards, alerts. | `feat(observability)`, `fix(logging)`, `perf(metrics)` |
| **legal** | Legal text, licensing, terms, privacy policy, attribution. | `docs(legal)`, `chore(license)` |
| **deprecate** | Marks an API/feature as deprecated (SemVer permits a MINOR release for this). | `feat(api): deprecate ...` |
| **remove** | Removes code/functionality/dependencies/obsolete assets. | `refactor(...)` if internal-only, `build(deps)` if a dependency, `feat(...)!:` if a public capability is removed (usually breaking) |
| **init** | Initial project scaffolding / first commit. | `chore: initialize project` or `feat: initialize application` if it ships real functionality |
| **vendor** | Vendored/copied third-party code updates. | `build(vendor):` |
| **example / demo** | Sample code and demonstration apps. | `docs(example):` or `feat(example):` if the example is itself maintained |
| **benchmark** | Benchmark suite or benchmark data. | `test(benchmark):`, `perf(...)` for the resulting optimization |
| **experiment** | Experimental implementation not yet a supported feature. | Prefer feature flags + `feat(...)` once merged to main |
| **merge** | Manual merge commit (Git usually auto-generates its own message). | Rarely needed manually |
| **sync** | Synchronizing generated code, upstream sources, translations, mirrors. | `sync(translations):` when it's a regular automated operation |
| **docker** | Docker/container-specific changes when a team wants a finer split than `build`/`ci`. | — |
| **types** | TypeScript type-definition-only changes (common in TS-heavy codebases). | — |
| **enhance** | Alias occasionally seen for `improvement`/`feat`. | — |
| **initial** | Alias sometimes used for the first commit; occasionally mapped to `feat`. | — |

---

## 8. Gitmoji Mapping

Many developers combine Conventional Commits with **Gitmoji** — an initiative to make commit messages more visually skimmable using emojis. Emojis can precede the type or, in some workflows, replace it entirely (not part of the official spec).

| Gitmoji | Maps to Type | Description |
|---|---|---|
| ✨ | `feat` | Introducing new features |
| 🐛 | `fix` | Fixing a bug |
| 📚 | `docs` | Documentation only changes |
| 💎 | `style` | Formatting, missing semicolons, etc. |
| 📦 | `refactor` | Refactoring production code |
| 🚀 | `perf` | Performance improvements |
| 🚨 | `test` | Adding or updating tests |
| 🛠 | `build` | Build system or external dependency changes |
| ⚙️ | `ci` | CI configuration files and scripts |
| ♻️ | `chore` | Other changes not touching src/test |
| 🗑️ | `revert` | Reverting a previous commit |
| 🎉 | `init` | Initial commit |
| ⏫ | `deps` | Updating dependencies |

---

## 9. Type vs. Scope — When to Use Which

A **type** answers *"what kind of change is this?"* A **scope** answers *"where did the change happen?"*

**Usually good types** (the standard eleven):
```
feat, fix, docs, style, refactor, perf, test, build, ci, chore, revert
```

**Usually better as scopes** rather than invented types:
```
auth, api, admin, frontend, users, payments, database, migration, cache,
queue, mail, security, i18n, seo, deps, docker, config, ui, ux, infra,
staff, news, library, session, routes
```

Comparison:
```
Better:            fix(security): prevent unrestricted attachment downloads
Less useful:        security: prevent unrestricted attachment downloads

Better:            perf(database): add index for translated slug lookup
Less descriptive:   database: add index

Better:            build(deps): upgrade Laravel framework
Less standardized:  deps: upgrade Laravel framework
```

Rule of thumb: an "extra type" is worth inventing only if it produces a genuinely different **outcome** — a separate changelog section, different release behavior, automated routing, compliance reporting, ownership assignment, or deployment automation. Otherwise, fold the concept into the scope instead.

---

## 10. SemVer / Release-Impact Mapping

Semantic Versioning meanings:

| Version | Meaning |
|---|---|
| MAJOR | Incompatible public API change |
| MINOR | Backward-compatible functionality addition |
| PATCH | Backward-compatible bug fix |

Conventional Commits → SemVer:

| Type | Version Bump | Notes |
|---|---|---|
| `fix` | **PATCH** | e.g. `1.1.0 → 1.1.1` |
| `feat` | **MINOR** | e.g. `1.1.0 → 1.2.0` |
| `perf` | **PATCH** under semantic-release's default Angular-style rules — **not** guaranteed by the base spec itself | Tool-configuration-dependent |
| Any type + `BREAKING CHANGE` / `!` | **MAJOR** | e.g. `1.1.1 → 2.0.0` — applies regardless of the underlying type |
| `docs`, `style`, `chore`, `ci`, `build`, `test`, `refactor` (no breaking change) | **No bump by default** | semantic-release allows these defaults to be customized |
| `revert` | Tool/configuration dependent | May be excluded, included, or cancel out a paired commit depending on changelog tooling |

`semantic-release` selects the **highest applicable release level** when multiple commits are analyzed in one run, and all of these default mappings are configurable via its rules.

---

## 11. Real-World Adoption & Usage Frequency

- Analysis across popular open-source repos distills down to **11 commit types that cover the vast majority of real usage**: `feat, fix, chore, perf, docs, build, revert, style, refactor, ci, test` — matching the Angular/commitlint set almost exactly, confirming it as the practical "canonical eleven."
- Project-to-project distribution varies significantly: Angular's own history skews heavily toward `docs` commits; Electron leans on `fix` and `build`; projects like Jenkins X and yargs rely mostly on `fix` and `chore`.
- Wide adoption is reported across Angular (a modified version), React, Vue.js, and many open-source projects for automated changelog generation, plus enterprise usage (e.g., cited example: Halodoc) for standardized versioning.

---

## 12. Special Conventions & Edge Rules

- **Case sensitivity:** structural tokens are not case-sensitive, *except* `BREAKING CHANGE`, which must always be uppercase.
- **Regression scope:** `reg` is a special Angular scope meaning "this fixes a bug introduced since the last stable release," e.g. `fix(reg): ...`.
- **Multi-commit features:** split a single feature across commits by marking one `feat` and the rest `chore`, so only one commit triggers the version bump/changelog line.
- **Amending history:** use `git commit --amend` for a single bad commit pre-push, or `git rebase -i` to rewrite multiple commits before they're shared; a non-compliant commit that slips through post-release isn't catastrophic.
- **Squashed/WIP commits:** should be rewritten into a valid final message before merging, since release tooling may ignore or mishandle non-conforming auto-generated squash messages.
- **Header length limits:** the commitlint conventional preset enforces lowercase types, a non-empty subject, no terminal period, and a maximum header length of 100 characters by default; Git's own general guidance (not a hard requirement) is to keep a short summary line, traditionally around 50 characters.
- **Imperative mood:** subject lines should read like a command — "add", "fix", "change" — not "added"/"changed"/"changes".

---

## 13. The Ongoing Debates (Which Types *Should* Exist)

Not every extension type is uncontroversial. A well-documented community thread over adding `ops:` illustrates the tension:

- **For:** one maintainer proposed `ops` for commits touching infrastructure-as-code, deployment scripts, CI/CD, backups, monitoring, or recovery procedures — distinct from `build` and `chore`.
- **Against (code-level framing):** if the change is code-level, it should just be `feat`, `refactor`, or `fix`, since it's still a feature of the software from the user's perspective; `ops` should only apply to platform-level changes with no client-visible behavior change.
- **Against (closed-source framing):** in a closed-source company project, `ops` might make sense specifically *because* the change has no client-recognizable behavior — the OSS-vs-proprietary distinction was raised as relevant by some participants and dismissed as irrelevant by others ("backup" is vaguely defined regardless of licensing model).
- **General critique:** `ops` isn't part of the official spec, and "if I'm having to stop and think about which prefix to use, then something has gone wrong" — i.e., friction in classification defeats the purpose of the convention.

**Converging takeaway:** keep your type list as small as your team can consistently apply without hesitation. Every extra type is a judgment call contributors will get wrong, which erodes the automation benefits the spec exists to provide.

A related, more semantic debate concerns `feat` itself: some argue "feature" shouldn't be shortened to "feat," since "feat" is already an English word meaning something requiring skill, strength, or courage — not every feature qualifies as a feat. This shows even the two "official" types aren't beyond bikeshedding. (Counter-examples proposed in the same discussion for a hypothetical "benchmark change" type included "benchg" and "benchmod" as portmanteaus, illustrating how quickly naming debates can spiral once a team starts inventing its own types.)

---

## 14. Decision Guide / Flowchart

Walk through in order and stop at the first "yes":

1. **Does it add a new capability?** → `feat`
2. **Does it correct wrong behavior?** → `fix`
3. **Is performance the principal reason for the change?** → `perf`
4. **Does it restructure working code without changing behavior?** → `refactor`
5. **Does it change only tests?** → `test`
6. **Does it change only documentation?** → `docs`
7. **Does it change only formatting?** → `style`
8. **Does it affect dependencies or the build system?** → `build`
9. **Does it affect CI workflows?** → `ci`
10. **Does it undo a previous commit?** → `revert`
11. **Is it general repository maintenance that fits nowhere else?** → `chore`

If a single commit genuinely contains multiple independent kinds of work, split it — the Conventional Commits FAQ recommends making multiple commits when a change fits more than one type whenever possible.

Mermaid version of the same flow:

```mermaid
flowchart LR
    A[Start: What changed?] --> B{New feature?}
    B -- Yes --> C[feat]
    B -- No --> D{Bug fix?}
    D -- Yes --> E[fix]
    D -- No --> F{Performance only?}
    F -- Yes --> G[perf]
    F -- No --> H{Code structure only?}
    H -- Yes --> I[refactor]
    H -- No --> J{Formatting only?}
    J -- Yes --> K[style]
    J -- No --> L{Tests only?}
    L -- Yes --> M[test]
    L -- No --> N{Documentation only?}
    N -- Yes --> O[docs]
    N -- No --> P{Build system?}
    P -- Yes --> Q[build]
    P -- No --> R{CI/CD pipeline?}
    R -- Yes --> S[ci]
    R -- No --> T{Maintenance task?}
    T -- Yes --> U[chore]
    T -- No --> V{Reverting commit?}
    V -- Yes --> W[revert]
    V -- No --> X[Review if change is needed]
```

---

## 15. Difficult / Ambiguous Real-World Cases

**Dependency update**
```
build(deps): update Laravel to 13.1              # framework/library upgrade
chore(deps-dev): update PHPUnit                    # dev-only housekeeping under a team policy
fix(deps): upgrade package affected by request-smuggling vulnerability   # security-driven
```

**Database migration**
```
feat(database): add course subscription tables     # new functionality
fix(migration): preserve nullable publication dates # bug correction
perf(database): index category and publication status
refactor(database): consolidate duplicate indexes   # no behavior change
```

**Configuration change**
```
feat(config): allow configurable session lifetime
fix(config): use secure cookies in production
chore(config): remove obsolete environment examples
```

**Route change**
```
feat(routes): add staff profile endpoint
fix(routes): preserve locale during staff redirects
refactor(routes): group library endpoints by prefix
feat(routes)!: rename news archive endpoints

BREAKING CHANGE: Replace /posts/news with /news in external links.
```

**CSS / template change**
```
style(blade): normalize indentation                          # pure formatting
feat(frontend): add faculty statistics cards                  # new visual component
fix(frontend): prevent cards from overflowing on mobile        # broken layout
refactor(blade): extract shared staff card partial             # same output, cleaner structure
```

**Translation change**
```
fix(i18n): correct Russian library navigation label
feat(i18n): add Karakalpak locale
docs(i18n): update Uzbek installation guide
```

**Security change**
```
fix(security): validate attachment ownership before download
feat(security): add two-factor authentication
refactor(security): centralize authorization checks   # internal hardening, no observable change
```

**Logging change**
```
feat(observability): add structured request logs
fix(logging): redact authorization headers
refactor(logging): centralize log context generation
```

**"What if it fits nowhere?"** — use `chore` for maintenance tasks that don't fit other categories; if it's truly unique, double-check whether it's actually a disguised feature or fix first.

---

## 16. Best Practices for Writing Commits

- **Atomic commits** — one focused, logical change per commit; split large PRs rather than bundling unrelated work.
- **Imperative, present tense** — "add", "fix", "update" — not "added"/"fixed"/"adds".
- **Lowercase, no trailing period** on the subject line (per commitlint defaults); Angular's own guideline additionally calls for non-capitalized, present-tense summaries.
- **Be specific** — avoid vague subjects like "fix stuff" or "chore: changes."
- **Explain the *why*, not just the *what*, in the body** — motivation, trade-offs, comparison with prior behavior.
- **Reference issues/PRs in footers** — `Closes #123`, `Fixes JIRA-456`, `Refs: #789`.
- **Keep breaking changes visible** with the `!` notation in addition to (not instead of) the `BREAKING CHANGE:` footer when the change is significant.
- **Define scopes consistently** for your project and document them (especially valuable in monorepos/large codebases).
- **Document your team's exact type list and edge-case rulings** in `CONTRIBUTING.md` — this is the single biggest lever for reducing classification friction across contributors.
- **Avoid committing WIP directly to shared/main branches.**
- **Treat pre-1.0 development as already released** — follow the spec from day one rather than "cleaning it up later."
- **Header length:** keep to commitlint's 100-character max where enforced; Git's traditional guidance suggests aiming even shorter (~50 chars) for the summary line where practical.

---

## 17. Tooling & Automation

### commitlint
Validates commit messages against the Conventional Commits format. Configurable rules include:
- `type-enum` — defines the allowed commit types
- `type-case` — enforce lowercase types
- `subject-case` — enforce subject casing rules
- `subject-empty` — disallow empty subjects
- `subject-full-stop` — disallow trailing periods
- `header-max-length` — cap header length (default around 100 chars in the conventional preset)

Example config:
```javascript
// commitlint.config.js
export default {
    extends: ['@commitlint/config-conventional'],
    rules: {
        'type-enum': [
            2,
            'always',
            [
                'feat', 'fix', 'docs', 'style', 'refactor', 'perf',
                'test', 'build', 'ci', 'chore', 'revert',
                // Optional project-specific additions:
                'content', 'release',
            ],
        ],
        'type-case': [2, 'always', 'lower-case'],
        'subject-empty': [2, 'never'],
        'subject-full-stop': [2, 'never', '.'],
        'header-max-length': [2, 'always', 100],
    },
};
```

### Commitizen
Provides an interactive CLI/GUI prompting for type, scope, message, description, breaking changes, and closing issues — lowering the barrier to writing correctly formatted commits.

```bash
npm install --save-dev commitizen
```

### semantic-release
Automates the whole package release workflow: determining the next version number from commit history, generating release notes, and publishing the package. Its `commit-analyzer` package defines the default type→release-level rules described in Section 10, and these are user-configurable.

### Husky (git hooks)
Wires commitlint into a pre-commit/commit-msg hook so bad-format commits are blocked at commit time.

```bash
npm install --save-dev @commitlint/cli @commitlint/config-conventional husky
npx husky install
npx husky add .husky/commit-msg 'npx --no-install commitlint --edit "$1"'
```

### Raw commit-msg hook regex (no Node tooling required)
```bash
#!/usr/bin/env bash
COMMIT_MSG_FILE=$1
if grep --quiet --extended-regexp " into |^Merge " "$COMMIT_MSG_FILE"; then
  exit 0
fi
COMMIT_MSG=$(cat "$COMMIT_MSG_FILE")
CONVENTIONAL_COMMIT_REGEX='^(feat|fix|docs|style|refactor|test|chore|build|ci|perf|revert)(\([a-zA-Z0-9_.-]+\))?(!)?:\s.*$'
# ... validate COMMIT_MSG against CONVENTIONAL_COMMIT_REGEX, exit non-zero on mismatch
```

A slightly different variant seen in the wild for pre-receive hooks:
```bash
commit_msg_type_regex='feat|fix|refactor|style|test|docs|build|ci|chore|perf'
commit_msg_scope_regex='.{1,20}'
commit_msg_description_regex='.{1,100}'
commit_msg_regex="^(${commit_msg_type_regex})(\(${commit_msg_scope_regex}\))?: (${commit_msg_description_regex})\$"
```

### Changelog generation
- **conventional-changelog** — generates changelogs from commit history.
- **release-please** (Google) — creates release PRs automatically on GitHub.
- The Angular changelog preset normally surfaces only `feat → Features`, `fix → Bug Fixes`, `perf → Performance Improvements` sections by default, plus breaking changes regardless of type; other prefixes (`build`, `ci`, `docs`, `style`, `refactor`, `test`) are commonly valid commits that are nonetheless **omitted from the public changelog by default**. This is configurable per project via the changelog config spec — a valid commit type does not automatically mean it appears in the generated changelog.

---

## 18. Full Worked Examples

**Multi-paragraph body with multiple footers:**
```
fix: prevent racing of requests

Introduce a request id and a reference to latest request. Dismiss
incoming responses other than from latest request.

Remove timeouts which were used to mitigate the racing issue but are
obsolete now.

Reviewed-by: Z
Refs: #123
```

**Breaking change with migration instructions:**
```
feat!: drop support for Node 6

BREAKING CHANGE: use JavaScript features not available in Node 6.
Users should upgrade to Node 8 or higher.
Migration guide: https://example.com/node-6-deprecation
```

**Scope + breaking change + issue reference:**
```
feat(api)!: remove ticket list endpoint

refers to JIRA-1337
BREAKING CHANGE: ticket endpoints no longer support listing all entities.
Use the paginated endpoint instead: GET /api/tickets/page/{page}
```

**Revert with reason:**
```
revert: feat: add amazing new feature

This reverts commit 1234567890abcdef1234567890abcdef12345678.
Reason for revert: caused performance regression in production
```

**Custom/team-specific type:**
```
hotfix: critical security patch for authentication bypass

Fixes CVE-2026-1234
```

**Feature with body and issue reference:**
```
feat(library): add keyword suggestions

Return matching keywords after the user enters at least two characters.
Search all available translations instead of limiting results to the
currently selected locale.

Closes: #184
```

**Bug fix with footer:**
```
fix(downloads): force HTTPS for attachment URLs

Generated attachment links could use HTTP behind the production proxy,
causing browsers to block downloads as mixed content.

Fixes: #219
```

**Pure refactor, explicitly unchanged behavior:**
```
refactor(staff): extract meta description generator

Move HTML stripping, whitespace normalization, and length limiting into a
dedicated service. The generated description remains unchanged.
```

**Breaking API change with full detail:**
```
feat(api)!: replace page pagination with cursors

Cursor pagination avoids inconsistent results when records are inserted
while a client is navigating through a collection.

BREAKING CHANGE: The page and per_page parameters are no longer accepted.
Clients must send cursor and limit instead.

Refs: API-142
```

**Panchang/ephemeris-flavored mixed log (project-relevant example set):**
```
feat(panchang): add Panchak weekday-type classification
fix(ephemeris): correct sidereal offset for Lahiri ayanamsa
perf(ffi): reduce FFI call overhead in batch calculations
docs(readme): document de440s.bsp kernel requirement
build(deps): bump swisseph binding to latest upstream sync
test(panchang): add Ekadashi resolution edge cases for 2026
chore: update .gitignore for build artifacts
refactor(translit): simplify IAST-to-Devanagari mapping table
ci: add PHP 8.3 matrix to GitHub Actions
revert: feat(panchang): add Panchak weekday-type classification
style: apply Laravel Pint formatting across src/
feat(api)!: change ayanamsa mode parameter from int to enum

BREAKING CHANGE: integer ayanamsa codes are no longer accepted; use the AyanamsaMode enum instead.
```

---

## 19. Recommended Practical Type Sets

### General-purpose minimal set
The pragmatic default shipped by commitlint's `@commitlint/config-conventional`, and the set covering the vast majority of real-world commits:
```
build | chore | ci | docs | feat | fix | perf | refactor | revert | style | test
```
Add project-specific types only when you find yourself repeatedly needing `chore` as a catch-all for something more specific (e.g. `deps` for a package-heavy repo, `i18n` for a project adding new locale files regularly).

### Laravel/PHP-oriented recommendation (directly applicable to package/monorepo work)
Keep the standard eleven as **types**:
```
feat, fix, docs, style, refactor, perf, test, build, ci, chore, revert
```
...and use project-oriented **scopes**, e.g.:
```
admin, api, auth, cache, categories, config, database, deps, docker, events,
frontend, i18n, library, mail, menu, migrations, news, permissions, posts,
programs, queue, routes, search, security, session, staff, storage, tabs,
units, users
```

Examples:
```
feat(staff): add multilingual profile slugs
fix(session): reset locale when browser session expires
perf(library): eager-load book attachments
refactor(tabs): extract multilingual tab validation
build(deps): update Laravel localization package
ci: run Pest and PHPStan on pull requests
test(news): cover announcement moderation workflow
docs: document production HTTPS requirements
style(blade): apply consistent attribute formatting
chore(repo): update editor configuration
```

**When to genuinely add a type beyond the eleven:** only when it earns a real behavioral difference — a distinct changelog section, distinct release rule, automated routing/ownership, or compliance need. Otherwise route the concept through scope instead (Section 9).

---

## 20. FAQ

**What if my change doesn't fit any type?**
Use `chore` for maintenance tasks that don't fit other categories. If it seems truly unique, double-check whether it's actually a `feat` or `fix` in disguise first.

**Can I use custom commit types?**
Yes — the spec explicitly allows it — but custom types may break automated tooling unless configured for them (e.g. via commitlint's `type-enum` or a custom changelog config). Some tools (e.g. `cog`) support custom types through configuration.

**How do I indicate a breaking change in a `fix` commit?**
Use `!`: `fix(api)!: remove deprecated endpoint`, and/or add a `BREAKING CHANGE:` footer. Breaking changes can attach to any type, not just `feat`.

**What's the difference between `refactor` and `style`?**
`refactor` changes internal structure without affecting behavior; `style` only changes formatting (whitespace, indentation, punctuation) without changing code structure at all.

**Does `perf` bump the version?**
Depends on your tooling: semantic-release's default Angular-style analyzer treats it as a PATCH; the base spec itself makes no such guarantee.

**Should dependency bumps be `build` or `chore`?**
Both are used in the wild. The commitlint definition favors `build(deps)`; many teams use `chore(deps)` instead. Pick one and standardize it in `CONTRIBUTING.md`.

**Is `chore` disappearing from Angular's own convention?**
Angular's officially documented type/scope list for its own repo omits `chore` (and `style`) — but `chore` remains alive and well in the broader commitlint/community ecosystem and in Angular's historical usage/discussions. Both facts are true simultaneously; they just describe different points/scopes of "Angular convention."

---

## 21. Sources

- conventionalcommits.org — official specification (v1.0.0 and beta revisions)
- Angular's `CONTRIBUTING.md` / `commit-message-guidelines.md` (angular/angular, angular/angular-cli)
- `@commitlint/config-conventional` README and source (conventional-changelog/commitlint)
- `semantic-release/commit-analyzer` documentation
- `conventional-changelog-angular` preset README
- Semantic Versioning 2.0.0 specification (semver.org)
- semantic-release troubleshooting/support docs
- `conventional-changelog-config-spec`
- BAVAGA — cross-repo commit-type frequency analysis (Angular, Electron, Jenkins X, yargs, etc.)
- Community cheat sheets and GitHub discussion threads on extending the type list (including the `ops:` debate and the `feat` naming debate)
- Gitmoji convention references
- Git's own `git-commit` documentation (message-formatting guidance)
