# Spec-Driven Development con Claude Code

Taller práctico · Unidades 1 y 2 · «Mi primera feature guiada por spec». Estructura estilo [GitHub Skills](https://skills.github.com): cada paso se valida con **GitHub Actions** y Mona te responde en un issue.

## Cómo empezar

1. Pulsa **Use this template** → *Create a new repository* (público, en tu usuario).
2. Espera ~20 s: el workflow *Step 0* crea el issue con el Paso 1 y activa el resto.
3. Trabaja en la rama `hu-01-listar-pedidos` y haz push; cada push dispara la validación del paso activo.

## Los 5 pasos

| Paso | Qué entregas | Qué valida Actions |
|---|---|---|
| 1 | `pedidos-web/AGENTS.md` | ≤40 líneas, 3 reglas SDD, comandos y convenciones reales, sin alucinaciones |
| 2 | `specs/HU-01-listar-pedidos/spec.md` | Sin TODO, ≥5 CA Dado/Cuando/Entonces exactos, ejemplos, errores, fuera de alcance |
| 3 | `specs/HU-01-listar-pedidos/plan.md` | Secciones, un test por cada CA, errores vía `Result` |
| 4 | Código + tests xUnit | `dotnet build/test`, `// CA-xx` por criterio, sin NuGet nuevos, **mutación `<=`→`<`** |
| 5 | Commit `feat: HU-01 ...` | Declara Claude Code + «revisado por mí», secretos, todo en verde |

## Estructura

```text
.github/workflows/   0-start + 1..5 (un workflow por paso, encadenados con gh workflow enable/disable)
.github/steps/       Instrucciones de cada paso (se publican como comentarios del issue)
.github/scripts/     validate.py (validadores) y mutation.sh
material/            Guía PDF y prompt maestro
pedidos-web/         API ASP.NET Core (.NET 10), Clean Architecture, 45 pedidos en memoria
```

No ejecutes `/init`: crea un `CLAUDE.md` y Claude Code dejaría de leer `AGENTS.md`.

&copy; GTI &bull; [MIT License](LICENSE)
