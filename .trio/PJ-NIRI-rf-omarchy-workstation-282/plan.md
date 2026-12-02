# Plan del Spec — `robert-flo/HR-CLAVIS#282`

- **Spec padre:** `robert-flo/HR-CLAVIS#282` — *PJ-NIRI-rf-omarchy-workstation: provisión de usuarios sin /etc/skel y regeneración segura preservando UID*
- **Repo objetivo:** `robert-flo/PJ-NIRI-rf-omarchy-workstation`
- **Rama base (por defecto):** `master`
- **Rama del spec:** `specs/282-zero-skel-user-provisioning` (ya creada en `origin` desde `origin/master` `e5cd9f5`)
- **Spec hermano enlazado:** `robert-flo/HR-CLAVIS#283` (`rf-dotfiles`), relacionado con `#32`.
- **Carpeta de handoff única:** `/z-home-repos/HR-CLAVIS/.trio/PJ-NIRI-rf-omarchy-workstation-282`

## Invariantes del repo y del spec

- Todo script nuevo o modificado lleva `set -euo pipefail` y pasa `shellcheck` con cero warnings/errores.
- Nunca modificar ni eliminar `/etc/skel` ni su espejo en `assets/system/`.
- Nunca cambiar el login shell en `/etc/passwd` a `/usr/bin/fish` ni duplicar `/etc/profile.d` en `/etc/fish/conf.d/`.
- Nunca ejecutar wipes reales sobre cuentas persistentes del host ni usar `userdel` (preservación estricta de UID/GID).
- `make install`, `make converge` y `make install-alexsh` (sin `--wipe`) siguen siendo 100% idempotentes y no-destructivos.
- Commits con identidad git del repo (`Roberto Flores <25asab015@ujmd.edu.sv>`), sin trailers `Co-authored-by` ni atribución a agentes.
- Todos los worktrees de trabajo salen con `ravn-wt` desde `origin/specs/282-zero-skel-user-provisioning` bajo `/z-home-repos/repos/PJ-NIRI-rf-omarchy-workstation` (bare en `/z-home-repos/.bare/PJ-NIRI-rf-omarchy-workstation.git`).
- Cada sub-issue se entrega en su propio PR hacia `specs/282-zero-skel-user-provisioning`, con body redactado con `/pr` (`## Summary`, `## Evidence`, `## Merge Danger`), `code-review` limpio y squash-mergeado por WK a `specs/282-zero-skel-user-provisioning`.
- Al concluir los 4 sub-issues, WK abre el PR final de `specs/282-zero-skel-user-provisioning` hacia `master` en `robert-flo/PJ-NIRI-rf-omarchy-workstation` (body con `/pr` referenciando `robert-flo/HR-CLAVIS#282` y los sub-issues `#284`, `#286`, `#288`, `#289`, más pasos de validación manual) y escribe `wk.md`.

## Orden DAG de sub-issues

### 1. `robert-flo/HR-CLAVIS#284` — Helper compartido de provisión sin `/etc/skel` y wipe seguro + suite con stubs
- **Rama sugerida:** `issue/284-shared-user-provisioning-helper` (base: `origin/specs/282-zero-skel-user-provisioning`)
- **Alcance:**
  1. Módulo helper reutilizable con `set -euo pipefail` para:
     - Creación de cuenta nueva con `useradd -M` + directorio personal vacío `0700` dueño `u:u` sin `/etc/skel`, con soporte `--dry-run`.
     - Wipe y recreación segura de un home existente:
       - Bloqueo incondicional de `root` y la cuenta administradora invocadora (código != 0).
       - Verificación de sesiones interactivas activas vía `loginctl` (ignorando sesiones `manager` de `systemd linger`); si hay sesión interactiva activa, abortar sin matar la sesión.
       - Confirmación interactiva `[s/N]` obligatoria en perfiles persistentes, saltable solo con bypass explícito (`FORCE=1` / flag equivalente).
       - Parada ordenada de `user@<uid>.service` + espera acotada hasta 0 procesos vivos del UID; si persisten procesos, abortar sin borrar el home.
       - Preservación estricta de UID/GID (prohibido `userdel`): borrar solo `/home/<u>` y recrearlo vacío `0700` dueño `uid:gid` sin `/etc/skel`.
       - Soporte completo `--dry-run` sin cambios al sistema.
  2. Suite de pruebas automatizadas autocontenida en `tests/` usando stubs temporales en `PATH` (`useradd`, `loginctl`, `systemctl`, `pgrep`, `id`, `getent`) y un `/home` temporal sin privilegios de root ni tocar cuentas reales del host.
