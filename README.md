# ses

Persistent shell sessions over a flaky connection: an fzf picker and small CLI
on top of [shpool](https://github.com/shell-pool/shpool), used over ET
(`et HOST -c ses`).

| Path | What | Installed as (symlink) |
|---|---|---|
| `ses` | the picker and CLI (`ses -h`) | `~/bin/ses` |
| `completions/ses` | bash completion | `~/.local/share/bash-completion/completions/ses` |
| `systemd/ses-watchdog.service` | user unit running `ses --watchdog` | `~/.config/systemd/user/ses-watchdog.service` |

The patched shpool itself lives in the fork [HironTez/shpool](https://github.com/HironTez/shpool)
(branch `restore-terminal-modes`; test helper `tools/engine_check.py` on branch `local-tools`).

Requires bash, shpool, fzf (>= 0.74 for the tree view's focus handling), jq, curl.

<img width="1318" height="424" alt="image" src="https://github.com/user-attachments/assets/351f9166-b41a-4754-9a47-ee51c96810a2" />

