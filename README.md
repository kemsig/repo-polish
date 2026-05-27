# Polish-Repo 💎

**Take any messy repository and make it clean, documented, and professional.**

`polish-repo` is a specialized "Skill" (a collection of prompts, playbooks, and assets) designed for AI orchestrators (like Claude) to autonomously audit and improve codebases. It handles everything from secret removal and hygiene to professional documentation and CI/CD setup, following a strict "safe-by-default" policy.

---

## 🤖 For AI Orchestrators (Claude / Gemini / GPT)

If you are an AI agent using this repository:
1.  **Your Entry Point:** Read `SKILL.md`. This is your primary control loop.
2.  **References:** The `references/` directory contains deep-dive playbooks for specific tasks (secrets, documentation, CI/CD).
3.  **Assets:** Use `assets/` for high-quality, stack-specific templates (gitignore, github templates, etc.).
4.  **Audit:** Use `scripts/audit.sh` for a deterministic, read-only snapshot of the target repository.

---

## ✨ Features

- **🔍 Intelligent Audit:** Deterministically detects stack, archetype (Library, App, ML, etc.), and common hygiene issues.
- **🛡️ Security First:** Scans for secrets and PII; provides safe untracking and history-scrubbing guidance.
- **🧹 De-Cluttering:** Tailors `.gitignore` and removes/quarantines build artifacts, local history, and junk files.
- **📝 Documentation:** Generates professional READMEs, LICENSEs, and de-identifies coursework or internal projects for public/portfolio use.
- **⚙️ CI/CD & Hygiene:** Automates GitHub Actions, Dependabot, Pull Request templates, and linting configurations.

---

## 📂 Repository Structure

- `SKILL.md`: The orchestrator's primary instruction set.
- `references/`: Modular playbooks for specific "Polish" phases.
- `assets/`: A library of battle-tested templates for various languages and frameworks.
- `scripts/`: Diagnostic tools including the core `audit.sh`.

---

## 🚀 How to Use

### As a Claude Skill / Project
1.  Add this repository to your **Claude Project** or provide the files to a Claude session.
2.  **Prompt:** *"Use the `polish-repo` skill to audit this repository and suggest improvements."*
3.  Claude will follow the pipeline defined in `SKILL.md`, providing a `POLISH_REPORT.md` before making any changes.

---

## ⚖️ License

Distributed under the MIT License. See `LICENSE` for more information.

---
Created by **kemsig**