- **Criterios de aceptación:**
  - `shellcheck` limpio y `set -euo pipefail` en helper y suite.
  - Suite con stubs en verde cubriendo todos los casos anteriores (salida completa en PR).
  - `make audit`, `make test-idempotence` y `make test-secrets` en verde.
  - PR a `specs/282-zero-skel-user-provisioning` con `/pr`, `code-review` limpio y mergeado.

### 2. `robert-flo/HR-CLAVIS#286` — Unificar provisión sin `/etc/skel` en convergencia e integrar `install-alexsh --wipe` al helper
- **Depende de:** `#284`
- **Rama sugerida:** `issue/286-unify-convergence-and-alexsh-wipe` (base: `origin/specs/282-zero-skel-user-provisioning` actualizada tras merge de `#284`)
- **Alcance:**
  1. Eliminar la bifurcación especial (`alexsh` vs resto) y toda invocación a `useradd -m` en la convergencia: todos los perfiles (`niri*`, `nyxuri*`, `*-test`, `omarchy-test`, `alexsh`, `hyde`, futuros y amnésicos `guest`/`sandbox`) nacen vía el helper con `useradd -M` + home vacío `0700` sin `/etc/skel`. Dejar `/etc/skel` y su espejo intactos.
  2. Incorporar `nyxuri-legacy` a la lista de usuarios que reciben `chezmoi apply` durante la convergencia.
  3. Integrar `install-alexsh` al helper compartido tanto para creación nueva como para `--wipe` (reemplazando `loginctl terminate-user` sin espera por parada ordenada de `user@<uid>.service` + espera a 0 procesos + preservación UID/GID), manteniendo 100% idempotencia/no-destructividad sin `--wipe`.
  4. Ampliar la suite de pruebas para verificar ausencia de `useradd -m` en convergencia/install-alexsh, cobertura de `nyxuri-legacy` en Chezmoi, inocuidad sin `--wipe` y delegación de `install-alexsh --wipe` al helper.
- **Criterios de aceptación:**
  - `shellcheck` limpio y `set -euo pipefail`.
  - Suite automatizada en verde demostrando cero `useradd -m`, `nyxuri-legacy` en Chezmoi, inocuidad sin `--wipe` y delegación de `--wipe`.
  - `make audit`, `make test-idempotence`, `make test-secrets` e `install-alexsh --dry-run` en verde.
  - PR a `specs/282-zero-skel-user-provisioning` con `/pr`, `code-review` limpio y mergeado.

### 3. `robert-flo/HR-CLAVIS#288` — Exponer targets explícitos `make regen-user` y `make regen-test-users` con pruebas
- **Depende de:** `#284`, `#286`
- **Rama sugerida:** `issue/288-regen-user-targets` (base: `origin/specs/282-zero-skel-user-provisioning` actualizada tras merge de `#286`)
- **Alcance:**
  1. Punto de entrada de regeneración explícita + targets de `Makefile`:
     - `make regen-user USER=<u>` (soporta `FORCE=1` y `DRY_RUN=1`): exige `USER` no vacío, bloquea `root` y `<admin>`, ejecuta wipe seguro del helper y re-aprovisiona canónicamente (`alexsh` -> instalador dedicado de `alexsh`; otros -> convergencia completa).
     - `make regen-test-users` (soporta `DRY_RUN=1`): ejecuta limpieza segura sobre el lote completo desechable (`niri-test`, `niri-upstream`, `nyxuri`, `nyxuri-test`, `nyxuri-legacy`, `omarchy-test`), verificando previamente que ninguno tenga sesión interactiva activa (abortando sin destruir sesiones si alguno está activo), deteniendo `user@<uid>.service`, recreando homes vacíos `0700` preservando UID/GID y disparando convergencia completa una sola vez al final.
  2. `make install`, `make converge` y `make install-alexsh` mantienen su contrato no-destructivo por defecto.
  3. Ampliar la suite de pruebas con stubs para `regen-user` (persistente/desechable/alexsh/root/admin/sesión activa/`FORCE=1`/`--dry-run`) y `regen-test-users` (lote completo, aborto ante sesión activa, única convergencia final, `--dry-run`).
