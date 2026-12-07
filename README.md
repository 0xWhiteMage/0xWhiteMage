# thewhitemage.

<p align="center">
  <strong>Founder & builder · Local AI · Model efficiency · Creative technology</strong>
  <br>
  Creative director turned AI builder. I come from design, not computer science — I taught myself the engineering to build the tools I wanted to exist.
</p>

<p align="center">
  <a href="https://0xwhitemage.github.io/"><img src="https://img.shields.io/badge/Website-0xwhitemage.github.io-111111?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Website"></a>
  <a href="https://x.com/0xWhiteMage"><img src="https://img.shields.io/badge/X-@0xWhiteMage-000000?style=for-the-badge&logo=x&logoColor=white" alt="X"></a>
  <a href="https://huggingface.co/0xWhiteMage"><img src="https://img.shields.io/badge/Hugging%20Face-Models%20%26%20Weights-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" alt="Hugging Face"></a>
  <a href="https://modelscope.ai/organization/WhiteMage"><img src="https://img.shields.io/badge/ModelScope-Models%20%26%20Weights-2563EB?style=for-the-badge" alt="ModelScope"></a>
  <a href="https://ko-fi.com/0xwhitemage"><img src="https://img.shields.io/badge/Ko--fi-Support%20the%20work-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white" alt="Ko-fi"></a>
  <a href="mailto:mage@kearugalabs.com"><img src="https://img.shields.io/badge/Email-mage%40kearugalabs.com-444444?style=for-the-badge&logo=maildotru&logoColor=white" alt="Email"></a>
</p>

---

## Background

I started on the creative side. I founded and ran a motion design studio as creative director for over ten years, leading work from brief to delivery. I also worked as an adjunct educator, focusing on storytelling and motion graphics.

The pivot came from the work itself. The tools I wanted for creative and agent workflows didn't exist in a form I could own, inspect and run locally, so I started building them. That path led to Tameru, and now to Kearuga Labs.

I have no formal computer science background — the engineering here is self-taught, and the design background is what shapes it: systems built to be usable, honest about what they measure, and practical to run yourself.

---

I work across the AI stack — from model weights and quantisation to inference engines, agent systems and creative tools.

My interests lie in getting more out of less: preserving model capability at lower precision, making inference faster on accessible hardware, and building systems that let AI agents work more effectively.

I'm currently building **Kearuga Labs**, an AI studio exploring local AI infrastructure, model optimisation and creative technology.

I enjoy connecting disciplines, questioning established approaches and building things that are useful beyond the experiment itself.

> AI should enable everyone. That starts with being able to run it yourself.

---

## Flagship project

<p align="center">
  <a href="https://github.com/0xWhiteMage/tameru-compaction-system">
    <img src="https://raw.githubusercontent.com/0xWhiteMage/tameru-compaction-system/main/assets/header.png" alt="Tameru — deterministic context compaction for AI agents" width="100%">
  </a>
</p>

### [Tameru (ためる)](https://github.com/0xWhiteMage/tameru-compaction-system)

**Deterministic, query-aware context compaction for long-running AI agents. Local, fail-open and recoverable.**

I founded Tameru and continue to lead its direction and development. It is the largest project I have founded to date, built in the open with contributions, testing, feedback and research from the wider community. The project recognises contributors and security reporters in its changelog, and its repository documents the work, decisions and acknowledgements behind each release.

Rather than relying on a model to rewrite history, Tameru's default path selects useful source spans against the task at hand. The result is auditable, reproducible and recoverable.

<p>
  <a href="https://github.com/0xWhiteMage/tameru-compaction-system/releases/tag/v1.10.0"><img src="https://img.shields.io/badge/version-v1.10.0-blue?style=flat-square" alt="Tameru version 1.10.0"></a>
  <a href="https://github.com/0xWhiteMage/tameru-compaction-system"><img src="https://img.shields.io/github/stars/0xWhiteMage/tameru-compaction-system?style=flat-square&logo=github&label=stars" alt="GitHub stars"></a>
  <a href="https://github.com/0xWhiteMage/tameru-compaction-system/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-Apache--2.0-blue?style=flat-square" alt="Apache 2.0 licence"></a>
  <a href="https://github.com/0xWhiteMage/tameru-compaction-system"><img src="https://img.shields.io/badge/core-Python%20standard%20library-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python standard library"></a>
</p>

**What makes it different**

- **Deterministic by default** — the same input produces the same extract; no model call is required in the default path.
- **Query-aware** — selection responds to what the agent is trying to accomplish, not just the shape or length of the input.
- **Fail-open** — ambiguous, malformed or low-value cases return the original rather than risk damaging context.
- **Recoverable** — removed material can be traced back to its original source when recovery storage is enabled.
- **Harness-agnostic** — a standalone Python engine, CLI and transcript adapter, with integrations kept separate.

