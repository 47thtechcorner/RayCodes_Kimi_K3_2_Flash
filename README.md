# Kimi K3.2 Flash — Prompt-Based Document & Dashboard Evaluation

![Context](https://img.shields.io/badge/Context-1M_Tokens-00e5ff)
![Agentic](https://img.shields.io/badge/AA--Briefcase-1747_Elo-ffd400)
![Coding](https://img.shields.io/badge/Kimi_Coding_Bench-74.0-10b981)
![Mode](https://img.shields.io/badge/Mode-Prompt--Based_Online-3b82f6)

> **Kimi K3.2 Flash** is Moonshot AI's fast, cost-efficient multimodal model featuring a 1M-token context window, native text, image, and video inputs, and tunable reasoning effort (`Low`, `High`, `Max`). This repository bundles authentic real-world documents and beginner-friendly prompts to test how well it turns dense reports into interactive HTML decision dashboards.
>
> 📺 **Watch the full walkthrough**: https://youtu.be/CBOsUS9aGPs

---

## 📊 Production Test Workflows

| Workflow | Capability Tested | Input Artifact | Expected Deliverable |
| :--- | :--- | :--- | :--- |
| **Company Risk Spotter** | Finds hidden business risks in financial filings | Annual company report with dense financial tables | Interactive HTML dashboard with risk meter |
| **AI Workforce Reviewer** | Challenges plans to replace support staff | Government AI risk playbook for generative tools | Boardroom HTML dashboard with GO/NO-GO toggle |
| **EU Law Launch Checker** | Turns complex hiring laws into launch steps | Official European AI regulation legal document | Compliance HTML dashboard with readiness meter |

---

## 🚀 Online Quick Start

Kimi K3.2 Flash is available online today (API and open weights are scheduled for release in the coming weeks):

1. Open [Kimi.ai](https://www.kimi.ai/), **Kimi Work**, or **Kimi Code** (`/model` command).
2. Select **Kimi K3.2 Flash** and start a **fresh conversation** for each test.
3. Keep the reasoning effort setting consistent across runs (`High` is recommended for balanced dashboard generation).
4. Upload the corresponding document from the `inputs/` folder and paste one of the prompts below.

---

## 📋 Agent Review Prompts

### 1. NVIDIA Business Risk Dashboard
Upload the NVIDIA annual report from the `inputs/` folder and paste:

```text
Imagine you are helping someone understand whether NVIDIA is a strong business. Read this report and explain its biggest opportunities and risks in simple language. Find five important facts that support its growth, five things that could go wrong, and any numbers that deserve closer attention. Then create a detailed, professional HTML dashboard with a risk meter, growth indicators, financial highlights, and a clear final verdict. Make it visually attractive, with charts and colour-coded sections. Use only information from the report.
```

### 2. AI Workforce Replacement Boardroom Dashboard
Upload the NIST Generative AI Profile from the `inputs/` folder and paste:

```text
A company wants to use AI to replace some of its customer-support team. Imagine you are reviewing this plan before the company spends money. Explain the benefits, hidden costs, possible failures and risks to customers. Show what could happen on a normal day and during a serious AI failure. Finally, create a detailed HTML decision dashboard for the company's board. Include a benefit-versus-risk comparison, a failure scenario flow, a cost checklist, and a clear GO / NO-GO recommendation with reasons. Keep the language beginner-friendly and make the dashboard interactive where useful.
```

### 3. EU AI Act Hiring Assistant Compliance Dashboard
Upload the EU AI Act regulation from the `inputs/` folder and paste:

```text
A small company wants to launch an AI hiring assistant in Europe. Explain what it must check before launching, using simple language. Identify the important rules, what the company needs to prepare, which mistakes could cause trouble, and what questions it should ask a legal expert. Then create a detailed HTML compliance dashboard with a launch-readiness meter, a step-by-step checklist, risk categories, deadlines where stated in the law, and a section showing what still needs human legal review. Make it easy for a beginner to understand.
```

---

## 💡 Practical Use Cases

- 🛡️ **Whole-Repo Ingestion**: Drop multi-folder codebases into a 1M-token prompt without vector databases or RAG chunking.
- 🎥 **Native Video Reasoning**: Feed raw `.mp4` screen recordings directly for UI debugging and step-by-step analysis.
- ⚡ **Low-Cost Caching Loops**: Re-read massive static codebases or manuals at `$0.006 / 1M` cached input tokens.
- 📊 **Executive HTML Dashboards**: Convert dense financial filings, risk frameworks, and regulations into interactive browser views.
- 🤝 **Pro + Flash Swarms**: Pair Kimi K3.1 Pro as an orchestrator with parallel K3.2 Flash worker subagents.

---

## 🗺️ Future Roadmap

- 🔑 **Public API Integration**: Add automated batch runner once the official Kimi API endpoint goes live.
- 📦 **Open-Weights Local Testing**: Benchmark local quantization footprints and memory requirements upon weights release.
- 🎞️ **Multimodal Video Stress Tests**: Add raw `.mp4` screen-recording debugging tasks alongside document workflows.
- 📏 **Verbosity Guardrails**: Compare `Low`, `High`, and `Max` reasoning token budgets side by side.

