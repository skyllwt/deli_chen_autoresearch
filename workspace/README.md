# Deli Chen · AutoResearch — Local Research Workspace

A complete local mirror + analysis of Deli Chen's (DeepSeek) **AutoResearch** project:
his autonomous-research-agent framework, the paper-writing skill group, and the four
survey papers it generated. Plus an independent critical evaluation.

## 👉 Start here
Open **`index.html`** in a browser — a single, self-contained spring-themed visualization
covering the person, the story, the framework, the skill group, all four papers (with
links to the local PDFs), production metrics, his own quotes, and a critical review.

## Contents

```
workspace/
├── index.html                 # ← Main deliverable (visualization + critique)
├── critique.md                # Independent critical evaluation (sub-agent)
├── papers/                    # Original PDFs (downloaded from the source site)
│   ├── auto_research_survey.pdf        (#1 Autonomous Research Agents, 64p)
│   ├── continual_learning_survey.pdf   (#2 Continual Learning, 70p)
│   ├── long_horizon_survey.pdf         (#3 Long-Horizon Decision-Making, 58p)
│   ├── self_play_survey.pdf            (#4 Self-Play, 75p)
│   └── text/                  # Full extracted plain text of each PDF (pdftotext -layout)
└── pages/                     # Original source web pages (downloaded)
    ├── paper.html             # Papers index + production statistics
    ├── framework.html         # The Deli_AutoResearch protocol / full SKILL.md
    ├── homepage.html          # victorchen96.github.io personal page
    └── skill/paper-writing.html  # The 5 sub-skill paper-writing pipeline
```

## Sources
- https://victorchen96.github.io/auto_research/paper.html (entry point)
- https://victorchen96.github.io/auto_research/framework.html
- https://victorchen96.github.io/auto_research/skill/paper-writing.html
- https://victorchen96.github.io/ (personal homepage)
- News/blog coverage: 36Kr, Tencent News (腾讯新闻), Digg, X @victor207755822

## Key facts
- 4 LLM-agent-generated surveys, ~265 pages, ~1,150 citations total.
- ~99% AI-written (DeepSeek-V4-Pro text + GPT-Image-2 figures); a self-described
  *personal interest project*, not a peer-reviewed academic paper.
- "Peer-review" scores (8.5–8.6/10) are produced by the framework's own multi-persona
  LLM review simulation — **not** real venue review.

See `critique.md` and the critique section of `index.html` for caveats and analysis.
