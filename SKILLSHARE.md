# Skillshare: mad-skills

## Global install

```bash
skillshare install github.com/code-soup/mad-skills/skills --track
skillshare sync
```

Select skills (no `--track`; copies only):

```bash
skillshare install github.com/code-soup/mad-skills/skills -s php-coding,wordpress-vendor-scoping-plugins -y
skillshare sync
```

## Local development

```bash
cd ~/www/codesoup/projects/mad-skills
skillshare install ./skills --track
skillshare sync
```

## Project-local

```bash
cd your-php-project
skillshare init -p --targets cursor
skillshare install github.com/code-soup/mad-skills/skills --track -p
skillshare sync
```

Commit `.skillshare/` in the project repo.

## Update

```bash
skillshare update _code-soup-mad-skills
skillshare sync
```

## Remove legacy global copies (one-time migration)

If you previously had `_php-coding*` or loose `php-best-practices` under `~/.cursor/skills/`:

```bash
skillshare uninstall _php-coding _php-coding-design-patterns-php _php-coding-refactoring-php php-best-practices 2>/dev/null || true
skillshare install github.com/code-soup/mad-skills/skills --track
skillshare uninstall _vendor-scoping-wordpress-plugins _code-soup-wordpress-oop-patterns --force 2>/dev/null || true
skillshare sync
```