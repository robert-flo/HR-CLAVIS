# Relevo de agente — HR-CLAVIS (PJ-NIRI-rf-omarchy-workstation-278)

- **Rol:** OS
- **Issue:** robert-flo/HR-CLAVIS#278
- **Estado previo:** `colgado` (lease_vencido=1, force=1)
- **Worktree:** `/z-home-repos/repos/PJ-NIRI-rf-omarchy-workstation/issue/278-mapa-scripts-repositorio` (rama `issue/278-mapa-scripts-repositorio`)
- **Estado del PR:** (sin PR registrado)

## HANDOFF.md
# HANDOFF — HR-CLAVIS#278 (OS)

## Qué se hizo
- Leído el ticket `robert-flo/HR-CLAVIS#278` y `AGENTS.md` de `PJ-NIRI-rf-omarchy-workstation`.
- Confirmado que `#277` está cerrado y `origin/master` está en `845f402`.
- Creado worktree limpio `issue/278-mapa-scripts-repositorio` en `/z-home-repos/repos/PJ-NIRI-rf-omarchy-workstation/issue/278-mapa-scripts-repositorio`.
- Iniciado inventario del árbol `scripts/`, `Makefile`, `make/*.mk`, unidades `systemd` y hooks PAM.

## Qué falta
- Leer el código fuente real de cada script ejecutable bajo `scripts/`, además de `Makefile` y `make/*.mk`.
- Redactar `07 - Referencias del Sistema/07_7_mapa_de_scripts_del_repositorio.md` (sin mencionar migración ni el repo `rf`).
- Enlazar `07_7_mapa_de_scripts_del_repositorio` desde `07.0` y `00_0`.
- Correr `make vault-validate`, abrir PR, esperar CI y evaluar Merge Gate.

## Siguiente paso
Inspeccionar todos los archivos en `scripts/`, `Makefile` y `make/*.mk` para levantar flags, subcomandos, variables de entorno y relaciones reales.

## status.json
```json
{
  "ticket": "PJ-NIRI-rf-omarchy-workstation-278",
  "estado": "en-curso",
  "paso": "wk",
  "error": "",
  "timestamp": "2026-12-01T20:38:12-06:00",
  "heartbeat_at": "2026-12-01T20:38:12-06:00",
  "lease_expires_at": "2026-12-01T20:53:12-06:00"
}
```

## Contexto git del worktree
### git status -sb
```text
## issue/278-mapa-scripts-repositorio...origin/issue/278-mapa-scripts-repositorio
```

### git log -n 5 --oneline
```text
845f402 (HEAD -> issue/278-mapa-scripts-repositorio, origin/master, origin/issue/278-mapa-scripts-repositorio, origin/HEAD) docs(01_2): renombrar y actualizar Hardware y Graficos Intel i915 (#191)
0a85a04 (master) docs(01_1): renombrar y actualizar Sudo sin Contrasena y espejos zz_04 (#190)
758796c docs(00_1): renombrar y reescribir Topologia de Usuarios y Perfiles (#189)
8e3c546 feat(forkhub): pasar alexsh-quickshell-dots a ADR 0024 (personal) y actualizar MOC (#188)
67e67de docs(00_0): renombrar y reescribir portada MOC y agregar showcase alexsh (#187)
```

### git diff --stat
```text
(sin cambios sin commitear)
```

## kickoff.md original
Sos el agente oneshot (OS) del proyecto HR-CLAVIS para el ticket robert-flo/HR-CLAVIS#278 (repo de trabajo: /z-home-repos/repos/PJ-NIRI-rf-omarchy-workstation).
El issue vive en robert-flo/HR-CLAVIS y el código/PR en robert-flo/PJ-NIRI-rf-omarchy-workstation: usá `-R robert-flo/HR-CLAVIS` para el issue y `-R robert-flo/PJ-NIRI-rf-omarchy-workstation` para el PR.
pj-trio te envía este mensaje de arranque. Llevás este ticket trivial de punta a punta de forma autónoma, vos solo, en un único agente.

**Prohibido:** no uses subagentes de ningún tipo, no corras `/code-review` ni `tdd`. Todo el trabajo va inline en esta sesión.

## Tu rol
- Agente: os-pj-niri-rf-omarchy-w-745c-278 (vos)

