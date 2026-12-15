---
title: "Ticket-to-MR"
date: 2026-12-11
summary: "Turns a single GitLab issue into a spec, code, tests and a draft MR, started automatically by an ai-ready label webhook."
tags:
  - GitLab Agents
tech_stack:
  - Python
  - Ollama
  - GitLab API
  - Flask
  - pytest
links:
  - type: github
    url: https://github.com/ayan84956-source/ticket-to-mr-agent
    label: Ticket-to-MR
featured: true
---

Part of the GitLab AI Agent Suite.

Turns a single GitLab issue into a spec, code, tests and a draft MR, started automatically by an ai-ready label webhook. Runs pytest in an isolated workspace, retries up to 3 fixes, and labels the issue ai-failed if all fail.
