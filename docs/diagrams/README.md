# Architecture Diagrams

Mermaid diagrams showing how VMEA's modules and data structures fit together. Each file includes a summary and a Mermaid code block. The diagrams set no colors, so they render in light and dark themes.

## Diagram Files

| Diagram | What it shows |
|---------|--------------|
| [Export Sequence Diagram](export-sequence-diagram.md) | End-to-end runtime sequence of `vmea export`, including `export_memo()` |
| [Data Flow Pipeline Diagram](data-flow-pipeline-diagram.md) | How data flows from source files through parsing, transcription, LLM and output |
| [Export Decision Flowchart](export-decision-flowchart.md) | Branching logic: state checks, Whisper, single vs. cascade LLM, audio modes |
| [Core Data Model Class Diagram](core-data-model-class-diagram.md) | Key data structures (`MemoMetadata`, `StateStore`, `VMEAConfig`, StrEnum configs) |
| [Transcript Source Priority Diagram](transcript-source-priority-diagram.md) | Which transcript source is read, and when Whisper runs |

## Related Documentation

- [Configuration](../CONFIGURATION.md): all config options
- [Use Cases](../USE_CASES.md): how the LLM pipeline works
- [Development](../DEVELOPMENT.md): project structure and architecture overview
