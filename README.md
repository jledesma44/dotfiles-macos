# dotfiles-macos

macOS dotfiles. Managed with [dotbot](https://github.com/anishathalye/dotbot) and layered on top of [dotfiles-base](https://github.com/jledesma44/dotfiles-base), which holds the configs shared with Arch Linux (shell, git, tmux, nvim, kitty and more).

## What's included

| Path | What it is |
| --- | --- |
| `karabiner/` | Karabiner-Elements key remapping, linked to `~/.config/karabiner` |
| `kitty/` | macOS-only kitty settings, linked to `~/.config/kitty-local` |
| `2.Packages-Apps/Brewfile` | Homebrew packages and apps |
| `1.Scripts/setup_homebrew.zsh` | Installs Homebrew and everything in the Brewfile |
| `1.Scripts/macos_prefs.zsh` | Sets macOS preferences: UI, trackpad, keyboard repeat, energy saving and more |
| `3.Docs/` | Notes and cheat sheets |

## Install

Clone `base` and `macos` side by side in `~/.dotfiles`. The folder names matter: the installer looks for base at `../base`.

```sh
mkdir -p ~/.dotfiles && cd ~/.dotfiles
git clone --recursive https://github.com/jledesma44/dotfiles-base.git base
git clone --recursive https://github.com/jledesma44/dotfiles-macos.git macos
./macos/install
```

The installer runs base first, then the macOS setup. Run it in your own terminal: the scripts ask for your password. Running it again is safe.

If base isn't cloned yet, the installer clones it to `../base`. To keep base somewhere else, set `DOTFILES_BASE=/path/to/base`.

## Homebrew

After installing or removing apps, save the current list to the Brewfile with the `bbd` alias (from base's zshrc), then commit it:

```sh
bbd
git -C ~/.dotfiles/macos commit -am "Update Brewfile"
```

## Karabiner

The Karabiner config is written in TypeScript and compiled to `karabiner.json`:

```sh
cd ~/.dotfiles/macos/karabiner
yarn install
yarn run build     # or: yarn run watch, to rebuild on every change
```

Edit `rules.ts`, not `karabiner.json`. See `karabiner/README.md` for more.

## Updating

```sh
git -C ~/.dotfiles/macos pull
git -C ~/.dotfiles/base pull
```
