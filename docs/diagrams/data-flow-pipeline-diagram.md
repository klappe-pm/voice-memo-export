# Data Flow Pipeline Diagram
## Summary
This diagram explains how memo data flows through VMEA: source files are parsed by `parser.py`, native transcripts (`tsrp`, then `plist`) are read first, and Whisper runs when `force_transcribe_all` is set or no native transcript exists, optional LLM enrichment is applied via `cleanup.py`, and final markdown/audio outputs are written by `writer.py` and tracked in `state.py`.

```mermaid
flowchart TB
    subgraph Input["Input Sources (discovery.py)"]
        VM[("Voice Memos<br/>~/Library/Group Containers/")]
        M4A[".m4a audio files"]
        COMP[".composition/manifest.plist"]
        VM --> M4A
        VM --> COMP
    end

    subgraph Parse["Parsing (parser.py)"]
        PARSER["parse_memo()<br/>Extract MemoMetadata"]
        TSRP["extract_tsrp_atom()"]
        PLIST["extract_transcript_from_plist()"]
        META["MemoMetadata"]
        M4A --> PARSER
        COMP --> PARSER
        M4A --> TSRP
        COMP --> PLIST
        TSRP --> META
        PLIST --> META
        PARSER --> META
    end

    subgraph Transcribe["Transcription (transcribe.py)"]
        NATIVE{"force_transcribe_all or<br/>no native transcript?"}
        WHISPER["transcribe_if_needed()<br/>Whisper Speech-to-Text"]
        TRANS["Transcript Text"]
        META --> NATIVE
        NATIVE -->|Yes| WHISPER
        NATIVE -->|No| TRANS
        WHISPER --> TRANS
    end

    subgraph LLM["LLM Enhancement (cleanup.py)"]
        TITLE["generate_filename_title()"]
        CLEANUP["cleanup_transcript() /<br/>cascade_cleanup_transcript()"]
        TAKEAWAY["generate_key_takeaways()"]
        DOMAIN["generate_domains()"]
        SUMMARY["generate_summary()"]
        TRANS --> TITLE
        TRANS --> CLEANUP
        TRANS --> TAKEAWAY
        TRANS --> DOMAIN
        CLEANUP --> SUMMARY
    end

    subgraph Output["Output (writer.py + state.py)"]
        WRITE["write_note()"]
        MD["Markdown Note<br/>YYYY-MM-DD-XX-title.md"]
        AUDIO["Audio File<br/>(copy/symlink/app-link)"]
        STATE[("StateStore<br/>.vmea-state.jsonl")]
        TITLE --> WRITE
        CLEANUP --> WRITE
        TAKEAWAY --> WRITE
        DOMAIN --> WRITE
        SUMMARY --> WRITE
        WRITE --> MD
        WRITE --> AUDIO
        MD --> STATE
    end

```
