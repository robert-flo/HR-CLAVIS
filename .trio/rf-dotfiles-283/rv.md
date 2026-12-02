# Revisión RV — `robert-flo/HR-CLAVIS#283`

- **PR revisado:** https://github.com/robert-flo/rf-dotfiles/pull/196 (`specs/283-bash-profile-y-fish-niri-nyxuri` → `master`)
- **Head SHA verificado:** `73b587090e3289fb9fdd838606c948b38b632a52`
- **Spec y plan:** `robert-flo/HR-CLAVIS#283` (`#285`, `#287`) y `/z-home-repos/HR-CLAVIS/.trio/rf-dotfiles-283/plan.md`
- **Veredicto:** `APRUEBO 73b587090e3289fb9fdd838606c948b38b632a52`

## Resumen de verificación

### 1. Cumplimiento contra `#283`, `#285`, `#287` y `plan.md` (Spec)
- **Login shell POSIX único:** `/etc/passwd` no se toca; no se introducen copias manuales de `/etc/profile` en `fish`.
- **`dot_bash_profile` (`#285`):** archivo añadido con `[[ -f ~/.bashrc ]] && . ~/.bashrc`, idéntico byte a byte a `/etc/skel/.bash_profile` (`diff -u` exit `0`), respetando `.chezmoiignore.tmpl` y desplegándose en todos los perfiles en un `HOME` vacío.
- **Salto seguro a `fish` por prefijo (`#287`):**
  - `dot_bashrc.tmpl`: generalizado con `hasPrefix "niri"` y `hasPrefix "nyxuri"`. En `niri-upstream` incluye el guard seguro `exec fish` sin mezclar `env-bootstrap`, `default/bash/envs`, `default/bash/rc` ni `CURSOR_API_KEY`. Conserva todos los escapes (`NO_FISH=1`, subshell `bash` desde `fish`, `bash -lc`/`-ic`, ausencia de binario `fish`).
  - `dot_config/ghostty/config.tmpl`: generalizado a `niri*` y `nyxuri*` con guard `lookPath "fish"`.
  - `dot_config/kitty/{kitty.conf,robert.conf,current-theme.conf,theme.conf}.tmpl`: los 4 templates alineados a `hasPrefix "niri"` / `hasPrefix "nyxuri"` y `robert.conf.tmpl` condiciona `shell {{ lookPath "fish" }}` a `lookPath "fish"`.
  - Exclusión estricta preservada para `rollo`, `omarchy`, `omarchy-test`, `alexsh`, `hyde`, `guest` y `sandbox`.
- **Suite PTY y render (`scripts/tests/test-default-fish-shell.sh`):** cubre todos los usuarios `niri*`, `nyxuri*`, prefijos futuros (`niri-futuro`, `nyxuri-futuro`), fallback sin `fish`, exclusiones y PTY real sobre `HOME` vacío sin `/etc/skel`.
- **Sin scope creep:** solo 8 archivos tocados, estrictamente dentro del alcance de `#283`.

### 2. Estándares, Git y seguridad (Standards)
- **Estándares de `rf-dotfiles/AGENTS.md`:** cero rutas `/home/<user>` hardcodeadas; cero contaminación cruzada entre perfiles (0 archivos en `~/.config/kitty/` para perfiles excluidos); cero drift en usuarios existentes (`omarchy-test`, `rollo` y `niri` tienen `.bashrc` byte-idéntico a `origin/master`).
- **Historial Git y metadatos del PR:**
  - Base correcta: `master`; estado `MERGEABLE`; sin force-push en el timeline.
  - Commits (`dd095ef`, `73b5870`): autor `Roberto Flores <25ASAB015@ujmd.edu.sv>`, sin `Co-authored-by` ni trailers/firmas de agentes.
  - Sin secretos ni imágenes/artifacts commiteados en el repo.
  - Body del PR completo según `/pr` (`## Summary`, `## Evidence`, `## Merge Danger`: `Door: two-way`, `Blast Radius: Low`).

### 3. Pruebas corridas de verdad por RV (worktree efímero `rv/196`, luego eliminado)
- `bash scripts/tests/test-default-fish-shell.sh`: **212 passed, 0 failed**.
- `make verify`: **OK** (`clavis`, `nyxuri`, `omarchy`).
- `shellcheck scripts/tests/test-default-fish-shell.sh`, `bash -n dot_bash_profile`, `shellcheck -s bash -e SC1090 dot_bash_profile`: **OK** (0 errores, 0 warnings).
- `diff -u /etc/skel/.bash_profile dot_bash_profile`: **0 diferencias**.
- Matriz de `chezmoi apply --exclude=scripts` + 2da corrida `chezmoi diff` sobre `HOME` vacío para los 16 usuarios (`niri`, `niri-classic`, `niri-upstream`, `niri-test`, `niri-futuro`, `nyxuri`, `nyxuri-test`, `nyxuri-legacy`, `nyxuri-futuro`, `omarchy-test`, `rollo`, `omarchy`, `alexsh`, `hyde`, `guest`, `sandbox`): todos despliegan `.bash_profile`, 2da corrida `0` bytes de diff; `kitty_files=4` en los 9 perfiles `niri*`/`nyxuri*` y `kitty_files=0` en los 7 excluidos.
- `diff -u` de `.bashrc` renderizado (`origin/master` vs `rv/196`): `0` bytes de diff en `omarchy-test`, `rollo` y `niri`; cambios exactos esperados en `niri-upstream` y `nyxuri-test`.
- Prueba adicional PTY en `niri-upstream` con `NO_FISH=1`: permanece en `bash` con `PS1` upstream y `ANDROID_HOME=/opt/android-sdk`.

APRUEBO 73b587090e3289fb9fdd838606c948b38b632a52
