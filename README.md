<p align="center">
  <img src="./assets/banner.svg" alt="Rohit | AI & ML Systems Researcher // Developer // Hacker" width="100%"/>
</p>

# Hi, I'm Rohit 👋

**Independent AI & ML Systems Researcher** · B.E. Computer Science & Engineering, Chandigarh University (2026)

I work on systems design, AI/ML research, and the occasional hardware project, mostly around making large models cheaper to serve and harder to fool.

**Focus:** LLM serving (routing, KV-cache reuse, model cascades) · AI-agent security · multimodal grounding & hallucination benchmarks

---

## ⭐ Featured: [phantomhit](https://github.com/Rohit16204/phantomhit)

**How often does your cache-aware LLM router believe in KV blocks that are already gone?**
A tested discrete-event simulator of prefix-cache-aware routing (SGLang / Dynamo / llm-d style). It measures the *phantom-hit rate*, the share of believed-cached prefix that was already evicted, and fixes it without KV events:

- Naive router ledgers are wrong about **52%** of believed-cached tokens, which costs **+47% p99 TTFT**
- A capacity-aware shadow LRU with `usage.cached_tokens` feedback cuts phantom hits to **0.8%**, with p99 within **2%** of an oracle
- With several router replicas, every KV-event-free approach loses ~⅓ of cache hits. Past one replica, turn on KV events.

`Python` · `discrete-event simulation` · `hypothesis` property tests · CI on 3.10–3.13

## 🛡️ Featured: [winnowgate](https://github.com/Rohit16204/winnowgate)

**A provenance-tracking firewall for AI agents, in Rust.** It sits between an LLM agent and its MCP tools, fingerprints every tool result with winnowing, labels it (confidentiality × integrity), and blocks a tool call when secret data is about to leave or a poisoned web page is choosing the recipient. No changes to the agent needed.

- Leaks of ≥ 96 chars caught **87–94%** of the time through base64, hex, URL-encoding, homoglyphs, zero-width chars, leetspeak and rot13. Canary/regex baselines catch ≤ 10%.
- **0.10%** false positives, thanks to background masking and offset-consistent (BLAST-style) evidence
- Provable guarantee checked by property tests: any copied run ≥ 23 canonical chars is detected

`Rust` · `MCP / JSON-RPC` · `information-flow control` · `proptest` + end-to-end proxy tests


## 📄 Research

| Project | What it is | Links |
|---|---|---|
| **TRIAGE** | Two-tier LLM serving with escalation: route easy requests to a small model, escalate the hard ones | [arXiv:2611.01174](https://arxiv.org/abs/2611.01174) · [Live demo](https://triage-o6q3.onrender.com) · [HF Papers](https://huggingface.co/papers/2611.01174) |
| **IGCA (Zero-Gated Cross-Attention)** | Gated cross-attention architecture | [arXiv:2611.01116](https://arxiv.org/abs/2611.01116) |
| **GIB-15K: The Illusion of Grounding** | Multimodal RAG hallucination benchmark that stress-tests vision-language models under retrieval noise, visual degradation, and cross-modal conflict | Preprint coming soon |

## 🛠️ Other projects

- **ShadowSync**: cross-site tracking / device-fingerprinting privacy-audit simulator
- **prescription-ai**: OCR and entity extraction pipeline for medical prescriptions
- **Earlier coursework**: Solidity tokens (ERC-20 style mint/burn) and an NFT-minting simulation

## 🧰 Tech

`Python` · `Rust` · `PyTorch` · `JavaScript` · `Solidity` · `Linux`

## 🔗 Find me

[ORCID](https://orcid.org/0009-0002-4758-0965) · [arXiv](https://arxiv.org/a/rm_b_1) · [Hugging Face](https://huggingface.co/earlybird-Basav)
