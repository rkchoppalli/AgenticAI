# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is a learning and experimentation repository for an Agentic AI course. It serves as a workspace for exploring LLM APIs, RAG pipelines, and AI agent patterns using Python.

## Environment Setup

The project uses a Conda environment named `venv_chopps` (Python 3.13).

```bash
# Create environment from file
conda env create -f environment.yaml

# Activate environment
conda activate venv_chopps

# Install all pip packages
pip install -r req_pip_ff.txt
```

## Common Commands

```bash
# Launch Jupyter Lab for notebook work
jupyter lab

# Run tests
pytest

# Run a single test file
pytest path/to/test_file.py

# Run a single test
pytest path/to/test_file.py::test_function_name

# Lint
flake8 .
pylint <module>

# Format code
black .
```

## Key Libraries Available

The environment includes a full AI/ML stack:

**LLM APIs**
- `anthropic` (0.40.0) — Anthropic Claude SDK
- `openai` (1.56.2) — OpenAI SDK

**RAG / Agent Frameworks**
- `llama-index` (0.12.2) with integrations for OpenAI, Anthropic, and HuggingFace LLMs
- `llama-index-embeddings-huggingface` — local embeddings via HuggingFace
- `llama-parse` (0.5.16) — document parsing for RAG pipelines
- `sentence-transformers` (3.3.1) — semantic similarity and embeddings

**Deep Learning**
- `torch` (2.0.1)
- `tensorflow` / `tensorflow-macos` (2.13.0)
- `transformers` (4.46.3) — HuggingFace model hub

**Data Science**
- `numpy`, `pandas`, `scikit-learn`, `scipy`
- `matplotlib`, `seaborn`, `plotly`

**Document Processing**
- `pypdf` — PDF reading
- `beautifulsoup4` / `scrapy` — web scraping
- `boto3` — AWS S3 access

**Storage / Infra**
- `SQLAlchemy` — SQL ORM
- `aiosqlite` / `aiofiles` — async file/DB operations
- `Flask` — lightweight web server if needed

## Architecture Intent

This repo is structured as a series of Jupyter notebooks and Python scripts exploring agentic AI patterns. Typical patterns used in this space:

- **RAG pipelines**: Load documents → chunk → embed → store in vector index → query with LLM (LlamaIndex is the primary framework for this)
- **Agents**: LLM + tool use via `llama-index-agent-openai` or Anthropic tool-use API directly
- **Multi-modal**: `llama-index-multi-modal-llms-openai` for image + text workflows
- **Embeddings**: HuggingFace local models (`llama-index-embeddings-huggingface`) or OpenAI embeddings

When building with the Anthropic SDK, use `anthropic.Anthropic()` for sync or `anthropic.AsyncAnthropic()` for async. The LlamaIndex Anthropic integration (`llama-index-llms-anthropic`) wraps this for use within LlamaIndex pipelines.
