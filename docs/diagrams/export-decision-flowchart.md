# Export Decision Flowchart
## Summary
This flowchart shows the branching logic inside `export_memo()` in `cli.py`, including state-based skip and re-export decisions, Whisper transcription, optional LLM steps (single or cascade), audio export mode handling, and state recording.

```mermaid
flowchart TD
    START(["vmea export"]) --> PREPARE["_prepare_llm(config)"]
    PREPARE --> DISCOVER["discover_memos()"]
    DISCOVER --> LOOP{"More memos?"}

    LOOP -->|Yes| HASH["compute_source_hash()<br/>(chunked file hashing)"]
    HASH --> CHECK["should_export()"]
    CHECK --> SHOULD{"Should export?"}

    SHOULD -->|"No: unchanged or skip_existing"| SKIP["Skip memo"]
    SKIP --> LOOP

    SHOULD -->|"Yes: new, changed or --force"| PARSE["parse_memo()"]
    PARSE --> WHISPER_CHECK{"force_transcribe_all, or no transcript<br/>and transcribe_missing?"}
    WHISPER_CHECK -->|Yes| TRANSCRIBE["transcribe_if_needed()"]
    WHISPER_CHECK -->|No| LLM_CHECK
    TRANSCRIBE --> LLM_CHECK

    LLM_CHECK{"Transcript present<br/>and LLM enabled?"}
    LLM_CHECK -->|Yes| GEN_TITLE["generate_filename_title()"]
    GEN_TITLE --> CASCADE{"Cascade mode?"}
    CASCADE -->|Yes| CASCADE_CLEANUP["cascade_cleanup_transcript()"]
    CASCADE -->|No| SINGLE_CLEANUP["cleanup_transcript()"]
    CASCADE_CLEANUP --> TAKEAWAYS
    SINGLE_CLEANUP --> TAKEAWAYS
    TAKEAWAYS["generate_key_takeaways()"] --> DOMAINS["generate_domains()"]
    DOMAINS --> SUMMARIZE["generate_summary()"]
    SUMMARIZE --> WRITE

    LLM_CHECK -->|No| WRITE["write_note()"]

    WRITE --> AUDIO_MODE{"audio_export_mode?"}
    AUDIO_MODE -->|copy| COPY["Copy audio"]
    AUDIO_MODE -->|symlink| SYM["Symlink audio"]
    AUDIO_MODE -->|source-link| SRC["Record source path"]
    AUDIO_MODE -->|app-link| LINK["Shortcuts link"]

    COPY --> RECORD
    SYM --> RECORD
    SRC --> RECORD
    LINK --> RECORD

    RECORD["record_export()"] --> LOOP

    LOOP -->|No| DONE(["Summary"])
```
