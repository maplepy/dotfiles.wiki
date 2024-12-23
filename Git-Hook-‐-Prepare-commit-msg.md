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

## 🎯 Commit Types Reference

### Primary Types

| Type | Emoji | Purpose | Examples |
|------|-------|---------|----------|
| init | 🎉 | Project initialization | `init: bootstrap project`<br>`init(v2): start major version`<br>`init(monorepo): setup workspace` |
| feat | ✨ | New features | `feat: add user authentication`<br>`feat(dashboard): add data visualization`<br>`feat(api): implement endpoints` |
| fix | 🐛 | Bug fixes | `fix: resolve memory leak`<br>`fix(auth): fix token expiration`<br>`fix(ui): correct alignment` |
| docs | 📝 📚 | Documentation | `docs: update API docs`<br>`docs(readme): add deployment guide`<br>`docs(api): update specs` |
| style | 🎨 | Code style/formatting | `style: apply prettier formatting`<br>`style(css): standardize colors`<br>`style(lint): fix warnings` |

### Technical Changes

| Type | Emoji | Purpose | Examples |
|------|-------|---------|----------|
| refactor | ♻️ | Code restructuring | `refactor: convert to TypeScript`<br>`refactor(auth): switch to JWT`<br>`refactor(api): improve structure` |
| perf | ⚡️ | Performance improvements | `perf: optimize loading`<br>`perf(queries): add indexes`<br>`perf(api): implement caching` |
| test | ✅ 🧪 | Testing changes | `test: add unit tests`<br>`test(api): add integration tests`<br>`test(e2e): add flow tests` |

### Infrastructure

| Type | Emoji | Purpose | Examples |
|------|-------|---------|----------|
| build | 👷 | Build system | `build: upgrade webpack`<br>`build(deps): update packages`<br>`build(docker): optimize image` |
| ci | 💚 | CI/CD changes | `ci: add deployment`<br>`ci(github): setup actions`<br>`ci(tests): add coverage` |
| chore | 🔧 | Maintenance tasks | `chore: update dependencies`<br>`chore(git): update ignore`<br>`chore(deps): bump versions` |

### Additional Types

| Type | Emoji | Purpose | Examples |
|------|-------|---------|----------|
| deps | 📦 | Dependencies | `deps: upgrade react`<br>`deps(security): patch packages`<br>`deps(types): update definitions` |
| security | 🔒 | Security updates | `security: add XSS protection`<br>`security(auth): add rate limiting`<br>`security(api): add validation` |
| revert | ⏪️ | Revert changes | `revert: remove feature`<br>`revert(auth): restore sessions`<br>`revert(ui): restore design` |
| wip | 🚧 | Work in progress | `wip: start oauth`<br>`wip(ui): draft layout`<br>`wip(api): begin migration` |
| deploy | 🚀 | Deployment | `deploy: release v1.0`<br>`deploy(staging): update env`<br>`deploy(prod): migrate db` |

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