# Repository Update Status (2026-03-24)

## Objective
Consolidate all recently added prompt assets into an easy-to-follow update map so maintainers can onboard, review, and apply them quickly.

## What is now updated
### 1) Model-family prompts
- OpenAI GPT-5.2 (Deep Reasoning)
- Anthropic Claude 4 (Long-Context Analysis)
- Google Gemini 2.5 Pro (Multimodal Strategy)
- DeepSeek Reasoner (Cost-Efficient Thinking)
- Mistral Codestral (Software Delivery)
- xAI Grok (Realtime + Debate)
- Cohere Command A (Enterprise RAG + Tools)

### 2) Maintenance and governance prompts
- GPT Codex (Repository Maintainer)
- GPT Codex (Project Curator Lite)

### 3) Mobile-first prompts
- Universal Mobile Chatbot (Explanation-First)
- Universal Mobile Chatbot (Precision Evidence Mode)

### 4) Set coverage (indexed)
- SET_GPT_Codex.md
- SET_Project_Curator_Lite.md
- SET_Model_Family_Benchmark_Pack.md
- SET_Universal_Mobile_Chatbot.md

### 5) Operational docs
- BACKLOG_SNAPSHOT_2026-03-24.md
- MODEL_FAMILY_PROMPT_ROADMAP_2026-03-24.md
- PROMPT_SHOWCASE_MOBILE_2026-03-24.md

## How to apply updates (maintainer quick flow)
1. Open `sets/SETS_INDEX.md`.
2. Pick a set based on goal (maintenance, model benchmark, mobile usage).
3. Open target set file and copy the referenced prompt file(s).
4. Run metadata validator before commit.

## Verification commands
- `python3 scripts/validate_metadata.py`
- `python3 -m py_compile scripts/validate_metadata.py`
- `git status --short`
