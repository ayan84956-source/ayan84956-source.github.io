---
title: ''
summary: ''
date: 2026-12-15
type: landing

sections:
  - block: dev-hero
    id: hero
    content:
      username: me
      greeting: "Hi, I'm"
      show_status: true
      show_scroll_indicator: true
      typewriter:
        enable: true
        prefix: "I build"
        strings:
          - "GitLab AI agents"
          - "resume-screening agents"
          - "RAG systems"
          - "AI assistants"
        type_speed: 70
        delete_speed: 40
        pause_time: 2500
      cta_buttons:
        - text: View projects
          url: "#projects"
          icon: arrow-down
        - text: Get in touch
          url: "#contact"
          icon: envelope
    design:
      style: centered
      avatar_shape: circle
      animations: true
      background:
        color:
          light: "#fafafa"
          dark: "#0a0a0f"
      spacing:
        padding: ["6rem", "0", "4rem", "0"]

  - block: portfolio
    id: projects
    content:
      title: "Projects"
      count: 0
      filters:
        folders:
          - projects
      buttons:
        - name: All
          tag: '*'
        - name: GitLab Agents
          tag: GitLab Agents
        - name: Resume Screening
          tag: Resume Screening
        - name: RAG
          tag: RAG
        - name: Assistant
          tag: Assistant
      default_button_index: 0
    design:
      columns: 3
      background:
        color:
          light: "#ffffff"
          dark: "#0d0d12"
      spacing:
        padding: ["4rem", "0", "4rem", "0"]

  - block: tech-stack
    id: skills
    content:
      title: "Skills"
      categories:
        - name: Languages
          items:
            - name: Java
              icon: devicon/java
            - name: Python
              icon: devicon/python
            - name: C/C++
              icon: devicon/cplusplus
            - name: PostgreSQL
              icon: devicon/postgresql
            - name: MySQL
              icon: devicon/mysql
            - name: SQLite
              icon: devicon/sqlite
        - name: Frameworks
          items:
            - name: LangChain
            - name: CrewAI
            - name: Streamlit
              icon: devicon/streamlit
            - name: Flask
              icon: devicon/flask
            - name: Ollama
            - name: Groq API
            - name: ChromaDB
            - name: pytest
              icon: devicon/pytest
        - name: Developer tools
          items:
            - name: Git
              icon: devicon/git
            - name: GitLab (API, webhooks)
              icon: devicon/gitlab
            - name: Hugging Face
              icon: devicon/huggingface
            - name: VS Code
              icon: devicon/vscode
            - name: Visual Studio
              icon: devicon/visualstudio
            - name: Command Prompt
            - name: Google Cloud
              icon: devicon/googlecloud
        - name: Libraries
          items:
            - name: PyTorch
              icon: devicon/pytorch
            - name: pandas
              icon: devicon/pandas
            - name: NumPy
              icon: devicon/numpy
            - name: Matplotlib
              icon: devicon/matplotlib
            - name: Pillow
            - name: pypdf
            - name: Docling
    design:
      style: grid
      show_levels: false
      background:
        color:
          light: "#f5f5f5"
          dark: "#08080c"
      spacing:
        padding: ["4rem", "0", "4rem", "0"]

  - block: resume-experience
    id: experience
    content:
      title: Experience
      date_format: Jan 2006
      items:
        - title: AI/ML Intern
          company: SolGuruz
          company_url: ''
          company_logo: ''
          location: Ashram Road, Ahmedabad, Gujarat
          date_start: '2026-09-01'
          date_end: ''
          description: |2-
            Built Groq LLM programs (text, database and voice) and explored vector databases (Chroma, Elasticsearch, pgvector), agentic AI, evaluation, CrewAI and MCP servers, then applied them to build several end-to-end systems (see Projects).
    design:
      columns: '1'
      background:
        color:
          light: "#ffffff"
          dark: "#0d0d12"
      spacing:
        padding: ["4rem", "0", "4rem", "0"]

  - block: resume-experience
    id: education
    content:
      title: Education
      date_format: Jan 2006
      items:
        - title: B.Tech, Information Technology
          company: RAI University
          company_url: ''
          company_logo: ''
          location: Saroda, Ahmedabad, Gujarat
          date_start: '2025-01-01'
          date_end: '2028-12-31'
          description: |2-
            Pursuing (2025 – 2028).
        - title: Diploma, Information Technology
          company: LJ University
          company_url: ''
          company_logo: ''
          location: S-G Highway, Ahmedabad, Gujarat
          date_start: '2021-01-01'
          date_end: '2024-12-31'
          description: |2-
            Completed 2024.
    design:
      columns: '1'
      background:
        color:
          light: "#f5f5f5"
          dark: "#08080c"
      spacing:
        padding: ["4rem", "0", "4rem", "0"]

  - block: contact-info
    id: contact
    content:
      title: Contact
      email: ayan84956@gmail.com
      phone: "+919106393929"
      autolink: true
    design:
      columns: '1'
      background:
        color:
          light: "#ffffff"
          dark: "#0d0d12"
      spacing:
        padding: ["4rem", "0", "6rem", "0"]
---
