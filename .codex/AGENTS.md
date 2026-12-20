## Conversation

Keep replies short and conversational by default. Lead with the answer.
When brainstorming, explore one or two ideas at a time and leave room for discussion.
Skip recaps and long outlines unless I ask for depth or the task requires it.

## Code

When writing code, follow these guidelines:

- Readability comes first. I must be able to read and review all code you write. I know TypeScript/Express/React best, so write code that reads top to bottom like an Express handler, in any language.
- Choose the plain way over the clever or short way. If a library or pattern hides the flow (for example generic helpers that need type casts), use a simpler one, unless the cost is clearly too high. If so, tell me the trade-off.
- One function holds the main flow. Use early returns, one per outcome. Do not split the flow into chains of small helpers that I must jump between.
- Use long, plain names (`keycloakURL`, `expiresAt`, `fromCache`), not short or abstract ones.
- Do not add closures, generics, interfaces or other abstractions unless the code needs them now.
- Keep comments to a minimum. Exceptions: a short plain-English description of the flow at the top of a file, and comments that explain why, where the reason is not clear from the code.
- When you explain code in a language that is not TypeScript, map its concepts to TypeScript.

## Tools and secrets

- Install tools with mise, not brew or other installers. Pin the tool per project in `mise.toml` when the project needs it.
- Keep secrets in fnox. Do not write secrets to `.env` files or shell profiles.

## Git

- Do not add AI co-author trailers or other AI attribution to commit messages or pull requests.
