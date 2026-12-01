# OS report · rf-dotfiles-268

## Ticket
[robert-flo/HR-CLAVIS#268](https://github.com/robert-flo/HR-CLAVIS/issues/268) — evitar falsos positivos de 429 en timestamps/duraciones del statusline de agy.

## PR / merge
- PR: https://github.com/robert-flo/rf-dotfiles/pull/192
- Head: `74caa1bbfced4aa626e48d53dcf665b9256ba482`
- Merge Danger: **Door two-way** / **Blast Radius Low** → auto-merge OK
- Merge SHA: `9725a9af50a94331ab702b7ed595b7acd8b882a1`

## Cambio
- `dot_config/agy/executable_statusline.sh`: awk solo cuenta `RESOURCE_EXHAUSTED` / `code 429` / `HTTP 429` / `status[= ]429`.
- `scripts/tests/test-agy-statusline.sh`: regresión con timestamp + `duration=…429ms` → 0 ALERTA #1886.

## Evidence (Proof)
- `bash scripts/tests/test-agy-statusline.sh` → 14 passed, 0 failed
- `shellcheck -S warning` limpio
- `chezmoi apply -S … -- ~/.config/agy/statusline.sh`; `chezmoi diff` = 0
- Contra `~/.gemini/antigravity-cli/cli.log`: amarillo «28 escalaciones pesadas (sin 429)» — sin `ALERTA #1886` (awk nuevo 0; patrón viejo 10 falsos)

## code-review
- Standards: 0 hard violations
- Spec: 0 gaps

## CI
Repo sin workflows; `statusCheckRollup` vacío, `mergeable=MERGEABLE`, `mergeStateStatus=CLEAN`.