**Published project measurements**

On the project's published 16-task comparison corpus, the website reports 80.2% mean character savings, all 25 required strings retained, zero planted forbidden-string leaks and a 5.05 ms median wall time. The v1.10.0 release records 3,032 passing tests and five published security advisories fixed. These are project-maintained measurements, not an independent evaluation; see the repository for methodology and limitations.

**Tameru integrations**

- [Hermes Tameru Plugin](https://github.com/0xWhiteMage/hermes-tameru-plugin) — pins, adaptive compaction, Keep and Restore, Artifact Trail and a Desktop panel.
- [DeepSeek Harness Tameru Plugin](https://github.com/0xWhiteMage/dsh-tameru-plugin) — a separate harness integration under development.

[Explore Tameru](https://github.com/0xWhiteMage/tameru-compaction-system) · [Project notes](https://0xwhitemage.github.io/work/tameru-compaction-system.html)

---

## More projects I've built and helped develop

The projects below reflect work I have founded, led or directly developed. Their scope and contributors vary; each repository contains its own technical history, acknowledgements and attribution.

### Models & local inference

| Project | What it explores |
|---|---|
| [Qwen3.8-27B Kearuga](https://github.com/0xWhiteMage/qwen3.8-27b-kearuga-sglang-dgx-spark-dflash2) | A fine-tuned target model and matching DFlash 2 drafter, with a serving stack built for a single NVIDIA DGX Spark. |
| [ThinkingCap Kearuga EXL3](https://github.com/0xWhiteMage/thinkingcap-qwen3.8-27b-exl3-tandemllm) | EXL3 quantisation focused on model fidelity and practical local inference. |

### Creative technology

| Project | What it explores |
|---|---|
| [MiniMax H3 ComfyUI Pack](https://github.com/0xWhiteMage/Minimax-H3_ComfyUI-SageAttention-Spectrum) | Ready-to-import text-to-video, image-to-video and reference-to-video workflows, wired for SageAttention and Spectrum. |

---

## Open-source contributions & collaborations

A selection of upstream engineering work and integration contributions.

| Project | Contributions |
|---|---|
| [TandemLLM / TandemEngine](https://github.com/TandemLLM/TandemEngine) | **Merged:** [#143](https://github.com/TandemLLM/TandemEngine/pull/143) — GGUF quantisation coverage and Triton kernels; [#144](https://github.com/TandemLLM/TandemEngine/pull/144) — Ada (SM89) kernels and architecture-aware dispatch. **Open:** [#155](https://github.com/TandemLLM/TandemEngine/pull/155) — Ada decode and verification optimisation; [#160](https://github.com/TandemLLM/TandemEngine/pull/160) — Ada prefill optimisation. |
| [Hermes Agent](https://github.com/NousResearch/hermes-agent) | **Hermes Desktop:** Implemented secure remote audio/video streaming, with gateway authentication kept in the Electron main process, credential-free renderer URLs, byte-range playback and media endpoint protections. Merged as [#86836](https://github.com/NousResearch/hermes-agent/pull/86836) (salvaged from [#83347](https://github.com/NousResearch/hermes-agent/pull/83347)). **Tameru integration:** Built and maintain the [Tameru Hermes plugin](https://github.com/0xWhiteMage/hermes-tameru-plugin). Four merged catalogue updates: [#94102](https://github.com/NousResearch/hermes-agent/pull/94102) (v1.4.1), [#138238](https://github.com/NousResearch/hermes-agent/pull/138238) (v1.5.0), [#149336](https://github.com/NousResearch/hermes-agent/pull/149336) (v1.6.0), [#153033](https://github.com/NousResearch/hermes-agent/pull/153033) (v1.9.1). **Open:** [#160516](https://github.com/NousResearch/hermes-agent/pull/160516) — catalogue update for the plugin's independent v0.1.0 release line. |

---

## Current interests

- **Model efficiency** — quantisation, mixed precision, speculative decoding, drafter optimisation and model fidelity.
- **Local inference** — hardware-aware serving, GPU memory, KV-cache efficiency and native inference engines.
- **Agent systems** — context engineering, compaction, memory, orchestration and reliable long-running workflows.
- **Creative AI** — local image and video generation, ComfyUI pipelines and creative automation.

## Tools & technologies

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white" alt="CUDA">
  <img src="https://img.shields.io/badge/SGLang-444444?style=flat-square" alt="SGLang">
  <img src="https://img.shields.io/badge/ComfyUI-222222?style=flat-square" alt="ComfyUI">
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux">
</p>

---

<p align="center">
  <sub>Exploring the space between what AI can do and what we can make possible.</sub>
  <br>
  <sub>For collaborations and enquiries: <a href="mailto:mage@kearugalabs.com">mage@kearugalabs.com</a></sub>
</p>
