# Plan del Spec `robert-flo/HR-CLAVIS#283`

- **Spec:** `robert-flo/HR-CLAVIS#283` — *rf-dotfiles: soporte bash_profile sin /etc/skel y fish seguro en todos los perfiles niri\* y nyxuri\**
- **Repo de código / PRs:** `robert-flo/rf-dotfiles` (rama por defecto: `master`)
- **Bare / worktrees:** `/z-home-repos/.bare/rf-dotfiles.git` y `/z-home-repos/repos/rf-dotfiles`
- **Rama del spec:** `specs/283-bash-profile-y-fish-niri-nyxuri` (creada en `origin` desde `origin/master` `0f24c5e`)
- **Carpeta de handoff única:** `/z-home-repos/HR-CLAVIS/.trio/rf-dotfiles-283`
- **Spec hermano enlazado:** `robert-flo/HR-CLAVIS#282` (`PJ-NIRI-rf-omarchy-workstation`)

## Decisiones de arquitectura y límites

1. **Login shell POSIX único:** mantener `/bin/bash` en `/etc/passwd`. No tocar `/etc/passwd` ni crear copias manuales de `/etc/profile` en archivos de sistema de `fish`.
2. **Perfil de login de bash en Chezmoi:** gestionar `dot_bash_profile` (o `.tmpl` si aplica) para que cualquier usuario con home vacío sin `/etc/skel` cargue automáticamente `~/.bashrc` en sesiones `bash --login`, respetando `.chezmoiignore.tmpl` sin afectar perfiles que no correspondan.
3. **Salto seguro a `fish` por prefijo de familia:** generalizar el patrón Arch Wiki de #32 en `dot_bashrc.tmpl` y en terminales gestionadas (`dot_config/ghostty/config.tmpl`, `dot_config/kitty/robert.conf.tmpl` / `kitty.conf.tmpl` según corresponda) de una lista fija a coincidencia por prefijo `niri*` y `nyxuri*`:
   - Incluir el guard seguro `exec fish` también en la rama liviana de `niri-upstream` sin mezclar hooks interactivos personales de Omarchy.
   - Mantener intactas todas las salvaguardas y escapes: TTY interactivo, `NO_FISH=1`, subshell `bash` abierta desde `fish` (proceso padre `fish`), comandos no interactivos (`bash -c`) y fallback si el binario `fish` no está instalado.
   - Exclusión estricta de usuarios fuera de `niri*` y `nyxuri*` (`rollo`, `omarchy`, `omarchy-test`, `alexsh`, `hyde`, `guest`, `sandbox`): nunca reciben redirección automática a `fish` ni override de shell en Ghostty/Kitty.
   - Cero rutas de usuario hardcodeadas (`/home/<user>`); usar variables de Chezmoi (`{{ .chezmoi.homeDir }}` / `{{ .chezmoi.username }}`).
4. **Git y PRs:**
   - Commits con identidad `Roberto Flores <25asab015@ujmd.edu.sv>`, sin trailers de agentes ni `Co-authored-by`.
   - Cada sub-issue se trabaja en su propio worktree salido de `origin/specs/283-bash-profile-y-fish-niri-nyxuri` (con `ravn-wt create`), pasa `/code-review` y se mergea con squash a `specs/283-bash-profile-y-fish-niri-nyxuri`.
   - Al terminar todos los sub-issues, abrir el PR final de `specs/283-bash-profile-y-fish-niri-nyxuri` → `master` en `robert-flo/rf-dotfiles`, body redactado con `/pr` (`## Summary`, `## Evidence`, `## Merge Danger`) referenciando `robert-flo/HR-CLAVIS#283` (y `Closes robert-flo/HR-CLAVIS#283`, `Closes robert-flo/HR-CLAVIS#285`, `Closes robert-flo/HR-CLAVIS#287` si aplica).

## Orden de ejecución (DAG)

### 1. `robert-flo/HR-CLAVIS#285` — Gestionar `bash_profile` en Chezmoi para homes vacíos sin `/etc/skel`
- **Bloquea a:** `#287`
- **Base del sub-PR:** `specs/283-bash-profile-y-fish-niri-nyxuri`
- **Qué construir:**
  - Incorporar el archivo de perfil de login de `bash` gestionado por Chezmoi para que cualquier usuario con home vacío sin `/etc/skel` (ej. `omarchy-test`, cuenta administradora o perfiles futuros) cargue automáticamente `~/.bashrc` en sesiones `bash --login`.
  - Respetar `.chezmoiignore.tmpl` sin introducir artefactos ajenos en otros perfiles ni romper `make verify`.
