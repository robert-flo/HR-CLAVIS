# Entrega WK — `robert-flo/HR-CLAVIS#283`

- **Spec:** `robert-flo/HR-CLAVIS#283`
- **Repo:** `robert-flo/rf-dotfiles`
- **Rama del spec:** `specs/283-bash-profile-y-fish-niri-nyxuri`
- **Rama base:** `master`
- **PR final:** https://github.com/robert-flo/rf-dotfiles/pull/196 (`#196`, estado: `OPEN`, `isDraft: false`, `mergeable: MERGEABLE`)
- **Head SHA exacto:** `73b587090e3289fb9fdd838606c948b38b632a52`
- **Merge Danger:** `Door: two-way` / `Blast Radius: Low`

## Sub-PRs integrados a `specs/283-bash-profile-y-fish-niri-nyxuri`

1. **`robert-flo/HR-CLAVIS#285`** → https://github.com/robert-flo/rf-dotfiles/pull/194 (`dd095ef35712aafb52827a67b9645cf38e2bb890`, squash, rama y worktree eliminados)
2. **`robert-flo/HR-CLAVIS#287`** → https://github.com/robert-flo/rf-dotfiles/pull/195 (`73b587090e3289fb9fdd838606c948b38b632a52`, squash, rama y worktree eliminados)

## Archivos modificados vs `origin/master` (8 archivos, +353 / -51)

- `dot_bash_profile`
- `dot_bashrc.tmpl`
- `dot_config/ghostty/config.tmpl`
- `dot_config/kitty/kitty.conf.tmpl`
- `dot_config/kitty/robert.conf.tmpl`
- `dot_config/kitty/current-theme.conf.tmpl`
- `dot_config/kitty/theme.conf.tmpl`
- `scripts/tests/test-default-fish-shell.sh`

## Pruebas reales ejecutadas

- `bash scripts/tests/test-default-fish-shell.sh`: **212 passed, 0 failed** (TDD Red previo: `181 passed, 31 failed`).
  - Render de `dot_bash_profile`, `dot_bashrc.tmpl`, Ghostty y Kitty para `niri`, `niri-classic`, `niri-upstream`, `niri-test`, `niri-futuro`, `nyxuri`, `nyxuri-test`, `nyxuri-legacy`, `nyxuri-futuro` + fallback sin binario `fish` en `PATH`.
  - Exclusión estricta para `rollo`, `omarchy`, `omarchy-test`, `alexsh`, `hyde`, `guest`, `sandbox`.
  - PTY real sobre `HOME` temporal vacío sin `/etc/skel` tras `chezmoi apply --exclude=scripts`:
    - `niri-test`, `niri-upstream`, `nyxuri-test`, `nyxuri-futuro` aterrizan en `fish` heredando `ANDROID_HOME`, `RF_LOGIN_MARKER` y `T3CODE_TELEMETRY_ENABLED=false`.
    - Escapes en `nyxuri-test` (`NO_FISH=1`, subshell `bash` abierta desde `fish`, `bash -lc`, `bash -ic`, y `PATH` sin `fish`) permanecen en `bash` sin bucles.
    - `omarchy-test` despliega `~/.bash_profile`, carga `~/.bashrc` vía `bash -li` y permanece en `bash`.
- `shellcheck scripts/tests/test-default-fish-shell.sh`: `OK` (0 warnings, 0 errors).
- `bash -n dot_bash_profile` y `shellcheck -s bash -e SC1090 dot_bash_profile`: `OK`.
- `make verify`: `OK` (`clavis`, `nyxuri`, `omarchy`).
- `chezmoi diff` e idempotencia:
  - `omarchy-test`: `.bashrc` byte-idéntico a `master`, solo agrega `.bash_profile`, 0 archivos bajo `~/.config/kitty/`, 2da corrida `0` bytes de diff.
  - `niri`: `.bashrc` byte-idéntico a `master`.
  - `niri-upstream` y `nyxuri-test`: diffs exactos esperados, 2da corrida `0` bytes de diff.
- `/code-review` (ejes `Standards` y `Spec`) corrido en ambos sub-PRs (`#194` y `#195`).
- Commits verificados sin trailers de agentes ni `Co-authored-by`.
- Reporte Final de Implementación publicado en `robert-flo/HR-CLAVIS#283`.
