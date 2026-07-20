# Build Progress Log

Living log, updated every iteration. Newest first.

## Day 1

### Iteration 2 — GitHub layer (CI, templates, dependency automation)
- Added: 4 workflows (ci-java, ci-python, ci-frontend, docker-publish),
  dependabot.yml, CODEOWNERS, PR template, structured issue forms.
- Decisions: path-filtered CI (monorepo cost control); docker-publish guarded
  per-service so early tags don't fail; npm over pnpm (fewer moving parts,
  logged in decision-log); required status checks added progressively, not
  upfront (path-filter + required-check interaction).
- Verify: all YAML parses; workflows appear under Actions tab after push
  (idle until their paths exist).
- Commit: `chore(ci): github workflows, templates, and dependency automation`

### Iteration 1 — Repository scaffold (root meta files)
- Added: README, LICENSE (MIT), .gitignore, .gitattributes, .editorconfig,
  .env.example, CONTRIBUTING, CHANGELOG, SECURITY, CODE_OF_CONDUCT.
- Decisions: trunk-based branching; Conventional Commits; shared-lib
  restriction rule made binding in CONTRIBUTING.
- Verify: repo root complete; no build tooling yet (Iteration 3).
- Commit: `chore: repository scaffold (root meta files)`
