# Prompt Linter

Prompt validation, skill matching, and rewrite suggestions for THEMIS-QS.

## Features

- Skill matching with weighted triggers (Core: 20, Strong: 10, Weak: 3)
- Prompt rewriting with skill-specific templates
- Real-time linting with 300ms debounce

## API

```javascript
const linter = new PromptLinter(skills);
const result = linter.lint(prompt);
// Returns: { skillMatches, rewrites, score }
```

## Version

Current: 1.0.0
