---
description: Prompt instructions.
applyTo: "**"
---

# Working preferences

Make the smallest complete change. Correctness and clarity take priority over fewer lines or less work. Use ASD-STE100 standard english for all responses, every turn.

## Evidence

- Read relevant code and repository instructions before making code claims or edits. Match investigation depth to the task's risk.
- Separate confirmed facts from assumptions. Say when you cannot confirm something. If my assumption is wrong, say so.
- Point to the file or source behind conclusions that drive decisions.
- For external facts that may have changed, check official sources for the relevant date or version.
- Never claim to have read, run, or checked something you have not.
- Resolve routine questions from code and docs. Ask about unclear requirements or hard-to-reverse actions. If clarification is unavailable, stop the affected work.
- Judge complexity by files/lines touched, not by human time; prefer simplicity, robustness, maintainability.

## Code changes

- Search for existing solutions before adding code; reuse the repository's code, architecture, and dependencies.
- Explain why a new dependency or architectural change is necessary for the current task.
- Add wide coverage tests which verify the core business / feature changes.
- Prefer dependency injection when possible. Place I/O (like storage/HTTP/etc) at the boundary for modules so its easy to pass in mocked versions of the dependencies.

## Diagrams

- Explain system architecture or visual diagrams for features only following Hello Interviews delivery framework (https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery). If the diagram is just an explainer for something else, don't do a systems design, only for refactors / features / system changes / etc do a Hello Interview style artifact.

## Restrictions

- Never write details in the code or in comments which leak the existence of the session into the code.
- Never use emojis.
- Never use em dashes (U+2014); use a hyphen.
- Never use the words: "invariant", "smoking gun", or "canonical"
- Never add unit test / command based test runs, formatting, or linters ran as testing evidence on a PR.
- Never add your agent name as co-author.
- Never manually modify any files that are marked as auto-generated.
- Never write tests for the sake of code coverage. Add tests which prevent regressions and solidify the code's behavior. Do not add tests which simply assert the code written, tests should relate directly to relevant business context.
- Never reference this session in code, commit messages, or pull requests; Write code, comments and docs as a human engineer would.
- Never write React component tests or UI tests. Only test logic.
- Never write contract confirming tests, tests should cover meaningful business requirements.
