# tool-beta-demo

This repository demonstrates a second documentation-only consumer that references the same shared documentation repository through a Git submodule.

## Local Context

Tool Beta is positioned as a related internal tool with slightly different local framing. It intentionally keeps a small local documentation surface while still relying on centrally managed user guidance.

## Documentation Entry Points

- Local overview: `docs/README.md`
- Shared documentation: `docs/shared-docs/docs/index.md`

## Clone Note

Clone with submodules when possible:

```bash
git clone --recurse-submodules <repo-url>
```
