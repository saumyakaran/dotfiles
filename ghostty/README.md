# Ghostty Setup

1. **Install Ghostty**
   Follow the official installation instructions: [https://ghostty.org](https://ghostty.org)

2. **Deploy via Stow**
   This repo uses `.stowrc` with `--target=~/.config`. Run:

```bash
cd dotfiles
stow ghostty
```

This creates:

```bash
~/.config/ghostty/config -> dotfiles/ghostty/config
```

3. **macOS users**
   Ghostty does not use `~/.config` by default on macOS. You’ll need a one-time bridge linking
   `~/Library/Application\ Support/com.mitchellh.ghostty/config` to `~/.config/ghostty/config`.

See the [README](../README) for details.

3. **Fonts**

For best results, install a Nerd Font such as [JetBrainsMono Nerd Font](https://github.com/ryanoasis/nerd-fonts/releases).
This ensures proper rendering of icons and glyphs.

4. **Themes**

This setup uses the built-in [Nord](https://www.nordtheme.com/) theme (light/dark follows macOS).
You can switch themes in the config file (`ghostty +list-themes` shows what's built in).
