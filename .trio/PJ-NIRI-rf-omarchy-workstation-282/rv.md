# Revisión RV — `robert-flo/HR-CLAVIS#282`

- **PR revisado:** https://github.com/robert-flo/PJ-NIRI-rf-omarchy-workstation/pull/200 (`specs/282-zero-skel-user-provisioning-rebased` → `master`)
- **Head SHA aprobado:** `a4e8490e0ed965ff655a25b29366f078f5559671`
- **Spec padre:** `robert-flo/HR-CLAVIS#282` (sub-issues `#284`, `#286`, `#288`, `#289`; relacionado con `#283` y `#32`)
- **Worktree de prueba:** `/z-home-repos/repos/PJ-NIRI-rf-omarchy-workstation/rv/200` (rama local `rv/200`, removida limpiamente al cerrar)
- **Comentario en PR:** https://github.com/robert-flo/PJ-NIRI-rf-omarchy-workstation/pull/200#issuecomment-7342537101
- **Comentario en spec:** https://github.com/robert-flo/HR-CLAVIS/issues/282#issuecomment-7342542812
- **Veredicto:** `APRUEBO a4e8490e0ed965ff655a25b29366f078f5559671`

## Cumplimiento de Spec y Estándares

- **Rama base e historial:** PR apunta a `master`, `MERGEABLE`, 5 commits lineales sobre `origin/master` (`a12b47e`) sin force-push ni merge commits. Identidad `Roberto Flores`, cero trailers `Co-authored-by` ni atribución a agentes, cero secretos y cero binarios/imágenes commiteadas.
- **Helper compartido (`scripts/omarchy-onboarding/lib-user-provisioning.sh`):**
  - `set -euo pipefail`, guarda de `source` idempotente, `UP_DISPOSABLE_USERS` con los 6 perfiles desechables canónicos.
  - `up_create_user_no_skel` usa exclusivamente `useradd -M` + `install -d -m 0700` (idempotente y con `--dry-run`).
  - `up_wipe_and_recreate_home` garantiza bloqueo duro sobre `root`, UID `0` y `<admin>` invocador (`UP_ADMIN_USER`/`SUDO_USER`/`INVOKING_USER`/`id -un`/fallback UID>=1000); verificación de sesiones interactivas vía `loginctl list-sessions --no-legend` (validado contra la salida real del host, con fallback a `loginctl show-session -p Class`) ignorando `manager`/`manager-early`; confirmación `[s/N]` en persistentes con bypass `FORCE=1`/`--force`; parada ordenada de `user@<uid>.service` con espera acotada (`pgrep -u <uid>`) hasta 0 procesos; y recreación de `/home/<u>` vacío `0700` dueño `uid:gid` sin invocar `userdel`.
- **Convergencia e instaladores (`converge-workstation.sh`, `install-alexsh.sh`, `install-clavis.sh`):**
  - Eliminada toda invocación a `useradd -m` y `loginctl terminate-user` en flujos de aprovisionamiento (incluyendo `guest`, `sandbox` y la sincronización de `install-clavis.sh` tras el rebase sobre `master`).
  - `nyxuri-legacy` incorporado en `DOTFILES_USERS`.
  - `/etc/skel` y `assets/system/etc/skel` intactos; `/bin/bash` POSIX mantenido en `/etc/passwd` sin duplicar `/etc/profile.d` en `/etc/fish/conf.d/`.
  - `make install`, `make converge`, `make install-alexsh` y `make install-clavis` permanecen 100 % idempotentes y no-destructivos por defecto.
- **Targets explícitos (`scripts/omarchy-onboarding/regen-user.sh`, `make/install.mk`):**
  - `make regen-user USER=<u> [FORCE=1] [DRY_RUN=1]` exige `USER=` en línea de comandos (`$(origin USER)`), nunca hereda `$USER` del entorno, y delega `alexsh` → `install-alexsh.sh` y el resto → `converge-workstation.sh --non-interactive`.
  - `make regen-test-users [DRY_RUN=1]` ejecuta preflight atómico de sesiones activas sobre los 6 desechables antes de tocar ningún directorio y corre una única convergencia final.
- **Documentación y ADR 0004:**
  - `01.3 - Creacion de Usuarios y Cuentas de Sistema.md` sin recomendaciones de `useradd -m` y documentando regeneración segura y garantías.
  - `docs/adr/0004-provision-zero-skel-regeneracion-uid-y-shell-unico.md` con frontmatter completo, enlaces a `#32`, `#282`, `#283` y referenciado desde `00_0`, `01.3`, `07_7` y `README.md`.
  - `07_7_mapa_de_scripts_del_repositorio.md`, `README.md`, `scripts/README.md` y `scripts/omarchy-onboarding/README.md` actualizados.

## Pruebas Ejecutadas por el RV (en `a4e8490`)

- **CI GitHub Actions (PR #200):** 4/4 checks en verde (`ShellCheck`, `Validación del Vault`, `Idempotencia de Onboarding`, `Tests de secretos (age)`).
- `shellcheck -x -P SCRIPTDIR` en `lib-user-provisioning.sh`, `converge-workstation.sh`, `install-alexsh.sh`, `install-clavis.sh`, `regen-user.sh` y `test-user-provisioning.sh` → **0 warnings / 0 errors**.
- `set -euo pipefail` verificado en los 6 scripts tocados → **OK**.
- `bash tests/omarchy-onboarding/test-user-provisioning.sh` → **22/22 grupos OK** (`RESULTADO: OK (todas las pruebas pasaron)`).
- `python3 scripts/validate_vault.py` → **71 notas, 585 wikilinks, 0 advertencias, 0 errores críticos**.
- `make audit` → **exit 0** (137 cambios previstos, 0 errores).
- `bash scripts/omarchy-onboarding/ci-idempotencia.sh` → **exit 0** (Modos PADRE y HIJA 100 % idempotentes; sandbox, `/etc/pacman.conf` y `git config --system` intactos).
- `bash tests/secrets/test-export-staging-dotfiles.sh` → **exit 0** (`RESULTADO: OK`).
- `bash scripts/omarchy-onboarding/install-alexsh.sh --dry-run` y `install-clavis.sh --dry-run` → **exit 0**.
- `make regen-user USER=niri-upstream DRY_RUN=1`, `make regen-user USER=alexsh DRY_RUN=1`, `make regen-test-users DRY_RUN=1` → **exit 0** sin modificar el host.
- Bloqueos duros verificados: `make regen-user USER=root DRY_RUN=1` (exit != 0, `BLOQUEADO`), `make regen-user USER=omarchy DRY_RUN=1` (exit != 0, `BLOQUEADO`) y `make regen-user` sin `USER=` (exit 2).

## Observaciones menores (no bloqueantes)

1. `scripts/omarchy-onboarding/regen-user.sh:133`: al imprimir el aviso de falta de `sudo`, `$*` ya fue consumido por el bucle de parseo (`shift`), por lo que sale sin los argumentos originales.
2. `07 - Referencias del Sistema/07_7_mapa_de_scripts_del_repositorio.md`: el conteo aproximado de líneas de `converge-workstation.sh` figura como `1366 lín.` en el árbol y `~1417 líneas` en la sección de detalle.

## Nota de Merge Gate

El PR declara `**Door:** two-way` y `**Blast Radius:** Medium`: el PM debe dejarlo con `ready-to-merge` y `needs-roberto` para revisión y merge manual de Roberto.

APRUEBO a4e8490e0ed965ff655a25b29366f078f5559671
