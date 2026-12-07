# ses

[shpool](https://github.com/shell-pool/shpool) session picker with fzf.

| Path | What | Installed as (symlink) |
|---|---|---|
| `ses` | the picker and CLI (`ses -h`) | `~/bin/ses` |
| `completions/ses` | bash completion | `~/.local/share/bash-completion/completions/ses` |
| `systemd/ses-watchdog.service` | user unit running `ses --watchdog` | `~/.config/systemd/user/ses-watchdog.service` |

Requires bash, shpool, fzf (>= 0.74 for the tree view's focus handling), jq, curl.

<img width="1318" height="424" alt="image" src="https://github.com/user-attachments/assets/351f9166-b41a-4754-9a47-ee51c96810a2" />

