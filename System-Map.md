# 🏗️ System Map

> What is this? This visual diagram shows how different parts of your codebase connect to each other. Arrows indicate dependencies (which modules use which).

Showing: 30 modules and 0 relationships

---

## Architecture Diagram

```
┌─────────────────────────────────────────────────────────────┐
│              🏗️  SYSTEM ARCHITECTURE MAP                    │
└─────────────────────────────────────────────────────────────┘

⚙️  CORE LOGIC
│
├── config-schema.js (1 file)
├── config.js (1 file)
├── diff.js (1 file)
└── scan.js (1 file)
│
📋  BUSINESS LOGIC
│
├── render.js (1 file)
├── renderAnalysis.js (1 file)
├── renderDiff.js (1 file)
└── renderMap.js (1 file)
│
🔌  INTEGRATION
│
├── comment.js (1 file)
├── confluence.js (1 file)
├── github-wiki.js (1 file)
├── index.js (1 file)
├── markdown.js (1 file)
├── notion.js (1 file)
└── publish.js (1 file)
│
✅  TESTING
│
└── tests (15 files)
│
📦  OTHER
│
├── src (8 files)
├── document-plan.js (1 file)
├── generate-sections.js (1 file)
├── prompts.js (1 file)
├── provider.js (1 file)
├── context-builder.js (1 file)
├── dependency-graph.js (1 file)
├── domain-inference.js (1 file)
├── drift-detector.js (1 file)
├── flow-inference.js (1 file)
├── graphql-analyzer.js (1 file)
├── typescript-analyzer.js (1 file)
├── generate-doc-set.js (1 file)
└── write-doc-set.js (1 file)
│

Legend:
  →  depends on / uses
  ╌→ tests
```
