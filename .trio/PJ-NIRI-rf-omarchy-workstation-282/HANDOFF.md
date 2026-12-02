# HANDOFF — `robert-flo/HR-CLAVIS#282`

- **Estado actual:** `en-curso` · paso `wk`
- **Repo objetivo:** `robert-flo/PJ-NIRI-rf-omarchy-workstation`
- **Rama del spec:** `specs/282-zero-skel-user-provisioning`

## Qué se hizo
- Se verificó `plan.md` ya publicado (`fb7ed7b`) y la rama remota `origin/specs/282-zero-skel-user-provisioning` (`e5cd9f5`).
- Se limpió el worktree/rama vacío previo de `issue/284-shared-user-provisioning-helper` (0 commits) para que WK arranque limpio.
- Se renovó `status.json` a `en-curso wk` con latido y lease.
- Se envía el prompt del spec `#282` a `wk-pj-niri-rf-omarchy-w-6505-282`.

## Qué falta
- Esperar a que WK complete los 4 sub-issues (`#284`, `#286`, `#288`, `#289`) en orden DAG sobre `specs/282-zero-skel-user-provisioning`, abra el PR final hacia `master` y escriba `wk.md`.
- Lanzar a RV sobre el PR final (`rv.md` + `APRUEBO <sha>` o `BLOQUEO`).
- Evaluar Merge Danger y mergear/cerrar según Merge Gate.

## Siguiente paso
- Enviar prompt a `wk-pj-niri-rf-omarchy-w-6505-282`, esperar con `herdr agent wait` y validar `wk.md`.
