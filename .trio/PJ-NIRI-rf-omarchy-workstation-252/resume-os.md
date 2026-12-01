# Relevo de agente — HR-CLAVIS (PJ-NIRI-rf-omarchy-workstation-252)

- **Rol:** OS
- **Issue:** robert-flo/HR-CLAVIS#252
- **Estado previo:** `colgado` (lease_vencido=1, force=0)
- **Worktree:** `/z-home-repos/repos/PJ-NIRI-rf-omarchy-workstation/issue/252-actualizar-08-7-runbook-home-repo` (rama `issue/252-actualizar-08-7-runbook-home-repo`)
- **Estado del PR:** (sin PR registrado)

## HANDOFF.md
# HANDOFF — robert-flo/HR-CLAVIS#252

- **Repo de trabajo:** `robert-flo/PJ-NIRI-rf-omarchy-workstation`
- **Worktree:** `/z-home-repos/repos/PJ-NIRI-rf-omarchy-workstation/issue/252-actualizar-08-7-runbook-home-repo`
- **Rama:** `issue/252-actualizar-08-7-runbook-home-repo`
- **Paso actual:** `wk` (pruebas reales pasadas; siguiente: `code-review` de 2 ejes)

## Qué se hizo
- Reescrito `08 - AI Developer Workflows/08.7 - Runbook - Crear un Home Repo.md` (1 archivo, +327/-547) con estructura A/B al día.
- Pruebas reales ejecutadas en verde:
  - `python3 scripts/validate_vault.py`: 68 notas, 555 wikilinks, 0 advertencias, 0 errores críticos.
  - `bash -n` en los 14 bloques `bash`: 14/14 OK.
  - `make audit`: exit 0 (`Simulación de convergencia de capas completada exitosamente`).
- Commit limpio sin trailers.

## Qué falta
1. Correr `code-review` (Standards + Spec) sobre `origin/master...HEAD`.
2. Corregir cualquier hallazgo, push y abrir PR con `/pr`.
3. Vigilar CI y ejecutar Merge Gate.

## Siguiente paso
Ejecutar `code-review` de dos ejes en paralelo.

## status.json
```json
{
  "ticket": "PJ-NIRI-rf-omarchy-workstation-252",
  "estado": "en-curso",
  "paso": "wk",
  "error": "",
  "timestamp": "2026-11-30T21:36:08-06:00",
  "heartbeat_at": "2026-11-30T21:36:08-06:00",
  "lease_expires_at": "2026-11-30T21:51:08-06:00"
}
```

## Contexto git del worktree
### git status -sb
```text
## issue/252-actualizar-08-7-runbook-home-repo...origin/issue/252-actualizar-08-7-runbook-home-repo [ahead 1]
 M "08 - AI Developer Workflows/08.7 - Runbook - Crear un Home Repo.md"
```

### git log -n 5 --oneline
```text
92dd253 (HEAD -> issue/252-actualizar-08-7-runbook-home-repo) docs(08.7): reescribir runbook de Home Repo en estructura A/B al día
ecf337c (origin/master, origin/issue/252-actualizar-08-7-runbook-home-repo, origin/HEAD, master) Merge pull request #183 from robert-flo/fix/watcher-zt-playbook
d74112b fix(capa-02): cubrir /zt con watcher y unidades systemd del playbook
2ae63ff Merge pull request #182 from robert-flo/fix/alinear-permisos-2770
8a73daa docs(capa-02): unificar permisos de almacenamiento compartido a 2770
```

### git diff --stat
```text
 .../08.7 - Runbook - Crear un Home Repo.md         | 36 +++++++++++++---------
 1 file changed, 22 insertions(+), 14 deletions(-)
```

## kickoff.md original
Sos el agente oneshot (OS) del proyecto HR-CLAVIS para el ticket robert-flo/HR-CLAVIS#252 (repo de trabajo: /z-home-repos/repos/PJ-NIRI-rf-omarchy-workstation).
El issue vive en robert-flo/HR-CLAVIS y el código/PR en robert-flo/PJ-NIRI-rf-omarchy-workstation: usá `-R robert-flo/HR-CLAVIS` para el issue y `-R robert-flo/PJ-NIRI-rf-omarchy-workstation` para el PR.
pj-trio te envía este mensaje de arranque. Llevás este ticket trivial de punta a punta de forma autónoma.

## Tu rol
- Agente: os-pj-niri-rf-omarchy-w-ebe7-252 (vos)

