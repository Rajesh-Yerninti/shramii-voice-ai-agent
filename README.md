# Voice AI Agent — repair visit confirmation

This is a mock-data text-simulation prototype for the internship assignment.

## Deliverables
- [Complete source code, requirements, test cases, SQL, JSONL data, documentation and local evidence (ZIP)](Shramii_Voice_AI_Assignment.zip)
- [Three-minute demo video (MP4)](Shramii_Voice_AI_Demo.mp4)
- [Integration design (PDF)](integration_design.pdf)
- [14 passing LangGraph tests](test_results.txt)
- [Synthetic training examples (JSONL)](training_examples.jsonl)
- Local [success](local_trace_success.json) and [failure](local_trace_failure.json) traces. These are local evidence, not hosted LangSmith share links.

Extract the ZIP, open its `shramii-voice-ai/README.md` and follow the instructions:
```sh
python -m pip install -r requirements.txt
python agent.py
python -m unittest -v
```

The deterministic LangChain/LangGraph baseline was tested; the optional live Ollama path and live PostgreSQL/MongoDB integrations require local verification. Hosted LangSmith share links are pending. No real customer information or real phone calls are included. AI coding assistance was used as permitted.
