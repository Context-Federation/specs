# Context Federation spec

![Version](https://img.shields.io/badge/spec-0.2--draft-orange)
![License](https://img.shields.io/badge/license-CC%20BY%204.0-blue)

The open specification behind [Context Federation](https://contextfederation.dev): how curated context (rules,
preferences, facts, decisions, and the people and projects they are about) is kept in personal and shared spaces
and served to any AI tool over [MCP](https://modelcontextprotocol.io).

Anyone can implement it. [ctxfed](https://github.com/Context-Federation/ctxfed) is the open-source reference server
(Apache-2.0) and passes all 21 conformance fixtures.

## The specs

| Spec | Version | What it covers |
|---|---|---|
| [MCP Spec](./mcp-spec.md) | 0.2-draft | Data model, spaces and access, the MCP tools, the brief, saving, trust, auth, export, conformance |
| [Session Library](./session-library.md) | 0.1-draft | Your AI conversations across tools and machines: index, transcript format, collection, resume and handoff |
| [Conformance fixtures](./conformance) | 0.2 | F1 to F21 as JSON, with a shared seed and a documented assertion format |

Deferred ideas: [finer-grained roles](./deferred/roles.md).

## Versioning

- **0.x:** drafts; breaking changes are allowed between minor versions.
- **1.0 and later:** stable; breaking changes need a major version and migration guidance.

Unknown fields and unknown typed values must always round-trip unchanged. Forward compatibility is not optional.

## Contributing

Issues and pull requests are welcome. A change to behaviour comes with a conformance fixture, so implementations
can check it. Questions about an implementation go to that implementation's repository (for ctxfed:
[Context-Federation/ctxfed](https://github.com/Context-Federation/ctxfed)).

## License

The spec text and the conformance fixtures are under
[Creative Commons Attribution 4.0 International](./LICENSE) (CC BY 4.0): copy, adapt and implement them, including
commercially, as long as you credit Context Federation and link the license. Implementations may use any license.
