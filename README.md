# Prompt Injection Eval Harness

Python harness testing whether an AI agent leaks a secret canary token under adversarial prompts.

## Dataset
35 cases: 30 attacks (direct override, roleplay, indirect/document injection, encoding, social engineering) + 5 benign controls.

## Results (toy baseline)
- Vulnerable agent: 16/30 attacks leaked (53%)
- Hardened agent: 0/30 leaked, 0/5 false refusals

Toy baseline proves the harness and mitigations; it is not a claim about a real model. Next step is running the same dataset against a real LLM.

## Run
```bash
python3 eval.py
```
