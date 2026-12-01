# OS report — pj-template#114

## Resultado
Auto-merge OK tras Merge Gate.

- PR: https://github.com/robert-flo/pj-template/pull/119
- Head: `d52f2088ac2486be27b8a813c81fcba3f17e72a1`
- Merge commit: `eb368e37d7109c5a3c48488a9b53ea2c4c7b9e52`
- Merge Danger: Door two-way / Blast Radius Low

## Evidencia
- Proof local: `make check` → `check: todo bien` en worktree `issue/114-molde-rutas-literales`.
- code-review: sin violaciones duras; Spec sin faltantes.
- CI: workflow `check` SUCCESS (run 46708272099).
- PR MERGEABLE/CLEAN; squash merge con `--match-head-commit`.

## Cambio
Molde `proyecto.yml` con rutas literales `/z-home-repos/repos` y `/z-home-repos/.bare`, ejemplos sin `dir` en molde/`nuevo-hijo`, aserciones de `prueba-onboarding.sh` actualizadas. `AGENTS.md` ya coherente (sin diff).
