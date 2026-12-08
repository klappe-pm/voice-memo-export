# Export Sequence Diagram
## Summary
This diagram shows the end-to-end runtime sequence of `vmea export`, including memo discovery, state checks, transcript extraction/transcription, LLM enrichment, note writing, and state recording. The `export_memo()` function encapsulates the per-memo pipeline and is called directly by `export`, `watch`, and `retry-failed`.

```mermaid
sequenceDiagram
    participant User
    participant CLI as CLI (export)
    participant Discovery
    participant ExportMemo as export_memo()
    participant Parser
    participant Whisper
    participant Ollama as Ollama (cleanup.py)
    participant Writer
    participant State as StateStore

        Note over User,State: Initialization
        User->>CLI: vmea export [--dry-run] [--force] [--memo-id]
        CLI->>Discovery: find_source_path()
        Discovery-->>CLI: Voice Memos folder
        CLI->>Discovery: discover_memos()
        Discovery-->>CLI: List of MemoPairs
        CLI->>CLI: _prepare_llm(config)
        CLI-->>CLI: (llm_enabled, models, use_cascade)
    
    loop For each MemoPair
        CLI->>ExportMemo: export_memo(memo_pair, config, ...)

            Note over ExportMemo,State: State Check
            ExportMemo->>State: compute_source_hash(audio, composition)
            ExportMemo->>State: should_export(memo_id, hash)
            State-->>ExportMemo: (yes/no, reason)
        
        alt Should export (or --force)
                Note over ExportMemo,Parser: Parse
                ExportMemo->>Parser: parse_memo(audio, composition, memo_id, priority)
                Parser-->>ExportMemo: MemoMetadata
            
            alt force_transcribe_all, or no transcript and transcribe_missing
                    Note over ExportMemo,Whisper: Transcription
                    ExportMemo->>Whisper: transcribe_if_needed()
                    Whisper-->>ExportMemo: transcript text + source
            end
            
            alt LLM enabled & has transcript
                    Note over ExportMemo,Ollama: LLM Enhancement
                    ExportMemo->>Ollama: generate_filename_title()
                    Ollama-->>ExportMemo: "project-kickoff"
                    ExportMemo->>Ollama: cleanup_transcript() or cascade_cleanup_transcript()
                    Ollama-->>ExportMemo: revised transcript
                    ExportMemo->>Ollama: generate_key_takeaways()
                    Ollama-->>ExportMemo: 5 takeaways
                    ExportMemo->>Ollama: generate_domains()
                    Ollama-->>ExportMemo: DomainResult(domain, sub_domain)
                    ExportMemo->>Ollama: generate_summary()
                    Ollama-->>ExportMemo: summary text
            end
            
                Note over ExportMemo,State: Output
                ExportMemo->>Writer: write_note()
                Writer-->>ExportMemo: (note_path, audio_path)
                ExportMemo->>State: record_export()
        end

        ExportMemo-->>CLI: "created" | "skipped" | "failed"
    end
    
    CLI-->>User: Summary (created/skipped/failed)
```
