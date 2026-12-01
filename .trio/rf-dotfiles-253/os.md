# OS report · rf-dotfiles / HR-CLAVIS#253

## Resultado
- **PR:** https://github.com/robert-flo/rf-dotfiles/pull/190 (MERGED)
- **Head:** `3a5ecf952ff6fd1bfff28b4a79bf324c8bbc55ed`
- **Merge SHA:** `a0d399eca75c123cd9328033a579f990bae4039b` (squash)
- **Merge Danger:** Door two-way / Blast Radius Low → auto-merge OK

## Cambio
- `run_onchange_after_60-zen-containers.sh.tmpl`: si `RF_ZEN_HOME` no está definida, usa `/home/omarchy/.config/zen` cuando hay `profiles.ini` o `*.Default*`; si no, `$HOME/.zen`. Parser de `profiles.ini` prioriza `[Install*]` (`Locked=1`) sobre `[Profile*] Default=1`.
- `scripts/tests/test-zen-webapps.sh`: checks XDG, `[Install*]`, override, `XDG_CONFIG_HOME` custom; aísla `XDG_CONFIG_HOME` del host.

## Evidence (Proof)
```
bash scripts/tests/test-zen-webapps.sh
… 19 passed, 0 failed
shellcheck scripts/tests/test-zen-webapps.sh → OK
shellcheck (script 60 renderizado) → OK
```
- Repo sin `.github/workflows`; `statusCheckRollup` vacío, `mergeStateStatus: CLEAN`, `MERGEABLE`.
- code-review: Standards sin hard violations; Spec alineado con #253 tras tests extra.

## Notas
- Contaminación accidental del Zen real en un test temprano (antes de aislar XDG): restaurado; backup `containers.json.bak-20261201-0759`; línea en `/z-home-repos/CAMBIOS.md`.
