# AGENTS.md - Guide for AI Coding Agents

Coding guidelines for the AscendSkills repository.

## Repository Overview

A focused **AI for Science knowledge base repository** for Huawei Ascend NPU development, structured around the `ai-for-science` skill set.

**Primary Skills:** `ai4s-main`, `ai4s-profiling`, `ai4s-basic`, `boltz2`, `boltzgen`, `deepfri`, `deepfri-tf-npu`, `diffsbdd`, `generator`, `goedel-prover`, `oligoformer`, `proteinbert`, `ascend-tf-community`, `tf-to-pytorch`

---

## Build/Test/Validate Commands

```bash
# Validate all skills
python3 scripts/validate_skills.py

# Validate a specific skill
python3 scripts/validate_skills.py | grep -A 3 "models/boltz2/"

# Quick checks
head -20 ai4s-main/SKILL.md
grep "^name:" models/goedel-prover/SKILL.md
```

**CI/CD:** `.github/workflows/validate-skills.yml` runs on push to `main`/`feat/**` and PRs.

---

## Repository Structure

```text
AscendSkills/
├── ai4s-main/                      # Main routing skill
├── ai4s-profiling/                 # Profiling workflow
├── models/                         # Model-specific skills
└── tf-framework/                   # TensorFlow-related skills
├── scripts/validate_skills.py      # Validation script
└── .claude-plugin/marketplace.json # Plugin registry
```

---

## Code Style Guidelines

### SKILL.md Format

```yaml
---
name: ai-for-science-example
description: Clear description (>=20 chars)
keywords:
    - ai-for-science
    - ascend
---

# Skill Title

## Quick Start
Brief examples...
```

**Rules:**
- This repository keeps the `ai-for-science-` prefix for grouped AI4S skills.
- `description` should be a single-line scalar for compatibility with `scripts/validate_skills.py`.
- Keep core workflow in `SKILL.md`; put detailed notes in `references/`.
- Use relative links for internal documents.

### Python Scripts

```python
#!/usr/bin/env python3

def main() -> int:
    return 0
```

### Shell Scripts

```bash
#!/bin/bash
set -e
readonly DIR="$(cd "$(dirname "$0")" && pwd)"
```

---

## Naming Conventions

| Element | Convention | Example |
|---------|------------|---------|
| Root skill directories | `lowercase-with-hyphens` | `ai4s-main` |
| Nested model directories | `lowercase-with-hyphens` | `goedel-prover` |
| Nested skill names | `ai-for-science-*` | `ai-for-science-goedel-prover` |
| Scripts | `kebab-case.sh` / `snake_case.py` | `check_tf_npu_env.py` |
| References | `lowercase-with-hyphens.md` | `runtime-checklist.md` |

---

## Validation Checklist

Before submitting:

- [ ] `python3 scripts/validate_skills.py` passes
- [ ] All internal Markdown links resolve
- [ ] Grouped AI4S skill `name` fields keep the `ai-for-science-` prefix
- [ ] `marketplace.json` and `README.md` reflect new skills
