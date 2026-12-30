# CHIMERA Command Lab

A research console bringing classical and quantum experiments, formal reasoning, and distributed-system visualizations into one workspace. Explore a local quantum statevector, inspect register and ZX diagrams, and follow lattice consensus and ledger views side by side.

## Explore the workspace

- **Lab:** local statevector composition and a GHZ fidelity visualization.
- **Formal layer:** a dedicated interface for formal research exercises.
- **Lattice and ledger:** distributed-system and record views.
- **Command, research, markets and chat:** supporting pages within the same workspace.

The application uses React, TypeScript, TanStack, and Vite, with a server and migration layer.

## Code map

| Path | Role |
| --- | --- |
| `src/routes/` | Research and dashboard pages |
| `src/components/` | Register, ZX, consensus and evidence visualizations |
| `src/lib/` | Shared application logic |
| `server/`, `migrations/` | Server and persistence components |
| `package.json`, `package-lock.json` | Package and dependency manifests |

## Development

Package scripts include `typecheck`, `lint`, `test` and `build:dev`. Validate them in an isolated environment before relying on a build. The standard build also invokes database migration.

The quantum lab describes itself as local statevector composition. Hardware execution and end-to-end integration are outside the evidence available here. No GitHub CI rollup was recorded at the reviewed source baseline.

## License

Consult the applicable repository licensing terms before reuse.
