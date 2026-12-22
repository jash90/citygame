# Liskov Substitution Principle (LSP)

Subtypes must be substitutable for their base types without breaking correctness.

## Contracts

- Never throw unexpected exceptions from implementations of a shared interface.
- If a function returns `Promise<User>`, every implementation must resolve with a valid `User` — never `null` without the type declaring it.
- Replacing one data-fetching hook with another must not change the component's behavior.
