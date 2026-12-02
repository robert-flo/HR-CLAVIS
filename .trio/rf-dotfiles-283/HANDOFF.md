# Handoff — `rf-dotfiles-283`

## Qué se hizo
- PM leyó el spec `robert-flo/HR-CLAVIS#283` y los sub-issues `#285` y `#287`.
- Verificada la rama remota `origin/specs/283-bash-profile-y-fish-niri-nyxuri` en `robert-flo/rf-dotfiles` (base `origin/master` `0f24c5e`).
- Escrito `plan.md` con el orden DAG (`#285` → `#287`), decisiones de arquitectura y criterios de aceptación.

## Qué falta
- WK implementa `#285` y `#287` sobre `specs/283-bash-profile-y-fish-niri-nyxuri`, mergea cada sub-PR a la rama del spec, abre el PR final hacia `master` y entrega `wk.md`.
- RV revisa el PR final y publica `APRUEBO <sha>` o `BLOQUEO`.
- PM evalúa `## Merge Danger`, mergea si corresponde (o escala `needs-roberto`), limpia worktree/rama local y cierra el workspace del trío.

## Siguiente paso
- Actualizar `status.json` a paso `wk`, commitear y pushear `.trio/rf-dotfiles-283/`, y despachar el spec completo a WK (`wk-dotfiles-283`).
