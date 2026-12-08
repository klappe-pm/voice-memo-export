<h1 align="center">Voice Memo Export</h1>

<p align="center">
  Export Apple Voice Memos to Markdown notes with AI transcription.
</p>

<p align="center">
  <a href="https://www.python.org/downloads/"><img src="https://img.shields.io/badge/python-3.11%2B-5aa9ff?style=flat-square&labelColor=162233" alt="Python 3.11 or newer"></a>
  <a href="https://github.com/klappe-pm/voice-memo-export/blob/main/LICENSE"><img src="https://img.shields.io/github/license/klappe-pm/voice-memo-export?style=flat-square&color=3ddc84&labelColor=162233&label=license" alt="MIT license"></a>
  <a href="https://www.apple.com/macos/"><img src="https://img.shields.io/badge/macOS-13%2B-5aa9ff?style=flat-square&labelColor=162233" alt="macOS 13 or later"></a>
</p>

<p align="center">
  <a href="#installation">Installation</a> ·
  <a href="#quick-start">Quick Start</a> ·
  <a href="#how-it-works">How It Works</a> ·
  <a href="#commands">Commands</a> ·
  <a href="#configuration">Configuration</a> ·
  <a href="#documentation">Documentation</a> ·
  <a href="#contributing">Contributing</a>
</p>

---

Voice Memos keeps each recording as audio. Turning a memo into a note you can search and link means copying it out by hand, and the transcript iOS makes is hard to reuse.