- **Criterios de aceptación:**
  1. `make verify` en verde confirmando sintaxis de plantillas y exclusiones válidas (evidencia en el PR).
  2. Al aplicar Chezmoi sobre un `HOME` temporal completamente vacío (sin `/etc/skel`), `~/.bash_profile` queda desplegado y una sesión `bash -li` con perfil `omarchy-test` carga `~/.bashrc` correctamente y permanece en `bash` (evidencia en el PR).
  3. `chezmoi diff` contra el worktree muestra únicamente el archivo esperado y una segunda corrida tras aplicar es idempotente sin drift inesperado (evidencia en el PR).
  4. Sub-PR limpio hacia `specs/283-bash-profile-y-fish-niri-nyxuri` redactado con `/pr`, sin trailers ni `Co-authored-by`, `/code-review` limpio y mergeado por WK a la rama del spec.

### 2. `robert-flo/HR-CLAVIS#287` — Generalizar `exec fish` seguro y terminales por prefijo `niri*` y `nyxuri*` + suite PTY ampliada
- **Bloqueado por:** `#285` (arrancar tras mergear `#285` en `specs/283-bash-profile-y-fish-niri-nyxuri` y hacer `fetch`)
- **Base del sub-PR:** `specs/283-bash-profile-y-fish-niri-nyxuri`
- **Qué construir:**
  1. Inicialización de `bash` (`dot_bashrc.tmpl`): reemplazar lista fija de tres cuentas por coincidencia de prefijo (`niri*` y `nyxuri*`), incluyendo el guard seguro `exec fish` en la rama liviana de `niri-upstream` sin mezclar hooks interactivos de Omarchy. Mantener todos los escapes (`NO_FISH=1`, `bash` desde `fish`, `bash -c`, ausencia de `fish`) y excluir `rollo`, `omarchy`, `omarchy-test`, `alexsh`, `hyde`, `guest`, `sandbox`.
  2. Terminales gestionadas (Ghostty y Kitty): alinear el lanzamiento de `fish` (cuando esté disponible, sin rutas de usuario hardcodeadas) por prefijo `niri*` y `nyxuri*`, sin afectar otros perfiles.
  3. Ampliar `scripts/tests/test-default-fish-shell.sh` para cubrir:
     - Renderizado de `bash_profile`, `bashrc`, Ghostty y Kitty para `niri`, `niri-classic`, `niri-upstream`, `niri-test`, `niri-futuro`, `nyxuri`, `nyxuri-test`, `nyxuri-legacy` y `nyxuri-futuro`.
     - Exclusión estricta para `rollo`, `omarchy`, `omarchy-test`, `alexsh` y `hyde`.
     - Pruebas con PTY real sobre un `HOME` temporal completamente vacío (sin `/etc/skel`) tras aplicar Chezmoi: aterrizaje en `fish` heredando entorno para `niri*`/`nyxuri*`, todos los escapes permaneciendo en `bash` sin bucles, y `omarchy-test` cargando `~/.bashrc` vía `~/.bash_profile` y permaneciendo en `bash`.
- **Criterios de aceptación:**
  1. Suite `scripts/tests/test-default-fish-shell.sh` ampliada pasa al 100% (salida completa pegada en el PR).
  2. `make verify` en verde sin placeholders ni errores de sintaxis en plantillas o scripts de `fish` (evidencia en el PR).
  3. `chezmoi diff` sobre el worktree es limpio y coherente con los cambios esperados (evidencia en el PR).
  4. Sub-PR limpio hacia `specs/283-bash-profile-y-fish-niri-nyxuri` redactado con `/pr`, sin trailers ni `Co-authored-by`, `/code-review` limpio y mergeado por WK a la rama del spec.

## Entrega final de WK y paso a RV

- Al completar y mergear `#285` y `#287` en `specs/283-bash-profile-y-fish-niri-nyxuri`, WK abre el PR final `specs/283-bash-profile-y-fish-niri-nyxuri` → `master` en `robert-flo/rf-dotfiles` redactado con `/pr` (incluyendo resumen consolidado, evidencia real y `## Merge Danger`) y escribe `/z-home-repos/HR-CLAVIS/.trio/rf-dotfiles-283/wk.md` con URL del PR final, head SHA exacto, sub-PRs mergeados y pruebas corridas.
- Luego PM envía el PR final a RV para revisión contra `#283` y este `plan.md`. Tras `APRUEBO <sha>`, PM evalúa `## Merge Danger` y ejecuta auto-merge o deja `ready-to-merge` + `needs-roberto` según la política.
