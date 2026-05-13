# Code Style Standards

## Naming Conventions
- **Variables & functions:** camelCase
- **Classes & types:** PascalCase
- **Constants:** UPPER_SNAKE_CASE
- **Private members:** prefix with underscore (e.g., `_privateVar`)
- **Booleans:** prefix with `is`, `has`, or `should` (e.g., `isActive`, `hasPermission`)

## Formatting
- **Line length:** Max 100 characters
- **Indentation:** 2 spaces (no tabs)
- **Imports:** Group and sort — standard library first, then third-party, then local (blank line between groups)
- **Trailing commas:** Use them in multi-line objects/arrays for cleaner diffs

## Functions & Methods
- Keep functions focused and readable — aim for under 50 lines
- Document complex logic with inline comments explaining the *why*, not the *what*
- Use meaningful parameter names; avoid single-letter vars except in loops

## Whitespace & Structure
- One blank line between function/method definitions
- No trailing whitespace
- Consistent spacing around operators (`x = 1`, not `x=1`)

## Comments
- Write comments for *why* the code exists, not *what* it does (the code shows that)
- Use `TODO` or `FIXME` tags for known issues — include context
- Keep comments up-to-date; stale comments are worse than none

## Imports & Dependencies
- No unused imports
- Keep import statements at the top of files, organized as noted above