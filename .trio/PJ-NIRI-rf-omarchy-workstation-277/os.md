# Reporte Final — OS `PJ-NIRI-rf-omarchy-workstation#277`

- **Ticket:** `robert-flo/HR-CLAVIS#277` (cerrado, etiqueta `ready-for-agent` removida)
- **PR:** https://github.com/robert-flo/PJ-NIRI-rf-omarchy-workstation/pull/191
- **Head SHA:** `d8e5028b7ee82d5f224d23e9654b2531253fe5c8`
- **Merge Commit SHA:** `845f402ffbd19252daa936f52d7d247749f95ce8`
- **Merge Danger:** `two-way` / `Low` (auto-merge ejecutado tras pasar todas las condiciones del Merge Gate)

## Cambios realizados
- Renombrado con `git mv`: `01 - Core del Sistema/01.2 - Hardware y Graficos (Fix Parpadeo Intel i915).md` → `01 - Core del Sistema/01_2_hardware_y_graficos_intel_i915.md`.
- Actualizadas las referencias en 6 archivos (`README.md`, `01 - Core del Sistema/01.0 - Core del Sistema (MOC).md`, `01 - Core del Sistema/01_1_sudo_sin_contrasena.md`, `01 - Core del Sistema/01.3 - Creacion de Usuarios y Cuentas de Sistema.md`, `07 - Referencias del Sistema/07.4 - Archivos de Sistema de Referencia (assets-system).md`, `assets/system/README.md`).
- Agregado el callout `> [!IMPORTANT]` que aclara el origen canónico de cada pieza: `assets/system/etc/modprobe.d/i915.conf` + `scripts/omarchy-onboarding/converge-workstation.sh` (NO Chezmoi) vs. `robert-flo/rf-dotfiles` vía Chezmoi (`dot_config/hypr/monitors.lua`, `dot_config/hypr/looknfeel.lua`, `dot_config/niri/output.kdl.tmpl`).
- Documentado `sudo limine-mkinitcpio` (y `sudo limine-update`) como comando directo recomendado en Omarchy con Limine, manteniendo la aclaración sobre `sudo mkinitcpio -P` (`ERROR: No presets found in /etc/mkinitcpio.d` + prompt interactivo) y la verificación del UKI con `objcopy`/`lsinitcpio`.
- Reescritura completa en español salvadoreño natural preservando íntegros los comandos de diagnóstico, opciones de debug de Niri (`disable-cursor-plane`, `wait-for-frame-completion-before-queueing`) y el procedimiento para revertir.

## Evidencia de validación y CI
- `test -f "01 - Core del Sistema/01_2_hardware_y_graficos_intel_i915.md"` → OK (y archivo anterior eliminado).
- `rg -n "01\.2 - Hardware" .` → 0 coincidencias en todo el repo.
- `make vault-validate` → 69 notas analizadas, 564 wikilinks auditados, 0 advertencias, 0 errores críticos.
- CI de GitHub (`d8e5028`): 4/4 checks en verde (`ShellCheck`, `Validación del Vault`, `Idempotencia de Onboarding`, `Tests de secretos (age)`).
