# Contribuir

## Flujo

1. Crea rama: `feat/...` o `fix/...`
2. Añade tests y docs si aplica.
3. Abre PR usando la plantilla.

## Estándares

* Cumple las **reglas Cursor** (`.cursor/`).
* Usa Conventional Commits: `feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`

## Submódulo `.cursor`

Tras clonar:

```bash
git submodule update --init --recursive
```

Para actualizar reglas:

```bash
git submodule update --remote --init --recursive
git add .cursor && git commit -m "chore: bump cursor rules"
```
