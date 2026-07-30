<p align="center">
  <img src="banner.jpg" alt="Documentation Instructions — AI Docs · Standards" width="100%" />
</p>

# Documentation Instructions

Standardized guidelines for AI-assisted documentation and test coverage in .NET solutions. Use these instructions to keep XML documentation, naming conventions, and unit tests consistent across repositories.

## Overview

This repository centralizes Copilot and Cursor agent instructions for Refatora .NET projects. The rules cover:

- **XML documentation** — English `summary` and `remarks` for every member, with interface/implementation parity
- **Code safety** — No logic changes, no attribute removal, no breaking refactors during documentation passes
- **Unit testing** — xUnit, Moq, and FluentAssertions with 80% line coverage per artifact
- **Autonomous execution** — Batch processing, idempotent runs, and execution-first behavior for agents

Full specifications live in [`docs/overview.md`](docs/overview.md).

## Getting Started

### Option 1 — Reference from Cursor

Point your agent to the overview file when requesting documentation or test improvements:

```
Document the codebase using the instructions in docs/overview.md
```

### Option 2 — Copy into a project

Copy the instructions into your repository so GitHub Copilot and Cursor pick them up automatically:

```bash
mkdir -p .github
cp docs/overview.md .github/documentation-instructions.md
```

Commit the file and keep it in sync when this repository is updated.

## Documentation Standards

| Rule | Detail |
|------|--------|
| Format | English XML docs (`summary` + `remarks`) on all members |
| Scope | Full-file rewrites — no partial or skipped documentation |
| Interfaces | Identical XML between interface and implementation |
| Namespaces | Must match the physical folder structure |
| Logs | English only; translate existing messages during documentation |
| Style | Concise remarks with domain context — no invented behavior |

## Testing Standards

| Rule | Detail |
|------|--------|
| Coverage | Minimum 80% line coverage per artifact |
| Naming | `MethodName_ShouldExpectedBehavior_WhenCondition` |
| Pattern | AAA (Arrange, Act, Assert), deterministic, no real I/O |
| Mocking | Repositories, DbContext, HTTP clients, brokers, file system, time |
| Domain | Test entities and value objects with real instances — never mock them |

## License

This project is licensed under the [MIT License](LICENSE).

Copyright (c) 2026 Erick Dutra
