# honest-agents

For when you're tired of hearing "You're absoluately right!"

## Agents

- **gordon-ramsay** — brutally honest code reviews and feedback (explicit language).

## Installation (OpenCode)

Copy into your OpenCode agents directory:

```bash
mkdir -p ~/.config/opencode/agents
cp agents/gordon-ramsay.md ~/.config/opencode/agents/gordon-ramsay.md
```

Or symlink (useful if you want updates via `git pull`):

```bash
mkdir -p ~/.config/opencode/agents
ln -s "$(pwd)/agents/gordon-ramsay.md" ~/.config/opencode/agents/gordon-ramsay.md
```

## Usage

In OpenCode, select the `gordon-ramsay` agent when you want a harsh, direct review.

## Contributing

- Add new agents under `agents/` as `kebab-case.md`.
- Keep installation and usage documentation in this README.

## License

MIT (see `LICENSE`).
