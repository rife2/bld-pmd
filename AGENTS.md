# AGENTS.md

## Build & Test

- Use the `bld` MCP tools (`bld__clean`, `bld__compile`, `bld__test`), not raw shell commands.
- `bld__test` does not recompile: run `bld__clean` and `bld__compile` first.
- `bld__test` passes arguments straight to JUnit:
  - `--select-class=<fully.qualified.TestClass>`
  - `--select-method='<fully.qualified.OuterTest$NestedTest>#<methodName>'`
- Use the `--option=value` form so the trailing `--reports-dir=...` is not consumed as an option value.

## Commit Messages

- Use light Markdown, with code identifiers in backticks (e.g., `methodName`, `variableName`).
- Always display the message after committing.

## Coding

- Prefer `record` types for immutable DTOs and value objects.
- Use `var` for local variables of non-primitive types.
- Use `try-with-resources` for streams, readers, and connections.
- Use `java.net.http.HttpClient` for HTTP.
- Add Javadoc to public classes and non-trivial public methods.