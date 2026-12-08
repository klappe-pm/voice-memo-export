# Contributing

Thank you for helping improve Voice Memo Export. Open an issue to discuss a change before writing a large pull request, so the effort goes where it will be merged. The [development notes](docs/DEVELOPMENT.md) cover the project structure. Everyone taking part is expected to follow the [Code of Conduct](CODE_OF_CONDUCT.md).

## Setup

```bash
git clone https://github.com/klappe-pm/voice-memo-export && cd voice-memo-export && python3 -m venv .venv && . .venv/bin/activate && pip install -e ".[dev,transcribe,llm]"
```

## Tests

Run the suite before every commit.

```bash
pytest
```

```bash
pytest --cov=vmea
```

## Guidelines

- Python 3.11 or newer. The package is in `src/vmea` and the tests are in `tests/`.
- Type check with `mypy src/vmea`. The mypy configuration in `pyproject.toml` is strict.
- Lint with `ruff check src/vmea`. The line length is 100.
- Keep the LLM prompts in `src/vmea/prompts/cleanup_instructions.md` in step with the behavior the README describes.
- Never commit a secret, credential, `.env` file or personal recording. Test data must be synthetic.

## Pull Requests

Keep each pull request to one change, describe what it does and how you tested it, and make sure `pytest`, `mypy src/vmea` and `ruff check src/vmea` pass. Add a line under Unreleased in [CHANGELOG.md](CHANGELOG.md) for any user-visible change.

## License

By contributing, you agree that your contributions are licensed under the MIT license in [LICENSE](LICENSE).
