---
name: creating-skills
description: Complete guide for creating Agent Skills following the agentskills.io specification. Use when creating new skill documentation, understanding SKILL.md format requirements, or validating existing skills.
metadata:
  repository: https://github.com/code-soup/mad-skills
  version: "1.0"
---

# Creating Agent Skills

Comprehensive guide for creating Agent Skills documentation following the agentskills.io specification.

## When to Use
- Creating new skill documentation for classes, traits, or utilities
- Understanding the proper SKILL.md format and structure
- Validating existing skills against the specification
- Learning about progressive disclosure and context optimization
- Setting up optional directories (scripts, references, assets)

## Directory Structure

A skill is a directory containing at minimum a SKILL.md file:

```
skills/skill-name/          # e.g. in code-soup/mad-skills/skills/
├── SKILL.md                # Required: metadata + instructions
├── scripts/                # Optional: executable code
├── references/             # Optional: additional documentation
└── assets/                 # Optional: templates, resources
```

Install via Skillshare: `skillshare install github.com/code-soup/mad-skills/skills --track`

## SKILL.md Format

### Required YAML Frontmatter

Every SKILL.md must start with YAML frontmatter containing required and optional fields:

```yaml
---
name: skill-name
description: What this skill does and when to use it. Max 1024 characters.
license: Apache-2.0                    # Optional
compatibility: Requires git, docker    # Optional (max 500 chars)
metadata:                              # Optional
  author: example-org
  version: "1.0"
allowed-tools: Bash(git:*) Read        # Optional (experimental)
---
```

### Frontmatter Field Requirements

#### name (Required)
- **Length:** 1-64 characters
- **Format:** Lowercase letters, numbers, hyphens only
- **Rules:**
  - Must match parent directory name
  - Cannot start or end with hyphen
  - No consecutive hyphens
  - Valid: `pdf-processing`, `data-analysis`, `code-review`
  - Invalid: `PDF-Processing`, `-pdf`, `pdf--processing`

#### description (Required)
- **Length:** 1-1024 characters
- **Content:** Describe what the skill does AND when to use it
- **Include:** Specific keywords that help agents identify relevant tasks
- **Good:** "Extracts text from PDFs, fills forms, merges files. Use when working with PDF documents or when user mentions PDFs, forms, or document extraction."
- **Poor:** "Helps with PDFs."

#### license (Optional)
- Short license name or reference to bundled license file
- Example: `Apache-2.0` or `Proprietary. LICENSE.txt has complete terms`

#### compatibility (Optional)
- **Length:** 1-500 characters if provided
- **Use when:** Skill has specific environment requirements
- **Examples:**
  - `Designed for Claude Code (or similar products)`
  - `Requires git, docker, jq, and access to the internet`

#### metadata (Optional)
- Map of string keys to string values
- Store additional properties not in the spec
- Use unique key names to avoid conflicts
- Example: `author: example-org`, `version: "1.0"`

#### allowed-tools (Optional)
- Space-delimited list of pre-approved tools
- Experimental feature, support varies
- Example: `Bash(git:*) Bash(jq:*) Read`

### Body Content (Markdown)

After frontmatter, write instructions in Markdown. No format restrictions.

**Recommended sections:**
- Step-by-step instructions
- Code examples with inputs/outputs
- Common edge cases
- When to use specific methods

**Keep main SKILL.md under 500 lines.** Move detailed content to reference files.

## Progressive Disclosure Strategy

Structure skills for efficient context usage:

1. **Metadata (~100 tokens):** `name` and `description` loaded at startup for all skills
2. **Instructions (<5000 tokens):** Full SKILL.md body loaded when skill is activated
3. **Resources (as needed):** Files in `scripts/`, `references/`, `assets/` loaded only when required

This three-tier approach minimizes context usage while maximizing information availability.

## Optional Directories

### scripts/
Contains executable code that agents can run.

**Requirements:**
- Self-contained or clearly document dependencies
- Include helpful error messages
- Handle edge cases gracefully

**Supported languages:** Python, Bash, JavaScript (depends on agent implementation)

### references/
Contains additional documentation loaded on demand.

**Common files:**
- `REFERENCE.md` - Detailed technical reference
- `FORMS.md` - Form templates or structured data
- Domain-specific files (`finance.md`, `legal.md`)

**Keep files focused.** Smaller files mean less context usage when loaded.

### assets/
Contains static resources.

**Examples:**
- Templates (document templates, configuration templates)
- Images (diagrams, examples)
- Data files (lookup tables, schemas)

## File References

Use relative paths from skill root when referencing files:

```markdown
See [the reference guide](references/REFERENCE.md) for details.

Run the extraction script:
scripts/extract.py
```

**Keep references one level deep.** Avoid deeply nested reference chains.

## Writing Effective Skills

### Be Concise
- Focus on practical usage
- Avoid unnecessary details
- Keep examples short and clear
- Target <500 lines for main SKILL.md

### Be Actionable
- Show real code examples
- Explain when to use, not just what it is
- Include common use cases
- Provide copy-paste ready code

