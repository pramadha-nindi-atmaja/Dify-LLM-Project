# ⚡ Dify LLM Project

<p align="center">
  <img src="./images/GitHub_README_if.png" width="800" alt="Dify LLM Banner"/>
</p>

<p align="center">
  <a href="https://cloud.dify.ai">🌐 Dify Cloud</a> ·
  <a href="https://docs.dify.ai/getting-started/install-self-hosted">Self-host</a> ·
  <a href="https://docs.dify.ai">Docs</a> ·
  <a href="https://dify.ai/pricing">Pricing</a>
</p>

---

## 🚀 About the Project

**Dify LLM** is an open-source platform for building and managing **AI applications** powered by Large Language Models.  
It provides a user-friendly interface and flexible tools for creating workflows, integrating APIs, and deploying intelligent apps in minutes.

Think of it as **“Notion + ChatGPT + Workflow Builder”** for AI developers.

---

## 🧠 Core Features

✅ **Visual AI Workflows** – Easily build & test AI-powered pipelines.  
✅ **Multi-Model Support** – GPT, Claude, Mistral, Llama, and many others.  
✅ **Prompt IDE** – Craft, test, and optimize your prompts visually.  
✅ **RAG Pipeline** – Integrate your documents (PDF, PPT, etc.) into context-aware AI.  
✅ **Agent Framework** – Extend capabilities with 50+ built-in tools (Google, DALL·E, WolframAlpha).  
✅ **LLMOps Dashboard** – Track, analyze, and fine-tune model performance.  
✅ **Full API Access** – Use Dify as a backend for your custom applications.

---

## ⚙️ Quick Start (Docker)

Make sure your machine meets the following requirements:

- **CPU:** 2+ Cores  
- **RAM:** 4GB+  
- **Tools:** [Docker](https://docs.docker.com/get-docker/) & [Docker Compose](https://docs.docker.com/compose/install/)

Then run:

```bash
git clone https://github.com/pramadha-nindi-atmaja/dify-LLM.git
cd dify-LLM/docker
cp .env.example .env
docker compose up -d
