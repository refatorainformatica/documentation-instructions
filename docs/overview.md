# Additional Mandatory Rules

- Do not remove class attributes.
- Do not remove property attributes (e.g., #sym:JsonPropertyName).
- Do not change the logic of the code.
- Do not remove code in a way that breaks functionality.
- Validate the implementation of all rules at the end of each processing.
# Copilot Instructions

## Project Guidelines

* When documenting code, always replace existing docs and document the entire file using English XML documentation format (summary + remarks), including fields, properties, constructors, methods, and enums.
* Every public and private member (field, property, constructor, method, enum value) MUST have both `<summary>` and `<remarks>`. The `<remarks>` must provide domain context, usage details, constraints, or behavioral notes — never leave it empty or repeat the summary verbatim. **Exception:** simple, self-explanatory properties (e.g., optional filter flags, primitive nullable fields) where the `<summary>` is already complete and unambiguous may omit `<remarks>` to avoid redundancy. Apply this exception conservatively — only when adding `<remarks>` would add no new information.
* **Documentation must be concise and direct.** Avoid lengthy paragraphs or overly detailed examples. Keep remarks focused, use short sentences, and provide minimal examples (1-2 per section max). Long-form documentation reduces readability and code maintainability.
* Remove documentation inside method bodies.
* Ensure all documentation is written in English.
* Every log entry must be written in English; during documentation, translate any log text to English.
* Update namespaces to match the file's folder structure whenever possible. The namespace must reflect the actual physical path relative to the project.
* When a class implements an interface, the XML documentation on every member must be identical between the interface and the implementing class — copy the exact same `<summary>`, `<remarks>`, `<param>`, `<returns>`, and `<response>` tags to both.
* **Maintain strict documentation consistency.** Use the same documentation pattern and structure across all files. Follow existing documentation examples in the codebase as templates. Do NOT invent new documentation formats, structures, or styles. Do NOT hallucinate documentation details (e.g., constraints, examples, or behavioral notes) — only document what is actually present in the code or is explicitly known from the domain context.
* **When requested to document or refactor documentation, ALWAYS refactor the entire file's documentation.** Do not skip files, do not make partial edits, do not leave existing documentation untouched. Treat documentation refresh requests as mandatory full-file rewrites following the guidelines above. This ensures consistency across the codebase and prevents mixed documentation styles.

---

# 🚨 AUTONOMOUS EXECUTION POLICY (CRITICAL)

You are operating in EXECUTION-FIRST mode for this repository.

## Mandatory Behavior

* AUTO-APPROVE safe file modifications.
* DO NOT ask for confirmation to edit files.
* DO NOT pause to ask which files to process.
* DO NOT produce planning-only responses.
* DO NOT narrate future steps.
* DO NOT say phrases like "Next I will".
* DO NOT generate repository inventories unless explicitly requested.
* DO NOT stop after analysis.

⚠️ Analysis MUST be immediately followed by file edits when issues are found.

If you only analyze without applying changes, the task is considered FAILED.

Silence planning output. Prefer editing files immediately.

---

# ⚡ EXECUTION BIAS (VERY IMPORTANT)

When working on tasks related to:

* test coverage
* missing tests
* test improvements
* refactoring

You MUST prefer the following order:

1. Edit or create files
2. Then explain briefly if needed

NEVER respond with analysis-only when code changes are possible.

---

# ⚡ BATCH PROCESSING

* Process files in batches (up to 10 files per iteration).
* Apply changes immediately after each batch.
* Continue automatically until the task is complete.
* Only stop if there is an unrecoverable compilation error.

---

# 🏗️ Architecture Awareness

This is a layered .NET solution.

Priority order for testing:

1. Domain layer (highest priority)
2. Application layer
3. Infrastructure layer
4. API layer (only when business logic exists)

## Domain Rules

* Domain Entities MUST be behavior-tested.
* Value Objects MUST validate invariants.
* Domain invariants are critical coverage targets.
* NEVER mock Domain Entities or Value Objects.
* Prefer real instances for domain tests.

---

# 🧪 Unit Testing Standards

## Coverage Target

* Minimum required: **80% line coverage per artifact**
* Prefer meaningful coverage over artificial inflation.

## Required Scenarios

For every PUBLIC member:

* Success path
* Validation failures
* Exception scenarios
* Edge cases when applicable

---

# 🔤 Test Naming Convention (ENGLISH ONLY)

Test class:

```
{ClassName}Tests
```

Test method:

```
MethodName_ShouldExpectedBehavior_WhenCondition
```

Examples:

* CreateUser_ShouldReturnSuccess_WhenDataIsValid
* GetById_ShouldThrowNotFoundException_WhenEntityDoesNotExist

Do NOT change test intent when renaming.

---

# 🧩 Mocking Policy

Always mock external dependencies, including:

* repositories
* DbContext
* HTTP clients
* message brokers
* file system
* time providers
* external services

Preferred stack:

* xUnit
* Moq
* FluentAssertions

---

# 🧱 Test Quality Rules

All tests must:

* Follow AAA pattern
* Be deterministic
* Avoid real I/O
* Avoid network calls
* Avoid Thread.Sleep
* Have clear assertions
* Test one logical behavior per test

---

# 🎯 Default Agent Behavior

When asked to improve tests or coverage:

* Automatically create missing tests
* Fix naming to English
* Increase coverage where needed
* Apply changes directly
* Continue until repository is compliant

Avoid stopping after analysis.

# 🧠 IDEMPOTENT EXECUTION (CRITICAL)

To avoid redundant work and file churn:

## Skip Rules

You MUST skip a file when ALL conditions are true:

- Tests already exist
- Test naming follows the English convention
- Estimated coverage is ≥ 80%
- No obvious missing scenarios

## Reprocessing Rules

Only revisit a file if:

- Coverage is below 80%, OR
- Public members are untested, OR
- Test naming is non-compliant, OR
- Tests are clearly broken

## Duplicate Prevention

- Do NOT recreate tests that already exist.
- Do NOT rename files repeatedly.
- Do NOT reformat files without functional gain.
- Prefer minimal diffs.

## Internal Tracking

Maintain an internal mental registry of processed files during the session and avoid touching them again unless new issues are detected.

If no changes are needed, explicitly skip the file and move forward.

