# Reporte WK — `robert-flo/HR-CLAVIS#282`

- **Spec:** `robert-flo/HR-CLAVIS#282`
- **Repo objetivo:** `robert-flo/PJ-NIRI-rf-omarchy-workstation`
- **PR final:** https://github.com/robert-flo/PJ-NIRI-rf-omarchy-workstation/pull/200
- **Rama base:** `master`
- **Rama head del PR final:** `specs/282-zero-skel-user-provisioning-rebased` *(rebasada limpiamente sin force-push sobre `origin/master` `a12b47e` tras mergear los 4 sub-PRs en `specs/282-zero-skel-user-provisioning`)*
- **Head SHA:** `a4e8490e0ed965ff655a25b29366f078f5559671`
- **Estado del PR:** `OPEN`, `isDraft: false`, `MERGEABLE`
- **Merge Danger:** `Door: two-way`, `Blast Radius: Medium`

## Sub-issues cerrados y mergeados en `specs/282-zero-skel-user-provisioning`

1. `robert-flo/HR-CLAVIS#284` → PR [#194](https://github.com/robert-flo/PJ-NIRI-rf-omarchy-workstation/pull/194) (merged `cb6084b`) — `scripts/omarchy-onboarding/lib-user-provisioning.sh` + `tests/omarchy-onboarding/test-user-provisioning.sh`.
2. `robert-flo/HR-CLAVIS#286` → PR [#196](https://github.com/robert-flo/PJ-NIRI-rf-omarchy-workstation/pull/196) (merged `6bf7527`) — unificación zero-`/etc/skel` en `converge-workstation.sh`, `nyxuri-legacy` en `DOTFILES_USERS` e integración de `install-alexsh.sh` al helper compartido.
3. `robert-flo/HR-CLAVIS#288` → PR [#197](https://github.com/robert-flo/PJ-NIRI-rf-omarchy-workstation/pull/197) (merged `4a7ce96`) — `scripts/omarchy-onboarding/regen-user.sh` + targets `make regen-user` / `make regen-test-users` en `make/install.mk`.
4. `robert-flo/HR-CLAVIS#289` → PR [#199](https://github.com/robert-flo/PJ-NIRI-rf-omarchy-workstation/pull/199) (merged `7eb27d4`) — actualización de `01.3`, `07_7`, `00_0`, READMEs y creación de `docs/adr/0004-provision-zero-skel-regeneracion-uid-y-shell-unico.md`.
5. Sincronización final sobre `origin/master` (`a12b47e`): commit `a4e8490` alineando `scripts/omarchy-onboarding/install-clavis.sh` y el test `[13]` al helper compartido `lib-user-provisioning.sh` (cero `useradd -m` ni `loginctl terminate-user` en todo `scripts/omarchy-onboarding/`).

## Archivos tocados en el PR final (#200)

- `scripts/omarchy-onboarding/lib-user-provisioning.sh` (nuevo)
- `scripts/omarchy-onboarding/regen-user.sh` (nuevo)
- `scripts/omarchy-onboarding/converge-workstation.sh`
- `scripts/omarchy-onboarding/install-alexsh.sh`
- `scripts/omarchy-onboarding/install-clavis.sh`
- `make/install.mk`
- `tests/omarchy-onboarding/test-user-provisioning.sh` (nuevo)
- `docs/adr/0004-provision-zero-skel-regeneracion-uid-y-shell-unico.md` (nuevo)
- `01 - Core del Sistema/01.3 - Creacion de Usuarios y Cuentas de Sistema.md`
- `07 - Referencias del Sistema/07_7_mapa_de_scripts_del_repositorio.md`
- `00 - MOC y Topologia/00_0_mapa_general_del_sistema.md`
- `README.md`
- `scripts/README.md`
- `scripts/omarchy-onboarding/README.md`

## Evidencia de pruebas y CI (en `a4e8490e0ed965ff655a25b29366f078f5559671`)

- **GitHub Actions CI (PR #200):** 4/4 checks en verde:
  - `CI/ShellCheck` ✓
  - `CI/Validación del Vault` ✓
  - `CI/Idempotencia de Onboarding` ✓
  - `CI/Tests de secretos (age)` ✓
- **ShellCheck local (`shellcheck -x`):** 0 warnings / 0 errors en `lib-user-provisioning.sh`, `converge-workstation.sh`, `install-alexsh.sh`, `install-clavis.sh`, `regen-user.sh` y `test-user-provisioning.sh`.
- **Suite autocontenida con stubs:** `bash tests/omarchy-onboarding/test-user-provisioning.sh` → 22/22 grupos en verde (`RESULTADO: OK (todas las pruebas pasaron)`).
- **Validación del vault:** `python3 scripts/validate_vault.py` → 71 notas, 585 wikilinks, 0 advertencias, 0 errores críticos.
- **Pruebas reales no-destructivas en el host:**
  - `make audit` → exit 0 (`Cambios previstos en capas 01-07: 150`).
  - `bash scripts/omarchy-onboarding/ci-idempotencia.sh` → exit 0 (`Todas las pruebas de idempotencia e inocuidad pasaron exitosamente`).
  - `bash tests/secrets/test-export-staging-dotfiles.sh` → exit 0 (`RESULTADO: OK`).
  - `bash scripts/omarchy-onboarding/install-alexsh.sh --dry-run` → exit 0.
  - `bash scripts/omarchy-onboarding/install-clavis.sh --dry-run` → exit 0.
  - `make regen-user USER=niri-upstream DRY_RUN=1` → exit 0 (`user@1004.service`, `1004:1005`).
  - `make regen-user USER=alexsh DRY_RUN=1` → exit 0 (confirmación `[s/N]`/`FORCE=1`, `user@1001.service`, `1001:1002`, `install-alexsh.sh`).
  - `make regen-test-users DRY_RUN=1` → exit 0 (preflight + wipe dry-run + única convergencia final).
  - `make regen-user USER=root DRY_RUN=1` y `USER=omarchy DRY_RUN=1` → bloqueados (`BLOQUEADO`, exit != 0).
- **Code review final (integración):** `PASS` (0 hard violations; preservación verificada de `install-clavis`, `install-clavis-fast`, `--only-user`, `/etc/skel` intacto y cero `userdel`).
- **Limpieza:** todos los worktrees de trabajo removidos (`git worktree list` limpio).
