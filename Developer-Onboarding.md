# Developer Onboarding

## Welcome

This guide helps new contributors get oriented in the **RepoLens** repository. The project is built with general-purpose tools and standard languages, containing **41 modules** across **62 files**.

## Repository Structure

The top-level directory is organized as follows:

| Directory | Purpose |
|-----------|---------|
| `src/core` | Project files |
| `src/analyzers` | Project files |
| `src/ai` | Project files |
| `src/docs` | Project files |
| `src/publishers` | Project files |
| `src/renderers` | Project files |
| `src/delivery` | Project files |
| `src/utils` | Project files |

## Technology Stack

| Category | Technologies |
|----------|-------------|
| Frameworks | Not detected |
| Languages | Not detected |
| Build Tools | Not detected |

## Largest Modules

These are the primary modules by file count — good starting points for understanding the system:

| Module | Files | Description |
|--------|-------|-------------|
| `tests` | 15 | Test infrastructure |
| `src` | 8 | Core application module |
| `src/ai/document-plan.js` | 1 | Core application module |
| `src/ai/generate-sections.js` | 1 | Core application module |
| `src/ai/prompts.js` | 1 | Core application module |
| `src/ai/provider.js` | 1 | Core application module |
| `src/analyzers/context-builder.js` | 1 | User interface components |
| `src/analyzers/dependency-graph.js` | 1 | Code analysis and inference |
| `src/analyzers/domain-inference.js` | 1 | Code analysis and inference |
| `src/analyzers/drift-detector.js` | 1 | Code analysis and inference |

## Getting Started

1. Clone the repository and install dependencies
2. Review the top-level directories above to understand the project layout
3. Start with the largest modules listed above — they contain the core functionality
4. Check for a `README.md` or `CONTRIBUTING.md` file for project-specific setup instructions

---

*This onboarding guide is generated deterministically. Enable AI enhancement (`REPOLENS_AI_ENABLED=true`) for a narrative-style guide with tips and common pitfalls.*