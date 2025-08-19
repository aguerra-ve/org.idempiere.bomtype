# iDempiere Plugin Template

Este repositorio es una **plantilla** para plugins/extensiones de iDempiere.
Incluye:
- Reglas **Cursor** como submódulo en `.cursor/` (reglas comunes).
- Estructura mínima de proyecto.
- CI de ejemplo (build + tests).

## Usar esta plantilla
1. En GitHub, pulsa **Use this template**.
2. Clona tu nuevo repo y ejecuta:
   ```bash
   git submodule update --init --recursive
   ```
Esto trae las reglas de Cursor a `.cursor/`.

## Requisitos

* Java 11/17 LTS
* Maven 3.8+
* PostgreSQL (si aplica)
* Docker (opcional)

## Inicio rápido

```bash
mvn -q -DskipTests package
```

## Actualizar reglas comunes (.cursor)

Si el repo de reglas comunes avanza:

```bash
git submodule update --remote --init --recursive
git add .cursor
git commit -m "chore: bump cursor rules"
git push
```

## Estructura

```
.
├─ .cursor/                 # Submódulo: reglas Cursor (comunes)
├─ .github/workflows/       # CI
├─ src/main/
├─ src/test/
└─ README.md
```
