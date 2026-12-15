---
title: "Agent Squad"
date: 2026-12-12
summary: "An orchestrator that coordinates planner, tester, coder and reviewer agents to turn a GitLab issue into one draft merge request."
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
    url: https://github.com/ayan84956-source/Agent-Squad
    label: Agent Squad
featured: true
---

Part of the GitLab AI Agent Suite.

An orchestrator that coordinates planner, tester, coder and reviewer agents to turn a feature request (a GitLab issue) into one draft merge request with no human-written code. Tests are written first, with up to 3 fix attempts and 2 review rounds, and a failure comment if a task cannot pass. Verified on real GitLab through a webhook.
