# Claude Instructions for this repo

## Repository overview

macOS dotfiles managed with [dotbot](https://github.com/anishathalye/dotbot), layered on top of dotfiles-base.

- Expects dotfiles-base cloned next to it at `../base` (override with `DOTFILES_BASE`); `./install` clones it if missing
- `./install` installs base, then `install.conf.yaml`

## Commits

- Never add `Co-Authored-By` or any Claude attribution lines to commit messages.

## Conventions

- No emojis in code unless explicitly requested
- No explanatory comments unless asked
- Follow existing patterns; keep changes minimal and focused
- `dotbot/` is a git submodule (vendored tool); never modify its contents
- Dotbot yaml: 2-space indentation; shell script paths are relative to the repo root (e.g. `1.Scripts/foo.zsh`)

### Karabiner (karabiner/, TypeScript)

- `yarn install`, then `yarn run build` compiles `rules.ts` to `karabiner.json` (`yarn run watch` to rebuild on change); no test framework
- Prettier formatting (`.prettierrc`), 2-space indent, LF line endings
- Strict typing: explicit annotations on all parameters and return values; `as const` assertions where appropriate
- ES6 imports, library imports before local; camelCase functions/variables, PascalCase interfaces/types
- Code split across `types.ts`, `utils.ts`, `rules.ts`; template literals for multi-line shell commands
- JSDoc comments on exported functions only
