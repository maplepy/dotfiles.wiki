# 🪝 Semantic Emoji Git Hook

A Git commit-msg hook that automatically adds semantic emojis to your commit messages based on conventional commit types.

## ✨ Features

- Automatically prepends appropriate emojis to your commits
- Supports conventional commit types
- Handles optional scopes in commit messages
- Preserves existing emoji commits
- Follows gitmoji standards

## 📥 Installation

1. Save the script as `.git/hooks/commit-msg`:
```bash
curl -o .git/hooks/commit-msg https://raw.githubusercontent.com/maplepy/dotfiles/master/dot_git-templates/hooks/executable_prepare-commit-msg
chmod +x .git/hooks/commit-msg
```

2. Make it executable:
```bash
chmod +x .git/hooks/commit-msg
```

## 🎯 Usage

Simply write your commits following the conventional commit format:

```bash
# Basic commit
git commit -m "feat: add new feature"
# ➡️ "✨ feat: add new feature"

# Commit with scope
git commit -m "fix(auth): resolve login issue"
# ➡️ "🐛 fix(auth): resolve login issue"
```

Here's an expanded table of commit types with detailed real-world examples:

## 🎯 Commit Types Reference

### Primary Types

| Type | Emoji | Purpose | Examples |
|------|-------|---------|----------|
| feat | ✨ | New features | `feat: add user authentication system`<br>`feat(dashboard): implement data visualization`<br>`feat(api): add rate limiting endpoints`<br>`feat(search): implement elasticsearch integration` |
| fix | 🐛 | Bug fixes | `fix: resolve memory leak in image processing`<br>`fix(auth): prevent token expiration issues`<br>`fix(ui): correct button alignment on mobile`<br>`fix(cart): resolve total calculation error` |
| docs | 📝 | Documentation | `docs: update API documentation`<br>`docs(readme): add deployment guide`<br>`docs(api): update swagger specifications`<br>`docs(contributing): add PR guidelines` |
| style | 🎨 | Code style/formatting | `style: apply prettier formatting`<br>`style(css): standardize color variables`<br>`style(lint): fix eslint warnings`<br>`style(components): organize imports` |

### Technical Changes

| Type | Emoji | Purpose | Examples |
|------|-------|---------|----------|
| refactor | ♻️ | Code restructuring | `refactor: convert to TypeScript`<br>`refactor(auth): switch to JWT tokens`<br>`refactor(api): migrate to Express middleware`<br>`refactor(store): implement Redux Toolkit` |
| perf | ⚡️ | Performance improvements | `perf: optimize image loading`<br>`perf(queries): add database indexes`<br>`perf(api): implement response caching`<br>`perf(bundle): reduce JavaScript payload` |
| test | ✅ | Testing changes | `test: add user service unit tests`<br>`test(api): implement integration tests`<br>`test(e2e): add checkout flow tests`<br>`test(auth): add login validation tests` |

### Infrastructure

| Type | Emoji | Purpose | Examples |
|------|-------|---------|----------|
| build | 👷 | Build system | `build: upgrade to webpack 5`<br>`build(deps): update node packages`<br>`build(docker): optimize container size`<br>`build(assets): add image optimization` |
| ci | 💚 | CI/CD changes | `ci: add automated deployment`<br>`ci(github): setup action workflows`<br>`ci(tests): add coverage reporting`<br>`ci(docker): add multi-stage builds` |
| chore | 🔧 | Maintenance | `chore: update dependencies`<br>`chore(git): update ignore rules`<br>`chore(deps): bump package versions`<br>`chore(scripts): update build commands` |

### Security & Critical

| Type | Emoji | Purpose | Examples |
|------|-------|---------|----------|
| security | 🔒 | Security updates | `security: implement XSS protection`<br>`security(auth): add rate limiting`<br>`security(api): add input validation`<br>`security(deps): patch vulnerabilities` |
| revert | ⏪️ | Reverting changes | `revert: remove faulty feature`<br>`revert(auth): return to session auth`<br>`revert(ui): restore previous design`<br>`revert(api): rollback breaking changes` |
| init | 🎉 | Project initialization | `init: bootstrap project`<br>`init(v2): start major version`<br>`init(feature): setup new module`<br>`init(monorepo): setup workspace` |

### Development Flow

| Type | Emoji | Purpose | Examples |
|------|-------|---------|----------|
| wip | 🚧 | Work in progress | `wip: start oauth implementation`<br>`wip(ui): draft dashboard layout`<br>`wip(api): begin graphql migration`<br>`wip(feat): implement shopping cart` |
| deps | ⬆️ | Dependencies | `deps: upgrade react to v18`<br>`deps(security): update vulnerable packages`<br>`deps(types): update typescript definitions`<br>`deps(ui): upgrade material-ui` |

### Feature Specific

| Type | Emoji | Purpose | Examples |
|------|-------|---------|----------|
| ui | 🎨 | UI/UX changes | `ui: redesign login page`<br>`ui(theme): implement dark mode`<br>`ui(mobile): improve responsive layout`<br>`ui(components): update button styles` |
| data | 🗃️ | Data changes | `data: update seed files`<br>`data(migration): add new columns`<br>`data(cache): implement redis storage`<br>`data(backup): add automated backups` |
| config | ⚙️ | Configuration | `config: update environment variables`<br>`config(webpack): optimize bundling`<br>`config(aws): update lambda settings`<br>`config(api): adjust rate limits` |

## 🎯 Scope Examples

Scopes provide additional context in parentheses:

```bash
feat(ui): add new button component
fix(auth): resolve token refresh
perf(api): optimize database queries
docs(readme): update installation steps
```

Common scope categories:
- Components: `(ui)`, `(api)`, `(db)`
- Features: `(auth)`, `(user)`, `(admin)`
- Technical: `(core)`, `(deps)`, `(test)`
- Platform: `(ios)`, `(android)`, `(web)`

## 🔄 Behavior

1. If a commit already has an emoji, it's left unchanged
2. Commits without a valid prefix default to "feat"
3. Scopes are optional but preserved if present
4. The hook maintains the original message case

## 💡 Tips

- Keep commit messages concise and descriptive
- Use scopes to indicate affected components
- Follow the conventional commits specification
- One change per commit for better history

## 🛠️ Customization

To add or modify emoji mappings, edit the `prefix_emoji` array in the script:

```bash
declare -A prefix_emoji=(
    ["your-type"]="🔥"  # Add custom types
)
```

## 🤝 Contributing

Feel free to submit issues and enhancement requests!

1. Fork the repository
2. Create your feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request