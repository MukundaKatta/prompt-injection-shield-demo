---
title: Prompt Injection Shield Live Scanner
emoji: 🛡️
colorFrom: red
colorTo: indigo
sdk: streamlit
sdk_version: 1.40.0
app_file: app.py
pinned: false
license: mit
short_description: Paste retrieved text, see prompt-injection + vector-poison signals fire in real time
tags:
  - llm
  - rag
  - security
  - guardrails
  - prompt-injection
---

# Prompt Injection Shield Live Scanner

Interactive demo of two zero-dependency Python libraries that scan retrieved text before it reaches your LLM:

- [`prompt-injection-shield-py`](https://pypi.org/project/prompt-injection-shield-py/) — small-rule scanner for instruction overrides, system-prompt impersonation, tool-call hijack, URL exfil, and secret patterns
- [`vector-poison-score`](https://pypi.org/project/vector-poison-score/) — heuristic poison score (oversize, secrets, link clusters, mixed-language anomalies) for retrieved chunks

## Companion artifacts

- **Preprint** [Zenodo DOI 10.5281/zenodo.20057056](https://doi.org/10.5281/zenodo.20057056) (CC BY 4.0)
- **GitHub Action** [MukundaKatta/rag-guardrails-action](https://github.com/MukundaKatta/rag-guardrails-action)
- **JS siblings** [`@mukundakatta/prompt-injection-shield`](https://www.npmjs.com/package/@mukundakatta/prompt-injection-shield), [`@mukundakatta/vector-poison-score`](https://www.npmjs.com/package/@mukundakatta/vector-poison-score)

## License

MIT