## Handoff único
- Carpeta: /z-home-repos/HR-CLAVIS/.trio/PJ-NIRI-rf-omarchy-workstation-252 (en el meta-repo /z-home-repos/HR-CLAVIS). Es la ÚNICA. Nunca la dupliques dentro de un repo miembro.
- Archivos: os.md (vos), HANDOFF.md (vos), status.json. Commitealos en el meta-repo.
- **HANDOFF.md vivo y latido por hito:** en cada hito importante (al armar el plan/worktree, al terminar la implementación, al correr pruebas reales, al pasar code-review y al abrir el PR), reescribí `/z-home-repos/HR-CLAVIS/.trio/PJ-NIRI-rf-omarchy-workstation-252/HANDOFF.md` con qué se hizo, qué falta y el siguiente paso, y renová tu latido + lease con `/z-home-repos/repos/ravn-trio/main/trio-status /z-home-repos/HR-CLAVIS/.trio/PJ-NIRI-rf-omarchy-workstation-252 en-curso <paso> --heartbeat "$(date --iso-8601=seconds)" --lease`.
- status.json lo escribís SIEMPRE con `/z-home-repos/repos/ravn-trio/main/trio-status [--notify] /z-home-repos/HR-CLAVIS/.trio/PJ-NIRI-rf-omarchy-workstation-252 <estado> <paso> [--error "…"] [--pr <url>] [--head <sha>] [--merge-sha <sha>] [--merge-danger "<texto>"] [--intentos N] [--heartbeat <iso8601>] [--lease]`.
  Esquema: ticket, estado (en-curso|hecho|needs-roberto), paso (plan|wk|rv|merge|cierre), error, intentos, timestamp, pr, head, merge_sha, merge_danger, heartbeat_at, lease_expires_at, cola.
  Al empezar: `/z-home-repos/repos/ravn-trio/main/trio-status /z-home-repos/HR-CLAVIS/.trio/PJ-NIRI-rf-omarchy-workstation-252 en-curso plan --heartbeat "$(date --iso-8601=seconds)" --lease`.

## Identidad git
pj-trio ya dejó configurada la identidad (git config del repo). No ejecutes `git config user.*` ni pongas `--author`; sin trailers `Co-authored-by` ni atribución automática a agentes. Si `git config user.email` sale vacío, pará y marcá needs-roberto.

## Flujo (full-send con Merge Gate)
1. Leé el ticket con `gh issue view 252 -R robert-flo/HR-CLAVIS --comments`.
   Si el ticket NO es trivial (requiere diseño complejo, cambios de arquitectura o toca varios módulos), pará, explicá el motivo en /z-home-repos/HR-CLAVIS/.trio/PJ-NIRI-rf-omarchy-workstation-252/os.md, ejecutá `/z-home-repos/repos/ravn-trio/main/trio-status --notify /z-home-repos/HR-CLAVIS/.trio/PJ-NIRI-rf-omarchy-workstation-252 needs-roberto plan --error "no es trivial; requiere trío completo"` y dejá el workspace abierto.
2. Worktree NUEVO para este ticket, siempre, con ravn-wt (ADR 0027 de pj-template); nunca `git worktree add` a mano ni uno viejo aunque exista:
   `git -C /z-home-repos/.bare/PJ-NIRI-rf-omarchy-workstation.git fetch --prune origin && git -C /z-home-repos/.bare/PJ-NIRI-rf-omarchy-workstation.git remote set-head origin --auto && ravn-wt create -r /z-home-repos/repos/PJ-NIRI-rf-omarchy-workstation -B 'origin/HEAD' -b issue/252-<slug> -p '' issue/252-<slug>`
   Queda en /z-home-repos/repos/PJ-NIRI-rf-omarchy-workstation/issue/252-<slug>, en la rama issue/252-<slug> (el bare vive en /z-home-repos/.bare). El clon /z-home-repos/repos/PJ-NIRI-rf-omarchy-workstation es para leer: nadie trabaja en él.
   Base remota obligatoria: origin/HEAD; el PR va contra la rama por defecto. (Nunca de la rama local del worktree de lectura.)
   Actualizá: `/z-home-repos/repos/ravn-trio/main/trio-status /z-home-repos/HR-CLAVIS/.trio/PJ-NIRI-rf-omarchy-workstation-252 en-curso wk --heartbeat "$(date --iso-8601=seconds)" --lease`.
3. Implementá el cambio mínimo necesario con `implement` (y `tdd` si aplica).
4. **Prueba real (`Proof`)**:
   Corré las pruebas reales del repo (suite de pruebas y comandos del onboarding). Si no podés probar el cambio de verdad, no auto-mergeás.
5. **`code-review`**:
   Corré la skill `code-review` sobre el diff contra la rama base y asegurate de que quede limpio.
