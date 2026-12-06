<p align="center">
  <img src="./assets/banner.svg" alt="Rohit | AI & ML Systems Researcher // Developer // Hacker" width="100%"/>
</p>

# Hi, I'm Rohit 👋

**Independent AI & ML Systems Researcher** · B.E. Computer Science & Engineering, Chandigarh University (2026)

I work on systems design, AI/ML research, and the occasional hardware project, mostly around making large models cheaper to serve and harder to fool.

**Focus:** LLM serving (routing, KV-cache reuse, model cascades) · AI-agent & virtualization security · multimodal grounding & hallucination benchmarks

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

## 🖥️ Featured: [hyperpath](https://github.com/Rohit16204/hyperpath)

**Attack paths, ransomware blast radius and verified fix plans for VMware vSphere / ESXi.** It reads a vCenter through VMware's official pyVmomi SDK (read-only), resolves *effective* privileges using vSphere's precedence rules, and turns them into takeover and ransomware capabilities. That includes the AD ↔ vSphere loop where console access to a domain-controller VM means owning vCenter.

- Shows **who can become vCenter admin who shouldn't**, hop by hop, and **how many VMs each principal could encrypt or delete**
- **Minimum-cut fix plan** mapped back to real permission assignments and **re-verified** after every change (in the demo, 3 removals cut all 20 paths)
- 10 ESXi checks aimed at the hypervisor-ransomware playbook (`execInstalledOnly`, lockdown, SSH, syslog…) plus a BloodHound OpenGraph export

`Python` · `pyVmomi` · `graph min-cut` · `hypothesis` · CI end-to-end against **VMware vcsim**


## 🔑 Featured: [jwt-security-analyzer](https://github.com/Rohit16204/jwt-security-analyzer)

**An auditor for JSON Web Tokens that works with or without the key.** Without a key it statically audits the header, claims and structure; with a key it verifies the signature and catches the attacks people actually ship.

- Flags `alg=none` (and mixed-case bypasses), missing/over-long expiry, header-injection vectors (`jwk`/`jku`/`x5u`, `kid` traversal & SQLi), secrets leaked into the payload, and default/example signing secrets
- Verifies **HS/RS/PS/ES/EdDSA** signatures and detects **RS/ES→HS algorithm confusion** (CVE-2016-5431) — a forged HMAC token that validates against the public key
- Severity-ranked findings with fixes + a 0–100 score; outputs text, JSON, HTML and **SARIF**; ships a CLI, a GitHub Action, and a **[client-side browser demo](https://rohit16204.github.io/jwt-security-analyzer/)** that never uploads the token

`Python` · `cryptography` (RSA/EC/EdDSA) · stdlib-only core · `pytest` · CI on 3.9–3.13

## 🛡️ Featured: [agentward](https://github.com/Rohit16204/agentward)

**A security scanner for the thing that configures your AI coding agent.** An agent's own config is an attack surface — MCP servers run code and feed results back into the model, `settings.json` can auto-approve tools, hooks run shell on every event, and `CLAUDE.md`/`AGENTS.md`/skills are loaded as trusted instructions. agentward audits all of it statically.

- Catches **prompt-injection** in instruction files (ignore-previous, disable-safety, hide-from-user, exfiltrate-secrets, spoofed "system" blocks, invisible/bidi chars), **risky MCP servers** (unpinned `npx -y`, `bash -c` launchers, remote endpoints), **dangerous permissions** (`bypassPermissions`, `Bash(*)`, auto-enabled MCP), **insecure hooks** (pipe-to-shell, base64-exec, `rm -rf`), and **leaked secrets**
- Posture score + A–F grade, with severity, file/line and a fix per finding; outputs text, JSON, **SARIF** and HTML; ships a CLI, a GitHub Action, and a **[client-side browser demo](https://rohit16204.github.io/agentward/)**
- The anti-ECC: where big harnesses bury a scanner inside thousands of files, this is one small, dependency-free, auditable tool that runs in CI

`Python` · stdlib-only · `pytest` · CI on 3.9–3.13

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
