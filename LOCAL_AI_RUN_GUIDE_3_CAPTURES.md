# Local AI Run Guide — Three Captures

Feed `LOCAL_AI_INPUT_3_CAPTURES.json` or `.txt` to the local model with `LOCAL_AI_PROMPT_3_CAPTURES.txt`. The expected output is one unified report covering all three captures.

Example with Ollama:
```bash
cat LOCAL_AI_INPUT_3_CAPTURES.txt | ollama run llama3.1 "$(cat LOCAL_AI_PROMPT_3_CAPTURES.txt)" > LOCAL_AI_OUTPUT_THREE_CAPTURES.md
```

The raw PCAP files are not present in this workspace. If they become available, rerun the documented Tshark/Suricata commands and replace the extracted input with fresh evidence before final submission.