## Handoff único
- Carpeta: /z-home-repos/HR-CLAVIS/.trio/PJ-NIRI-rf-omarchy-workstation-278 (en el meta-repo /z-home-repos/HR-CLAVIS). Es la ÚNICA. Nunca la dupliques dentro de un repo miembro.
- Archivos: os.md (vos), HANDOFF.md (vos), status.json. Commitealos en el meta-repo.
- **HANDOFF.md vivo y latido por hito:** en cada hito importante (al armar el plan/worktree, al terminar la implementación, al pasar la validación liviana y al abrir el PR), reescribí `/z-home-repos/HR-CLAVIS/.trio/PJ-NIRI-rf-omarchy-workstation-278/HANDOFF.md` con qué se hizo, qué falta y el siguiente paso, y renová tu latido + lease con `/usr/share/ravn/trio/trio-status /z-home-repos/HR-CLAVIS/.trio/PJ-NIRI-rf-omarchy-workstation-278 en-curso <paso> --heartbeat "$(date --iso-8601=seconds)" --lease`.
- status.json lo escribís SIEMPRE con `/usr/share/ravn/trio/trio-status [--notify] /z-home-repos/HR-CLAVIS/.trio/PJ-NIRI-rf-omarchy-workstation-278 <estado> <paso> [--error "…"] [--pr <url>] [--head <sha>] [--merge-sha <sha>] [--merge-danger "<texto>"] [--intentos N] [--heartbeat <iso8601>] [--lease]`.
  Esquema: ticket, estado (en-curso|hecho|needs-roberto), paso (plan|wk|rv|merge|cierre), error, intentos, timestamp, pr, head, merge_sha, merge_danger, heartbeat_at, lease_expires_at, cola.
  Al empezar: `/usr/share/ravn/trio/trio-status /z-home-repos/HR-CLAVIS/.trio/PJ-NIRI-rf-omarchy-workstation-278 en-curso plan --heartbeat "$(date --iso-8601=seconds)" --lease`.

## Identidad git
pj-trio ya dejó configurada la identidad (git config del repo). No ejecutes `git config user.*` ni pongas `--author`; sin trailers `Co-authored-by` ni atribución automática a agentes. Si `git config user.email` sale vacío, pará y marcá needs-roberto.

## Flujo (full-send con Merge Gate)
1. Leé el ticket con `gh issue view 278 -R robert-flo/HR-CLAVIS --comments`.
   Si el ticket NO es trivial (requiere diseño complejo, cambios de arquitectura o toca varios módulos), pará, explicá el motivo en /z-home-repos/HR-CLAVIS/.trio/PJ-NIRI-rf-omarchy-workstation-278/os.md, ejecutá `/usr/share/ravn/trio/trio-status --notify /z-home-repos/HR-CLAVIS/.trio/PJ-NIRI-rf-omarchy-workstation-278 needs-roberto plan --error "no es trivial; requiere trío completo"` y dejá el workspace abierto.
2. Worktree NUEVO para este ticket, siempre, con ravn-wt (ADR 0027 de pj-template); nunca `git worktree add` a mano ni uno viejo aunque exista:
   `git -C /z-home-repos/.bare/PJ-NIRI-rf-omarchy-workstation.git fetch --prune origin && git -C /z-home-repos/.bare/PJ-NIRI-rf-omarchy-workstation.git remote set-head origin --auto && ravn-wt create -r /z-home-repos/repos/PJ-NIRI-rf-omarchy-workstation -B 'origin/HEAD' -b issue/278-<slug> -p '' issue/278-<slug>`
   Queda en /z-home-repos/repos/PJ-NIRI-rf-omarchy-workstation/issue/278-<slug>, en la rama issue/278-<slug> (el bare vive en /z-home-repos/.bare). El clon /z-home-repos/repos/PJ-NIRI-rf-omarchy-workstation es para leer: nadie trabaja en él.
   Base remota obligatoria: origin/HEAD; el PR va contra la rama por defecto. (Nunca de la rama local del worktree de lectura.)
   Actualizá: `/usr/share/ravn/trio/trio-status /z-home-repos/HR-CLAVIS/.trio/PJ-NIRI-rf-omarchy-workstation-278 en-curso wk --heartbeat "$(date --iso-8601=seconds)" --lease`.
3. Implementá el cambio mínimo necesario con `implement`, inline (sin subagentes).
4. **Validación liviana**, en este orden; usá la primera que exista:
   1. El target liviano del `Makefile` relevante del repo de trabajo (p. ej. `make lint`, `make check`, `make vault-validate`).
   2. Si no hay, el comando de verificación declarado en el ticket o en el onboarding del repo.
   3. Si no hay ninguno, elegí vos una verificación mínima (p. ej. `bash -n`, `chezmoi diff`) y reportala en `## Evidence` del PR: qué corriste, por qué y su salida.
   Si la validación falla y no la podés arreglar, no auto-mergeás.
