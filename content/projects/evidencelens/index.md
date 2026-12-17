---
title: "EvidenceLens: Document Intelligence Platform"
date: 2026-12-17
summary: "A RAG platform that answers questions from PDFs with page-level citations, then verifies every citation and claim."
tags:
  - RAG
tech_stack:
  - Python
  - FastAPI
  - Streamlit
  - ChromaDB
  - LiteLLM
links:
  - type: github
    url: https://github.com/ayan84956-source/EvidenceLens
    label: View on GitHub
featured: true
---

Turns PDFs into searchable knowledge (PyMuPDF, FastEmbed, ChromaDB) and answers questions with page-level citations through a FastAPI backend and a Streamlit dashboard. A verification layer checks every citation, extracts individual claims, and judges whether the cited evidence supports, partly supports, contradicts, or fails to support each claim. Each answer is scored on citation accuracy, claim support rate, and evidence coverage.