### Be Specific
- Use actual class/method names
- Show real parameters and return values
- Include file paths and locations
- Demonstrate key features with examples

### Target AI Agents
- Write for code generation
- Include context and relationships
- Explain dependencies clearly
- Use specific keywords in descriptions

## Common Patterns for This Codebase

### For Classes
```markdown
## Location
`wp-content/themes/public/includes/path/class-name.php`

## Constructor Parameters
- `param_name` - Description (required/optional, default: value)

## Methods
- `method_name($param)` - Description and return value
```

### For Traits
```markdown
## Location
`wp-content/themes/public/includes/traits/trait-name.php`

## Usage
\`\`\`php
use HelloPublic\Traits\Trait_Name;

class My_Class {
    use Trait_Name;
}
\`\`\`

## Methods
List all public methods with signatures
```

### For Handlers/Services
```markdown
## When to Use
- Specific use case 1
- Specific use case 2

## How to Use
\`\`\`php
$handler = new Handler_Name($config);
$result = $handler->method();
\`\`\`
```

## Validation

Use the skills-ref reference library to validate:

```bash
skills-ref validate ./skill-name
```

This checks:
- SKILL.md frontmatter is valid
- Name follows conventions
- Required fields are present
- Field lengths are within limits

## Validation Checklist

Before finalizing a SKILL.md:

- [ ] YAML frontmatter present with name and description
- [ ] Name matches directory name (lowercase, hyphenated)
- [ ] Name is 1-64 characters, no invalid characters
- [ ] Description is 1-1024 characters
- [ ] Description explains what AND when to use
- [ ] "When to Use" section present
- [ ] "How to Use" section with code examples
- [ ] Code examples are complete and correct
- [ ] File paths are accurate
- [ ] Method signatures match actual implementation
- [ ] No unnecessary verbosity
- [ ] Under 500 lines (or split into references)
- [ ] Proper markdown formatting

## Examples

### Good Description
```yaml
description: Manages JWT token lifecycle for API authentication including retrieval, caching, and automatic expiration handling. Use when implementing JWT-based API authentication with automatic token refresh.
```

### Poor Description
```yaml
description: Handles tokens.
```

### Good "When to Use"
```markdown
## When to Use
- Implementing JWT authentication for APIs
- Managing token lifecycle automatically
- Caching authentication tokens
- Handling token expiration and refresh
```

### Poor "When to Use"
```markdown
## When to Use
- Working with tokens
```

## Common Mistakes to Avoid

### ❌ Too Verbose
Don't write lengthy explanations of every detail. Keep it practical.

### ❌ Missing Examples
Don't describe without showing code. Always include working examples.

### ❌ Generic Descriptions
Don't use vague descriptions like "handles data" or "manages things".

### ❌ Missing "When to Use"
Don't skip this section - it's critical for AI agents to know when to activate the skill.

### ❌ Outdated Information
Don't document methods that don't exist. Always verify against actual implementation.

### ❌ Wrong File Paths
Don't guess file locations. Verify the actual path in the codebase.

### ✅ Complete and Accurate
Always verify method signatures, parameters, and return values against the actual code.

## Naming Conventions

### Directory Names
- Lowercase
- Hyphenated (kebab-case)
- Descriptive
- Examples: `jwt-auth-handler`, `cache-manager`, `number-formatter`

### Skill Names (in frontmatter)
- Match directory name exactly
- Lowercase, hyphenated
- No spaces or underscores

### Titles (H1)
- Title Case or Sentence case
- Human-readable
- Examples: "JWT Auth Handler", "Cache Manager", "Number Formatter"

## Content Organization

### Recommended Section Order
1. YAML frontmatter
2. Title (H1)
3. Brief description (1-2 sentences, optional)
4. Location (optional but recommended)
5. When to Use (required)
6. How to Use (required with examples)
7. Constructor Parameters (if applicable)
8. Methods (if applicable)
9. Additional sections (features, patterns, etc.)
10. Best Practices (recommended)

### Code Examples
- Use proper syntax highlighting (```php, ```bash, etc.)
- Show complete, working examples
- Include common use cases
- Demonstrate key features
- Add comments for clarity

### Lists
- Use bullet points for features and options
- Use numbered lists for sequential steps
- Keep items concise and scannable

## Resources

- **Specification:** https://agentskills.io/specification
- **Reference Library:** https://github.com/agentskills/agentskills/tree/main/skills-ref
- **Validation Tool:** `skills-ref validate ./skill-name`

## Quick Start Template

```markdown
---
name: my-skill-name
description: Brief description of what this does and when to use it.
---

# My Skill Name

One sentence description.

## Location
\`path/to/file.php\`

## When to Use
- Use case 1
- Use case 2
- Use case 3

## How to Use

\`\`\`php
// Working code example
$instance = new My_Class();
$result = $instance->method();
\`\`\`

## Methods
- \`method_name($param)\` - Description

## Best Practices
- Practice 1
- Practice 2
```