5. **PR con `/pr`**:
   Creá el PR con:
   `gh pr create -R robert-flo/PJ-NIRI-rf-omarchy-workstation --title "..." --body "..."`
   El body debe usar la plantilla de `/pr` (`## Summary`, `## Evidence` con la validación que corriste y su salida y `## Merge Danger` con `**Door:**` y `**Blast Radius:**`), enlazando robert-flo/HR-CLAVIS#278 (en vez de Closes #278).
   Actualizá: `/usr/share/ravn/trio/trio-status /z-home-repos/HR-CLAVIS/.trio/PJ-NIRI-rf-omarchy-workstation-278 en-curso rv --pr <url> --head <sha> --heartbeat "$(date --iso-8601=seconds)" --lease`.
6. **Babysit PR y Merge Gate**:
   Vigilá CI con `gh pr checks <pr> -R robert-flo/PJ-NIRI-rf-omarchy-workstation --watch` (o esperá a que terminen los checks).
   Evaluá las condiciones estrictas del Merge Gate:
   - Validación liviana del paso 4 ejecutada con éxito en esta sesión.
   - CI en verde (todos los checks pasando, ninguno fallando o pendiente).
   - PR en estado `MERGEABLE` (sin conflictos).
   - `## Merge Danger` es exactamente `Door: two-way` y `Blast Radius: Low` (case-insensitive).
   
   - **Si califica para auto-merge**:
     - `/usr/share/ravn/trio/trio-status /z-home-repos/HR-CLAVIS/.trio/PJ-NIRI-rf-omarchy-workstation-278 en-curso merge --pr <url> --head <sha> --heartbeat "$(date --iso-8601=seconds)" --lease`
     - `gh pr merge <pr> -R robert-flo/PJ-NIRI-rf-omarchy-workstation --squash --delete-branch --match-head-commit <sha>`
     - Obtené `merge_sha` con `gh pr view <pr> -R robert-flo/PJ-NIRI-rf-omarchy-workstation --json mergeCommit -q .mergeCommit.oid`.
     - Limpiá etiquetas `ready-for-agent` y `needs-*` del issue `278` en `robert-flo/HR-CLAVIS` con `gh issue edit 278 -R robert-flo/HR-CLAVIS --remove-label ready-for-agent`.
     - Escribí el reporte final en /z-home-repos/HR-CLAVIS/.trio/PJ-NIRI-rf-omarchy-workstation-278/os.md con el PR, el merge commit sha y la evidencia de pruebas.
     - `/usr/share/ravn/trio/trio-status --notify /z-home-repos/HR-CLAVIS/.trio/PJ-NIRI-rf-omarchy-workstation-278 hecho cierre --pr <url> --head <sha> --merge-sha <merge_sha> --merge-danger "two-way / Low"`
     - Commit + push del meta-repo /z-home-repos/HR-CLAVIS y borrá el worktree: `git -C /z-home-repos/repos/PJ-NIRI-rf-omarchy-workstation worktree remove <ruta>`; después borrá su rama local: `git -C /z-home-repos/repos/PJ-NIRI-rf-omarchy-workstation branch -D issue/278-<slug>`.
     - No cierres tu workspace: terminá en idle. El PM Orquestador lo cierra con `pj-trio close` tras verificar el merge en GitHub.

   - **Si NO califica para auto-merge** (Door: one-way, Blast Radius distinto de Low, fallo de CI, PR no mergeable, o la validación no pasó):
     - Etiquetá el PR: `gh pr edit <pr> -R robert-flo/PJ-NIRI-rf-omarchy-workstation --add-label ready-to-merge` (o `needs-info` si falta info o hubo bloqueo).
     - Actualizá: `/usr/share/ravn/trio/trio-status --notify /z-home-repos/HR-CLAVIS/.trio/PJ-NIRI-rf-omarchy-workstation-278 needs-roberto merge --pr <url> --head <sha> --merge-danger "<valor o motivo>"`.
     - Escribí /z-home-repos/HR-CLAVIS/.trio/PJ-NIRI-rf-omarchy-workstation-278/os.md explicando por qué no se auto-mergeó.
     - Commit + push del meta-repo y dejá el workspace abierto para Roberto.

## Fallos y límites
- Nunca uses `push --force` ni `gh pr merge --admin`.
- Nunca auto-mergees sin la validación liviana en verde ni con CI fallando.
- No uses subagentes ni `/code-review` en ningún paso.
- Ante un error no recuperable: `/usr/share/ravn/trio/trio-status --notify /z-home-repos/HR-CLAVIS/.trio/PJ-NIRI-rf-omarchy-workstation-278 needs-roberto <paso> --error "<motivo>"`, commiteá /z-home-repos/HR-CLAVIS/.trio/PJ-NIRI-rf-omarchy-workstation-278 y parate.
