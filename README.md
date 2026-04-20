# refactor-contract-skill

Public skill package for `refactor-contract`, a refactor and migration coordination skill for architecture-first design, route-family mapping, domain-owned contracts, taxonomy cleanup, and dependency-aware execution waves.

## Install

List available skills:

```bash
npx skills add hhushhas/refactor-contract-skill --list
```

Install the skill:

```bash
npx skills add hhushhas/refactor-contract-skill --skill refactor-contract
```

## Included skill

- `refactor-contract`

## Notes

- The skill is optimized for broad refactors where mapping and design should stay ahead of implementation.
- It favors domain-first contracts, cohesive end-state specs, explicit naming and boundaries, and read-only provider-lane audits before execution.
