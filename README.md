# dotfiles

```bash
cd ~/dev

git clone git@github.com:ayrock-dev/dotfiles

cd dotfiles

./install
```

## Layered config

Set `DOTFILES_PROFILE` to `personal` or `work` in `~/.secrets`. `./install` then runs `./layer-config`, which merges layer files anywhere under `home/` into one generated file before stowing:

```
NAME.base[.EXT]       required; tracked; shared by every machine
NAME.<profile>[.EXT]  optional; tracked; personal or work only
NAME.local[.EXT]      optional; untracked; this machine only
        ↓ later layers win
NAME[.EXT]            generated; must be gitignored
```

| Extension | Merge |
|---|---|
| `.json` | deep merge with `jq`; arrays are replaced |
| `.yaml`, `.yml`, `.toml`, `.ini` | deep merge with `yq`; arrays are replaced and comments dropped |
| `.conf` or none | lines joined in order; only for tools where later keys win |

- Stow skips layer and `.keep` files; only the generated file is linked.
- `NAME[.EXT].keep` lists top-level keys, one per line, that the tool writes to the generated file at runtime. Their current values survive regeneration; layers still win.
- `layer-config` stops before writing anything if a layer has no base, a format is unsupported, a layer is invalid, or a generated file is tracked or not ignored by git.
- Run `./layer-config [personal|work]` after editing a layer.