Voice Memo Export (`vmea`) writes each memo to a markdown file with YAML frontmatter, transcripts, a summary and key takeaways. It keeps the original audio, transcribes memos with Whisper and can clean up transcripts with a local model in Ollama. To read the transcripts iOS already makes, without exporting anything, see [memotext](https://github.com/klappe-pm/memotext).

## Highlights

- **Markdown notes.** Each memo becomes a note with YAML frontmatter, a summary and key takeaways.
- **Three transcript tiers.** The cascade (LLM), Whisper and original (iOS) transcripts are kept in separate sections.
- **Whisper transcription.** Runs locally with OpenAI Whisper. It is on for every memo by default.
- **LLM enhancement.** Ollama cleans up the transcript, generates a filename title, key takeaways, a summary and a domain and sub-domain.
- **Cascade mode.** Runs several models in order, each refining the output of the one before.
- **Editable instructions.** The cleanup prompt is a Markdown file you can change without touching code.
- **Smart naming.** Files are named `YYYY-MM-DD-XX-descriptive-title.md`.
- **Flexible audio.** Copy the audio, symlink it, link back to the source file or open the memo in the Voice Memos app.
- **Watch mode and daemon.** Exports new memos as they are recorded, in the foreground or as a launchd service.
- **Idempotent.** Re-running skips memos that have not changed, so no duplicates are created.

## Installation

```bash
git clone https://github.com/klappe-pm/voice-memo-export.git
cd voice-memo-export
pip install -e .
```

To add Whisper transcription, install the `transcribe` extra:

```bash
pip install -e ".[transcribe]"
```

### Requirements

- macOS 13 (Ventura) or later
- Python 3.11 or newer
- Full Disk Access for your terminal (System Settings > Privacy & Security)
- Ollama, optional, for LLM features

## Quick Start

```bash
# 1. Initialize configuration
vmea init

# 2. Export all memos
vmea export

# 3. Check system health
vmea doctor
```

`vmea init` asks for the folder where notes are saved and for the Voice Memos source folder. It writes the configuration to `~/.config/vmea/config.toml`.

## How It Works

1. **Discovers** memos in the Voice Memos folder, which iCloud syncs.
2. **Extracts** native iOS transcripts, kept as the "Original Transcript" tier.
3. **Transcribes** audio with Whisper, kept as the "Whisper Transcript" tier.
4. **Enhances** the transcript with a local Ollama model, or a cascade of models. The LLM cleans the text, generates a title, a summary and key takeaways.
5. **Writes** a markdown note with the transcript tiers, summary and YAML frontmatter.
6. **Tracks** state, so later runs only export new or changed memos.

### Transcript Sources

`transcript_source_priority` sets which native source is read. The default, `both`, tries these in order:

| Source | Description | Availability |
|--------|-------------|-------------|
| `tsrp` | Embedded in the `.m4a` file | iOS 18+ / macOS 15+ |
| `plist` | `manifest.plist` in the `.composition` folder | iOS 17+ |
| `whisper` | Generated locally with OpenAI Whisper | Any memo |

With the default `force_transcribe_all = true`, Whisper runs on every memo. Its text is kept as the Whisper tier and becomes the working transcript for the LLM steps. Set `force_transcribe_all = false` to run Whisper only on memos with no native transcript, when `transcribe_missing = true`.

### LLM Processing

When `llm_cleanup_enabled = true`, Ollama performs these steps:

1. **Filename title.** Creates a short descriptive slug for the filename.
2. **Transcript cleanup.** Runs once with a single model, or once per model in cascade mode.
3. **Key takeaways.** Extracts five main points.
4. **Domain categorization.** Assigns a domain and a sub-domain.
5. **Summary.** Writes a 2 to 4 sentence summary, placed under the note title.

Cleanup fixes punctuation, capitalization, paragraph breaks and obvious transcription errors. It applies consistent formatting and can add Obsidian backlinks to key terms. It does not shorten the content, add information, editorialize or change the speaker's meaning. The rules live in `src/vmea/prompts/cleanup_instructions.md`.

### Output Format

Notes are named by date, a two-digit sequence number and a title:

```
2024-03-15-00-project-kickoff-meeting.md
2024-03-15-01-afternoon-standup.md
2024-03-15-02-client-call-notes.md
```

## Commands

### Core

| Command | Description |
|---------|-------------|
| `vmea init` | First-run setup with a folder picker |
| `vmea export` | Export all memos |
| `vmea export --memo-id <id>` | Export a single memo |
| `vmea export --dry-run` | Preview without writing files |
| `vmea export --force` | Re-export even if unchanged |
| `vmea list` | List discovered memos |
| `vmea doctor` | System health check |
| `vmea probe` | Find the Voice Memos audio folder and explain what was found (`--json` for scripts, see [find your recordings](docs/guides/find-your-recordings.md)) |
| `vmea config` | Show the current configuration |
| `vmea shortcut-setup` | Guided setup for the "VMEA Open" shortcut |

### Watch and Daemon

| Command | Description |
|---------|-------------|
| `vmea watch` | Run the filesystem watcher in the foreground |
| `vmea daemon install` | Install the launchd background service |
| `vmea daemon uninstall` | Remove the launchd service |
| `vmea daemon status` | Check the daemon status |
| `vmea retry-failed` | Retry previously failed exports |

### Ollama

| Command | Description |
|---------|-------------|
| `vmea ollama status` | Check the Ollama server status |
| `vmea ollama start` | Start the Ollama server |
| `vmea ollama models` | List available models |
| `vmea ollama select` | Interactively select a model |
| `vmea ollama pull <model>` | Pull a model from the registry |

## Configuration

The config file is `~/.config/vmea/config.toml`. Run `vmea config` to see the values in use.

```toml
# Output settings
output_folder = "~/Documents/Voice Memos"
audio_export_mode = "app-link"  # "copy", "symlink", "source-link" or "app-link"

# Whisper transcription
transcribe_missing = true
force_transcribe_all = true     # Run Whisper on every memo
whisper_model = "base"          # tiny, base, small, medium, large

# LLM cleanup via Ollama
llm_cleanup_enabled = true
ollama_model = "llama3.2:3b"              # Single model
ollama_models = []                         # Cascade mode: ["model1", "model2", "model3"]
ollama_host = "http://localhost:11434"
cleanup_instructions_path = ""             # Custom instructions file (optional)
```

The full list of keys is in [CONFIGURATION.md](docs/CONFIGURATION.md).

### Cascade Mode

Set `ollama_models` to more than one model to run them in order:

```toml
ollama_models = ["llama3.2:3b", "llama3.1:8b", "mistral:7b"]
```

With three models, the stages are:

| Stage | Purpose |
|-------|--------|
| Model 1 | Initial cleanup: punctuation, filler words |
| Model 2 | Revision: clarity, flow, structure |
| Model 3 | Polish: consistency and style |

See [Cascade Mode](docs/GETTING_STARTED.md#cascade-mode) for details.

### Audio Export Modes

| Mode | Behavior |
|------|----------|
| `copy` | Copies the `.m4a` file to `output_folder/Audio/` |
| `symlink` | Creates a symbolic link to the original file |
| `source-link` | Stores the original file path for reference |
| `app-link` | Creates a clickable link that opens the memo in the Voice Memos app (default, no file copy) |

### Whisper Models

| Model | Size |
|-------|------|
| `tiny` | 39 MB |
| `base` | 74 MB |
| `small` | 244 MB |
| `medium` | 769 MB |
| `large` | 1.5 GB |

### Customizing LLM Instructions

Copy the default instruction file, edit it and point `cleanup_instructions_path` at the copy:

```bash
cp src/vmea/prompts/cleanup_instructions.md ~/.config/vmea/
cleanup_instructions_path = "~/.config/vmea/cleanup_instructions.md"
```

See [Customizing LLM Instructions](docs/CUSTOMIZING_LLM_INSTRUCTIONS.md) for details.

## Troubleshooting

**"Voice Memos folder not found"**: open the Voice Memos app to trigger iCloud sync, grant Full Disk Access in System Settings > Privacy & Security, then run `vmea doctor` to see which paths were checked.

**"Whisper not installed"**: run `pip install -e ".[transcribe]"`.

**"Ollama not running"**: run `vmea ollama start`, or `ollama serve`.

More cases are in [TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md).

## Documentation

- [Getting Started](docs/GETTING_STARTED.md): full setup walkthrough
- [Commands](docs/COMMANDS.md) and [Configuration](docs/CONFIGURATION.md): reference
- [Use Cases](docs/USE_CASES.md): how the LLM pipeline is used in practice
- [Customizing LLM Instructions](docs/CUSTOMIZING_LLM_INSTRUCTIONS.md): tailor transcript cleanup
- [Architecture diagrams](docs/diagrams/README.md): modules, data flow and the export sequence
- [Development](docs/DEVELOPMENT.md): project structure and internals

## Contributing

Set up a development environment and run the checks before you open a pull request:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -e ".[dev,transcribe,llm]"

pytest                  # tests
pytest --cov=vmea       # tests with coverage
mypy src/vmea           # type checking
ruff check src/vmea     # linting
```

Read [CONTRIBUTING.md](CONTRIBUTING.md) first. For questions, see [SUPPORT.md](SUPPORT.md).

## Security

Report vulnerabilities privately as described in [SECURITY.md](SECURITY.md), rather than in a public issue.

## License

Voice Memo Export is released under the [MIT License](LICENSE).
