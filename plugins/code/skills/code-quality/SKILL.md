---
name: code-quality
description: Code quality guidelines. ALWAYS use skill for ANY code changes.
---

# Code Quality Guidelines

## Don't write forgiving code

- Accept one input format. In TypeScript, avoid union types (`|`).
- Validate inputs with preconditions or schema libraries. When expectations are violated, throw instead of logging.
- Don't add defensive try/catch blocks; let exceptions propagate.
- Delete legacy code paths instead of keeping them as compatibility fallbacks.

## Naming

- Don't abbreviate: `number`, not `num`; `greaterThan`, not `gt`.
- When a class implements an interface, keep the interface name whole at the start or end of the class name: `BootstrapIdCriteriaVisitor` for a `CriteriaVisitor`, not `BootstrapCriteriaIdVisitor`.

## Comments

- A comment that explains what a method does means the method is misnamed. Rename the method and delete the comment.
- Keep existing comments and `TODO`s unless the change resolves them.
- Leave a `// TODO` where a change deliberately stops short.
- Emoji and unicode characters are welcome at the start of comments.

## Files

Confirm with the user before creating a new markdown file.

## Emoji

Emoji and unicode characters are welcome in doc headers.
