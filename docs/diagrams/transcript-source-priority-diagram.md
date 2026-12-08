# Transcript Source Priority Diagram
## Summary
This diagram shows how transcript sources are chosen. `transcript_source_priority` (default `"both"`) decides which native source is read: the `tsrp` atom (iOS 18+ and macOS 15+) first, then `manifest.plist` (iOS 17+) when no `tsrp` text is found. Whisper runs when `force_transcribe_all` is set (the default) or when no native transcript exists and `transcribe_missing` is set. Whisper text is kept as its own tier, and it replaces the native text as the working transcript that the LLM steps use.

```mermaid
flowchart LR
    CONFIG["transcript_source_priority<br/>(both by default)"] --> TSRP["extract_tsrp_atom()<br/>tsrp atom in .m4a"]
    CONFIG --> PLIST["extract_transcript_from_plist()<br/>manifest.plist"]
    TSRP -->|"1st"| NATIVE["native_transcript"]
    PLIST -->|"2nd, when no tsrp text"| NATIVE
    WHISPER["transcribe_if_needed()<br/>OpenAI Whisper"] -->|"force_transcribe_all, or no native transcript"| WTIER["whisper_transcript"]
    NATIVE --> WORK["transcript<br/>(working copy for LLM steps)"]
    WTIER -->|"replaces working copy"| WORK
```
