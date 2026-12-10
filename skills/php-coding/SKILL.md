---
name: php-coding
description: |
  Mad Skills hub for PHP and WordPress — routes to modern PHP practices, Refactoring.Guru patterns and
  refactoring (PHP examples), Carl Alexander WordPress OOP articles, and PHP-Scoper vendor isolation for
  WordPress plugins. Use for PHP 8.1+, SOLID, patterns, refactoring, or WordPress plugin architecture.
metadata:
  author: code-soup
  version: "1.1"
  repository: https://github.com/code-soup/mad-skills
  group: php-coding
---

# PHP coding (hub)

Single entry point for **Mad Skills** ([code-soup/mad-skills](https://github.com/code-soup/mad-skills)). Load the **child skill** that matches the task; read its `references/` for offline detail.

## Child skills

| Skill | Installed name (Skillshare) | Source |
|-------|-----------------------------|--------|
| WordPress OOP patterns | `wordpress-oop-patterns` | [Carl Alexander](https://carlalexander.ca/) |
| PHP best practices | `php-best-practices` | [haphpiness.com](https://haphpiness.com) |
| Design patterns (PHP) | `php-design-patterns-by-refactoring-guru` | [Refactoring.Guru](https://refactoring.guru/design-patterns/php) |
| Refactoring catalog | `php-refactoring-by-refactoring-guru` | [Refactoring.Guru](https://refactoring.guru/refactoring) |
| Vendor scoping (PHP-Scoper) | `wordpress-vendor-scoping-plugins` | PHP-Scoper workflow |
| Production deploy (GitHub Action) | `wordpress-plugin-production-deploy` | develop → master/main CI |

## Authoring

| Skill | Use when |
|-------|----------|
| `creating-skills` | Writing or validating `SKILL.md` files for Mad Skills / Skillshare |

## When to use which skill

| You need | Open |
|----------|------|
| WordPress hooks, entities, repositories, REST/admin architecture | `wordpress-oop-patterns` → `references/articles/` |
| PHP 8 language features, enums, types, modern syntax | `php-best-practices` → `SKILL.md` + `references/FEATURES.md` |
| Gang-of-Four style pattern with PHP sample | `php-design-patterns-by-refactoring-guru` → `references/patterns/{slug}.md` |
| Name a smell, choose a refactoring, before/after structure | `php-refactoring-by-refactoring-guru` → `references/techniques/{slug}.md` |
| Composer deps conflicting with theme/other plugins | `wordpress-vendor-scoping-plugins` → `SKILL.md`, `scripts/scope.py` |
| CI: build on develop, ship clean production branch | `wordpress-plugin-production-deploy` → `SKILL.md`, `.deployignore` |

## Install (Skillshare)

```bash
skillshare install github.com/code-soup/mad-skills/skills --track
skillshare sync
```

See repo [SKILLSHARE.md](https://github.com/code-soup/mad-skills/blob/master/SKILLSHARE.md).

## Attribution

Third-party content is indexed for agents with canonical URLs. See [ATTRIBUTION.md](ATTRIBUTION.md).