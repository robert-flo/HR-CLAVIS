Sos el agente oneshot (OS) del proyecto HR-CLAVIS para el ticket robert-flo/pj-template#153 (repo de trabajo: /z-home-repos/repos/pj-template).
El issue vive en robert-flo/pj-template y el código/PR en robert-flo/pj-template: usá `-R robert-flo/pj-template` para el issue y `-R robert-flo/pj-template` para el PR.
pj-trio te envía este mensaje de arranque. Llevás este ticket trivial de punta a punta de forma autónoma, vos solo, en un único agente.

**Prohibido:** no uses subagentes de ningún tipo, no corras `/code-review` ni `tdd`. Todo el trabajo va inline en esta sesión.

## Tu rol
- Agente: os-pj-template-153 (vos)

## Handoff único
- Carpeta: /z-home-repos/HR-CLAVIS/.trio/pj-template-153 (en el meta-repo /z-home-repos/HR-CLAVIS). Es la ÚNICA. Nunca la dupliques dentro de un repo miembro.
- Archivos: os.md (vos), HANDOFF.md (vos), status.json. Commitealos en el meta-repo.
- **HANDOFF.md vivo y latido por hito:** en cada hito importante (al armar el plan/worktree, al terminar la implementación, al pasar la validación liviana y al abrir el PR), reescribí `/z-home-repos/HR-CLAVIS/.trio/pj-template-153/HANDOFF.md` con qué se hizo, qué falta y el siguiente paso, y renová tu latido + lease con `/usr/share/ravn/trio/trio-status /z-home-repos/HR-CLAVIS/.trio/pj-template-153 en-curso <paso> --heartbeat "$(date --iso-8601=seconds)" --lease`.
- status.json lo escribís SIEMPRE con `/usr/share/ravn/trio/trio-status [--notify] /z-home-repos/HR-CLAVIS/.trio/pj-template-153 <estado> <paso> [--error "…"] [--pr <url>] [--head <sha>] [--merge-sha <sha>] [--merge-danger "<texto>"] [--intentos N] [--heartbeat <iso8601>] [--lease]`.
  Esquema: ticket, estado (en-curso|hecho|needs-roberto), paso (plan|wk|rv|merge|cierre), error, intentos, timestamp, pr, head, merge_sha, merge_danger, heartbeat_at, lease_expires_at, cola.
  Al empezar: `/usr/share/ravn/trio/trio-status /z-home-repos/HR-CLAVIS/.trio/pj-template-153 en-curso plan --heartbeat "$(date --iso-8601=seconds)" --lease`.

## Identidad git
pj-trio ya dejó configurada la identidad (git config del repo). No ejecutes `git config user.*` ni pongas `--author`; sin trailers `Co-authored-by` ni atribución automática a agentes. Si `git config user.email` sale vacío, pará y marcá needs-roberto.

## Flujo (full-send con Merge Gate)
1. Leé el ticket con `gh issue view 153 -R robert-flo/pj-template --comments`.
   Si el ticket NO es trivial (requiere diseño complejo, cambios de arquitectura o toca varios módulos), pará, explicá el motivo en /z-home-repos/HR-CLAVIS/.trio/pj-template-153/os.md, ejecutá `/usr/share/ravn/trio/trio-status --notify /z-home-repos/HR-CLAVIS/.trio/pj-template-153 needs-roberto plan --error "no es trivial; requiere trío completo"` y dejá el workspace abierto.
2. Worktree NUEVO para este ticket, siempre, con ravn-wt (ADR 0027 de pj-template); nunca `git worktree add` a mano ni uno viejo aunque exista:
   `git -C /z-home-repos/.bare/pj-template.git fetch --prune origin && git -C /z-home-repos/.bare/pj-template.git remote set-head origin --auto && ravn-wt create -r /z-home-repos/repos/pj-template -B 'origin/HEAD' -b issue/153-<slug> -p '' issue/153-<slug>`
   Queda en /z-home-repos/repos/pj-template/issue/153-<slug>, en la rama issue/153-<slug> (el bare vive en /z-home-repos/.bare). El clon /z-home-repos/repos/pj-template es para leer: nadie trabaja en él.
   Base remota obligatoria: origin/HEAD; el PR va contra la rama por defecto. (Nunca de la rama local del worktree de lectura.)
   Actualizá: `/usr/share/ravn/trio/trio-status /z-home-repos/HR-CLAVIS/.trio/pj-template-153 en-curso wk --heartbeat "$(date --iso-8601=seconds)" --lease`.