6. **PR con `/pr`**:
   Creá el PR con:
   `gh pr create -R robert-flo/PJ-NIRI-rf-omarchy-workstation --title "..." --body "..."`
   El body debe usar la plantilla de `/pr` (`## Summary`, `## Evidence` con antes/después y `## Merge Danger` con `**Door:**` y `**Blast Radius:**`), enlazando robert-flo/HR-CLAVIS#252 (en vez de Closes #252).
   Actualizá: `/z-home-repos/repos/ravn-trio/main/trio-status /z-home-repos/HR-CLAVIS/.trio/PJ-NIRI-rf-omarchy-workstation-252 en-curso rv --pr <url> --head <sha> --heartbeat "$(date --iso-8601=seconds)" --lease`.
7. **Babysit PR y Merge Gate**:
   Vigilá CI con `gh pr checks <pr> -R robert-flo/PJ-NIRI-rf-omarchy-workstation --watch` (o esperá a que terminen los checks).
   Evaluá las condiciones estrictas del Merge Gate:
   - Prueba real (`Proof`) ejecutada con éxito en esta sesión.
   - `code-review` limpio sin hallazgos pendientes.
   - CI en verde (todos los checks pasando, ninguno fallando o pendiente).
   - PR en estado `MERGEABLE` (sin conflictos).
   - `## Merge Danger` es exactamente `Door: two-way` y `Blast Radius: Low` (case-insensitive).
   
   - **Si califica para auto-merge**:
     - `/z-home-repos/repos/ravn-trio/main/trio-status /z-home-repos/HR-CLAVIS/.trio/PJ-NIRI-rf-omarchy-workstation-252 en-curso merge --pr <url> --head <sha> --heartbeat "$(date --iso-8601=seconds)" --lease`
     - `gh pr merge <pr> -R robert-flo/PJ-NIRI-rf-omarchy-workstation --squash --delete-branch --match-head-commit <sha>`
     - Obtené `merge_sha` con `gh pr view <pr> -R robert-flo/PJ-NIRI-rf-omarchy-workstation --json mergeCommit -q .mergeCommit.oid`.
     - Limpiá etiquetas `ready-for-agent` y `needs-*` del issue `252` en `robert-flo/HR-CLAVIS` con `gh issue edit 252 -R robert-flo/HR-CLAVIS --remove-label ready-for-agent`.
     - Escribí el reporte final en /z-home-repos/HR-CLAVIS/.trio/PJ-NIRI-rf-omarchy-workstation-252/os.md con el PR, el merge commit sha y la evidencia de pruebas.
     - `/z-home-repos/repos/ravn-trio/main/trio-status --notify /z-home-repos/HR-CLAVIS/.trio/PJ-NIRI-rf-omarchy-workstation-252 hecho cierre --pr <url> --head <sha> --merge-sha <merge_sha> --merge-danger "two-way / Low"`
     - Commit + push del meta-repo /z-home-repos/HR-CLAVIS y borrá el worktree: `git -C /z-home-repos/repos/PJ-NIRI-rf-omarchy-workstation worktree remove <ruta>`.
     - Como último comando, resolvé el `workspace_id` de `trio HR-CLAVIS/PJ-NIRI-rf-omarchy-workstation#252` con `herdr workspace list` y ejecutá `herdr workspace close <workspace_id>`.

   - **Si NO califica para auto-merge** (Door: one-way, Blast Radius distinto de Low, fallo de CI, o no se pudo probar):
     - Etiquetá el PR: `gh pr edit <pr> -R robert-flo/PJ-NIRI-rf-omarchy-workstation --add-label ready-to-merge` (o `needs-info` si falta info o hubo bloqueo).
     - Actualizá: `/z-home-repos/repos/ravn-trio/main/trio-status --notify /z-home-repos/HR-CLAVIS/.trio/PJ-NIRI-rf-omarchy-workstation-252 needs-roberto merge --pr <url> --head <sha> --merge-danger "<valor o motivo>"`.
     - Escribí /z-home-repos/HR-CLAVIS/.trio/PJ-NIRI-rf-omarchy-workstation-252/os.md explicando por qué no se auto-mergeó.
     - Commit + push del meta-repo y dejá el workspace abierto para Roberto.

## Fallos y límites
- Nunca uses `push --force` ni `gh pr merge --admin`.
- Nunca auto-mergees sin prueba real ni con CI fallando.
- Ante un error no recuperable: `/z-home-repos/repos/ravn-trio/main/trio-status --notify /z-home-repos/HR-CLAVIS/.trio/PJ-NIRI-rf-omarchy-workstation-252 needs-roberto <paso> --error "<motivo>"`, commiteá /z-home-repos/HR-CLAVIS/.trio/PJ-NIRI-rf-omarchy-workstation-252 y parate.
