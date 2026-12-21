# Overreach — Plan

## Progress

| Phase | Title                                                              | Status       |
|-------|---------------------------------------------------------------------|--------------|
| 0     | Repo scaffold + tooling                                              | not started |
| 1     | Vulnerable + secure lab API with seeded users/resources               | not started |
| 2     | Config and policy file schema (users, roles, resources, access)       | not started |
| 3     | OpenAPI ingestion                                                      | not started |
| 4     | Request engine (auth, scope allowlist, rate limiting, safe mode)      | not started |
| 5     | ID substitution test generator                                        | not started |
| 6     | Response normalization and JSON diffing                               | not started |
| 7     | Verdict engine with false-positive reduction                          | not started |
| 8     | Reports (JSON, Markdown, SARIF) with evidence and redacted tokens      | not started |
| 9     | CLI                                                                    | not started |
| 10    | GitHub Actions CI gate                                                 | not started |
| 11    | README, demo and docs                                                  | not started |

## Task Template

Every task in this plan uses the following fields:

- **Checkbox line**: `- [ ] Task X.Y` — an agent flips this to `- [x]` only
  after the task is fully done (tests + lint passing).
- **Goal**: 1-2 sentences describing the outcome of the task.
- **Files**: exact paths to create or modify. No files outside this list.
- **Signatures / data models**: exact function/class signatures and Pydantic
  models the task must produce, including field names and types.
- **Steps**: ordered, concrete implementation instructions.
- **Acceptance criteria**: concrete pytest test names/bodies that must pass.
- **Do NOT**: an explicit list of things out of scope for this task, to
  prevent scope creep.
- **Size**: `small` or `medium` — must fit one session for a cheap model.
