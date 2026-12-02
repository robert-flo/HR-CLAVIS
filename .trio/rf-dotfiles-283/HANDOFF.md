# Handoff — `rf-dotfiles-283`

## Qué se hizo
- PM leyó el spec `robert-flo/HR-CLAVIS#283` y los sub-issues `#285` y `#287`, escribió `plan.md` y despachó a WK.
- WK completó y mergeó `#285` a `specs/283-bash-profile-y-fish-niri-nyxuri` mediante PR #194 (`dd095ef`).
- WK inició `#287` en `/z-home-repos/repos/rf-dotfiles/issue/287-fish-prefix-niri-nyxuri` (7 archivos modificados en progreso) y se detuvo al alcanzar límite de cuota a las 00:06.
- Cuota restablecida; PM retoma el trabajo enviando continuación a WK sobre el worktree existente de `#287`.

## Qué falta
- WK termina `#287` (pruebas, `make verify`, `chezmoi diff`, `/code-review`, sub-PR y merge a `specs/283-bash-profile-y-fish-niri-nyxuri`).
- WK abre el PR final de `specs/283-bash-profile-y-fish-niri-nyxuri` → `master` en `robert-flo/rf-dotfiles` (body con `/pr`) y escribe `/z-home-repos/HR-CLAVIS/.trio/rf-dotfiles-283/wk.md`.
- RV revisa el PR final y publica `APRUEBO <sha>` o `BLOQUEO`.
- PM evalúa `## Merge Danger`, mergea o marca `needs-roberto`, limpia worktree/rama local y cierra el workspace del trío.

## Siguiente paso
- Retomar `wk-dotfiles-283` sobre el worktree de `#287` y esperar pasivamente hasta recibir `wk.md`.
