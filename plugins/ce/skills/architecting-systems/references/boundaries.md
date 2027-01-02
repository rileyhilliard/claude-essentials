# Boundary Design

Good boundaries are the difference between a system where teams can work independently and one where every change requires cross-team coordination.

## Bounded Contexts

Different parts of your system mean different things by the same words. A "User" in auth is credentials and sessions. A "User" in billing is payment methods and invoices. A "User" in social is profiles and connections.

These should be separate models, not one god object that grows every field any consumer needs. In practice, bounded contexts become separate modules (or services) with their own types, storage, and logic. Communication between contexts happens through explicit interfaces or events, not shared database tables or direct imports.

**How to identify boundaries:** If two parts of the system change for different business reasons, they belong in different contexts. If a change in one area frequently breaks another, the boundary is missing or leaking.

**Start simple:** You don't need to get boundaries perfect on day one. Start with modules in a monolith. Extract to services later if the boundary proves real and the team needs independent deployment. Wrong service boundaries are much harder to fix than wrong module boundaries.

## API Boundaries

- **Contract-first:** Define the API before building it. The contract is the agreement; the implementation is an internal detail.
- **Version APIs that cross team or service boundaries from day one.** Internal APIs within a single service can wait until they stabilize.
- **Validate at boundaries:** Trust internal code. Validate external input aggressively (user input, API responses, file reads).

## Package/Module Boundaries

- Each package owns one domain concept
- Expose a minimal public API (single entry point where possible)
- Internal structure is private and can change freely
- Dependencies between packages flow in one direction

## Code in Another Language

Shell sent over SSH, SQL, Lua in Redis, a script injected into a page: once it's more than a line or two, it's a program of its own that happens to travel as a string. Built from string literals across many files, it has no linter, its comments sit far from the code they explain, and the two sides agree on exit codes and file names only by luck.

Give it a module of its own:

- **Real files** in that language, embedded at build time, with comments beside the code. Strip the comments before sending if size matters.
- **One builder** that puts a command together and sets every variable it uses. Callers pass values, never fragments of code.
- **One list** of the names, paths and exit codes that both sides use.
- **The parser for the output next to the code that prints it.** They change together.
- **No decisions.** The module knows how to do a thing, and its caller knows whether to. Keep the caller's rules free of I/O, and have a linter enforce both directions.

Then the language's own tools work. Lint the assembled command as well as the files: that finds the variable nobody sets. If the linter reports one in a library function, the library mixes parts with different needs, and that's where to split it.

Have each command name itself (a leading comment or no-op with its name). Logs, process lists and test doubles can then tell commands apart, and tests don't break when the text changes.
