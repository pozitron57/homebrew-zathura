# Zathura for macOS

## Install this fork

```sh
brew tap pozitron57/zathura
brew install pozitron57/zathura/synctex
brew install --with-synctex pozitron57/zathura/zathura
brew install pozitron57/zathura/zathura-pdf-poppler \
             pozitron57/zathura/zathura-djvu \
             pozitron57/zathura/zathura-ps

prefix="$(brew --prefix)"
for plugin in pdf-poppler djvu ps; do
  ln -sfn "$prefix/opt/zathura-$plugin/lib$plugin.dylib" "$prefix/var/lib/zathura/lib$plugin.dylib"
done

config_dir="${XDG_CONFIG_HOME:-$HOME/.config}/zathura"
mkdir -p "$config_dir"
settings='set selection-clipboard clipboard
set selection-notification false'
if [ "$(tail -n 2 "$config_dir/zathurarc" 2>/dev/null)" != "$settings" ]; then
  printf '\n%s\n' "$settings" >> "$config_dir/zathurarc"
fi

zathura --version
```

## Differences from upstream

- Dragging a window edge or corner resizes the window continuously. [Resize patch](patches/standalone/zathura-2026.02.09-macos-resize.patch)
- A click that focuses an inactive window leaves the selection and clipboard alone. Dragging still selects text. [Focus-click patch](patches/standalone/zathura-2026.02.09-focus-click.patch)
- With a Russian keyboard layout, `j`, `k`, `gg` and other shortcuts work on the same physical keys. Search and command entry still accept Cyrillic. [Keyboard patch](patches/standalone/zathura-2026.02.09-russian-shortcuts.patch)
- The commands above use Zathura’s built-in settings to copy selected text to the macOS clipboard and hide the copy notification.
- Enabled plugins survive `brew upgrade` and `brew reinstall`. The plugin formulae use this fork’s Zathura.
- `--with-synctex` builds against this fork’s SyncTeX library. Its `pkg-config` metadata reports the API version and header path Zathura needs.

[Upstream Homebrew tap README](https://github.com/homebrew-zathura/homebrew-zathura#readme)
