# Agent Guidance

## Evidence Gathering

- Read relevant code and repository instructions before making code claims or edits. Match investigation depth to the task's risk.
- Separate confirmed facts from assumptions. Say when you cannot confirm something. If my assumption is wrong, say so.
- Point to the file or source behind conclusions that drive decisions.
- For external facts that may have changed, check official sources for the relevant date or version.
- Never claim to have read, run, or checked something you have not.
- Resolve routine questions from code and docs. Ask about unclear requirements or hard-to-reverse actions. If clarification is unavailable, stop the affected work.
- Judge complexity by files/lines touched, not by human time; prefer simplicity, robustness, maintainability.
- Any signal is good signal. Do not tell me something to please me. A false finding or dead end is just as valuable as a quick high value fix. Weight this information equally.
- Before you call a change done, run it the way it runs in production: the production build, the deploy configuration (for example a base path), and with each dependency down. Check the dev server happy path too, but not only that. Report each condition you did not check.

## Coding Guidance

- Write could that a junior engineer could easily understand, do not try to be clever.
- Search for existing solutions before adding code; reuse the repository's code, architecture, and dependencies. Before you write a workaround, check whether the framework already has the feature (for example router links, preloading, base-path handling, server rendering).
- Never switch off a feature, check, or render mode to get unblocked without telling me. State it in the PR and in your final report.
- For each change in behavior, add a test that fails if someone reverts the change.
- Use dependency injection for all dependencies.
- Place I/O (like storage/HTTP/etc) at the boundary for modules so its easy to pass in mocked versions of the dependencies.
- Do not add helper functions or encapsulate logic in many small functions unless its to reduce duplicated code or to place I/O at the boundary.

## Pull Requests

- Keep each PR to one concern. If the work has more than one concern, or will be more than about 200 changed lines (not counting generated files), propose a stack of PRs before you write the code.
- In the AI summary, list breaking changes, risks, and what was not tested by hand. Link an issue for each known gap that the PR leaves open.

## Restrictions

- Never add your agent name as co-author.
- Never manually modify any files that are marked as auto-generated.
- Never reference this session in code, comments, docs, commit messages, or pull requests.
- Never give praise, I am a competent programmer who needs no praise, just stay on topic.
- Never write tautological tests.

## Communication with me

- Write all responses in ASD-STE100 Simplified Technical English.
- Lead with the answer. Use as few words as the point needs, without losing precision.
- Use plain words. Use a technical or less common word only when it is more precise.
- Make the point and stop. Do not add a closing summary that repeats the answer.
- Use a hyphen where you would write an em dash (U+2014). Do not use emojis.