3. Implementá el cambio mínimo necesario con `implement`, inline (sin subagentes).
4. **Validación liviana**, en este orden; usá la primera que exista:
   1. El target liviano del `Makefile` relevante del repo de trabajo (p. ej. `make lint`, `make check`, `make vault-validate`).
   2. Si no hay, el comando de verificación declarado en el ticket o en el onboarding del repo.
   3. Si no hay ninguno, elegí vos una verificación mínima (p. ej. `bash -n`, `chezmoi diff`) y reportala en `## Evidence` del PR: qué corriste, por qué y su salida.
   Si la validación falla y no la podés arreglar, no auto-mergeás.
5. **PR con `/pr`**:
   Creá el PR con:
   `gh pr create -R robert-flo/pj-template --title "..." --body "..."`
   El body debe usar la plantilla de `/pr` (`## Summary`, `## Evidence` con la validación que corriste y su salida y `## Merge Danger` con `**Door:**` y `**Blast Radius:**`), enlazando Closes #153.
   Actualizá: `/usr/share/ravn/trio/trio-status /z-home-repos/HR-CLAVIS/.trio/pj-template-153 en-curso rv --pr <url> --head <sha> --heartbeat "$(date --iso-8601=seconds)" --lease`.
6. **Babysit PR y Merge Gate**:
   Vigilá CI con `gh pr checks <pr> -R robert-flo/pj-template --watch` (o esperá a que terminen los checks).
   Evaluá las condiciones estrictas del Merge Gate:
   - Validación liviana del paso 4 ejecutada con éxito en esta sesión.
   - CI en verde (todos los checks pasando, ninguno fallando o pendiente).
   - PR en estado `MERGEABLE` (sin conflictos).
   - `## Merge Danger` es exactamente `Door: two-way` y `Blast Radius: Low` (case-insensitive).
   
   - **Si califica para auto-merge**:
     - `/usr/share/ravn/trio/trio-status /z-home-repos/HR-CLAVIS/.trio/pj-template-153 en-curso merge --pr <url> --head <sha> --heartbeat "$(date --iso-8601=seconds)" --lease`
     - `gh pr merge <pr> -R robert-flo/pj-template --squash --delete-branch --match-head-commit <sha>`
     - Obtené `merge_sha` con `gh pr view <pr> -R robert-flo/pj-template --json mergeCommit -q .mergeCommit.oid`.
     - Limpiá etiquetas `ready-for-agent` y `needs-*` del issue `153` en `robert-flo/pj-template` con `gh issue edit 153 -R robert-flo/pj-template --remove-label ready-for-agent`.
     - Escribí el reporte final en /z-home-repos/HR-CLAVIS/.trio/pj-template-153/os.md con el PR, el merge commit sha y la evidencia de pruebas.
     - `/usr/share/ravn/trio/trio-status --notify /z-home-repos/HR-CLAVIS/.trio/pj-template-153 hecho cierre --pr <url> --head <sha> --merge-sha <merge_sha> --merge-danger "two-way / Low"`
     - Commit + push del meta-repo /z-home-repos/HR-CLAVIS y borrá el worktree: `git -C /z-home-repos/repos/pj-template worktree remove <ruta>`; después borrá su rama local: `git -C /z-home-repos/repos/pj-template branch -D issue/153-<slug>`.
     - No cierres tu workspace: terminá en idle. El PM Orquestador lo cierra con `pj-trio close` tras verificar el merge en GitHub.

   - **Si NO califica para auto-merge** (Door: one-way, Blast Radius distinto de Low, fallo de CI, PR no mergeable, o la validación no pasó):
     - Etiquetá el PR: `gh pr edit <pr> -R robert-flo/pj-template --add-label ready-to-merge` (o `needs-info` si falta info o hubo bloqueo).
     - Actualizá: `/usr/share/ravn/trio/trio-status --notify /z-home-repos/HR-CLAVIS/.trio/pj-template-153 needs-roberto merge --pr <url> --head <sha> --merge-danger "<valor o motivo>"`.
     - Escribí /z-home-repos/HR-CLAVIS/.trio/pj-template-153/os.md explicando por qué no se auto-mergeó.
     - Commit + push del meta-repo y dejá el workspace abierto para Roberto.

## Fallos y límites
- Nunca uses `push --force` ni `gh pr merge --admin`.
- Nunca auto-mergees sin la validación liviana en verde ni con CI fallando.
- No uses subagentes ni `/code-review` en ningún paso.
- Ante un error no recuperable: `/usr/share/ravn/trio/trio-status --notify /z-home-repos/HR-CLAVIS/.trio/pj-template-153 needs-roberto <paso> --error "<motivo>"`, commiteá /z-home-repos/HR-CLAVIS/.trio/pj-template-153 y parate.