- **Criterios de aceptación:**
  - `shellcheck` limpio y `set -euo pipefail`.
  - Suite automatizada con stubs en verde cubriendo ambos comandos.
  - `make help` lista los nuevos targets; `make regen-user USER=niri-test DRY_RUN=1`, `make regen-test-users DRY_RUN=1`, `make audit`, `make test-idempotence` y `make test-secrets` en verde en el host sin modificar el sistema.
  - PR a `specs/282-zero-skel-user-provisioning` con `/pr`, `code-review` limpio y mergeado.

### 4. `robert-flo/HR-CLAVIS#289` — Actualizar documentación del vault (`01.3`, `07_7`) y redactar ADR 0004
- **Depende de:** `#284`, `#286`, `#288` (nota: `#${W3_NUM}` en el cuerpo del issue `#289` refiere a `#288`)
- **Rama sugerida:** `issue/289-vault-docs-and-adr-0004` (base: `origin/specs/282-zero-skel-user-provisioning` actualizada tras merge de `#288`)
- **Alcance:**
  1. Actualizar nota de creación de usuarios (`01.3`): sustituir recetas con `useradd -m` por estándar `useradd -M` + home vacío `0700` sin `/etc/skel`; documentar contrato no-destructivo de `make install`/`make converge`/`make install-alexsh`, targets `make regen-user USER=<u>` (`FORCE=1`), `make regen-test-users`, `install-alexsh --wipe` y sus garantías de seguridad.
  2. Actualizar mapa de scripts (`07_7`) y READMEs afectados registrando el helper compartido y el script de regeneración.
  3. Crear ADR 0004 siguiendo el formato de ADRs existentes (`docs/adr/`), enlazando `#32`, `#282` y `#283`, y referenciándolo desde la documentación correspondiente, cubriendo: zero-`/etc/skel` dejando `/etc/skel` intacto; convergencia idempotente vs regeneración explícita preservando UID/GID y deteniendo `linger`; `/bin/bash` POSIX en `/etc/passwd` + salto seguro `exec fish` vía Chezmoi (`#32`/`#283`) sin duplicar `/etc/profile.d` en `/etc/fish/conf.d/`.
- **Criterios de aceptación:**
  - Nota `01.3` sin recomendaciones `useradd -m` para cuentas nuevas y con documentación completa de regeneración segura.
  - ADR 0004 creado con formato estándar del repo, enlaces a `#32`, `#282`, `#283` y referenciado en el vault.
  - Mapa `07_7` actualizado; `validate_vault.py` (si aplica), `make audit`, `make test-idempotence` y `make test-secrets` en verde.
  - PR a `specs/282-zero-skel-user-provisioning` con `/pr`, `code-review` limpio y mergeado.

## Entrega final (WK → PM → RV)

1. Tras mergear `#284`, `#286`, `#288` y `#289` en `specs/282-zero-skel-user-provisioning`, WK verifica la suite completa en el estado integrado de la rama del spec y abre el PR final de `specs/282-zero-skel-user-provisioning` hacia `master` en `robert-flo/PJ-NIRI-rf-omarchy-workstation` con `/pr`, referenciando `robert-flo/HR-CLAVIS#282` (y `#284`, `#286`, `#288`, `#289`) y pasos de validación manual.
2. WK escribe `/z-home-repos/HR-CLAVIS/.trio/PJ-NIRI-rf-omarchy-workstation-282/wk.md` con URL del PR final, head SHA y evidencia de pruebas.
3. PM lanza a RV para revisar el PR final contra `#282` y este `plan.md`.
4. Tras `APRUEBO <sha>` de RV, PM evalúa `## Merge Danger` y aplica el Merge Gate (auto-merge solo si `Door: two-way` y `Blast Radius: Low`; en otro caso `ready-to-merge` + `needs-roberto`).
