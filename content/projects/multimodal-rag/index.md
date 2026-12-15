---
title: "Multimodal RAG Pipeline"
date: 2026-11-05
summary: "Answers questions from PDFs that contain text, tables, charts and images, and cites page numbers."
tags:
  - RAG
tech_stack:
  - Ollama
  - ChromaDB
  - Llama 3.2
links:
  - type: github
    url: https://github.com/ayan84956-source/RAG
    label: View on GitHub
featured: true
---

Answers questions from PDFs that contain text, tables, charts and images. Splits each PDF into text, tables and images, reads text inside images with OCR, retrieves the 5 closest chunks and cites page numbers.
