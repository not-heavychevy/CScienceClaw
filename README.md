<p align="center">
  <img src="assets/banner.png" alt="ScienceClaw — Math, CS, and Data Science Research Gateway" width="800" />
</p>

<p align="center">
  <strong>An AI research colleague for mathematics, computer science, and data science.</strong>
</p>

---

## Why this fork

ScienceClaw is now focused on a narrower, more coherent domain:

- **Mathematics**: theorem reading, symbolic manipulation, LaTeX-first workflows
- **Computer science**: arXiv/DBLP/OpenReview literature work, code artifacts, conference paper workflows
- **Data science**: datasets, benchmarks, evaluation protocols, notebooks, and reproducibility

The platform layer still comes from [OpenClaw](https://github.com/openclaw/openclaw): agent sessions, tool use, memory, sub-agents, and the gateway runtime remain intact. What changes here is the **research domain bundle**: skills, MCP setup, prompts, and defaults are trimmed around math/CS/data workflows instead of “all sciences.”

## Core Focus

### 1. Paper + Code + Benchmark workflows

The product is optimized for technical literature work where papers are tied to code, datasets, and benchmarks:

- arXiv, DBLP, OpenAlex, Semantic Scholar, Crossref search
- conference-aware writing and review flows for NeurIPS, ICML, ICLR, ACL, CVPR, SIGIR, KDD, CHI, and related venues
- benchmark and artifact verification rather than citation-only summaries

### 2. Math and technical reading

The bundled `arxiv-latex-mcp` server keeps equation-heavy papers usable:

- pull flattened LaTeX source from arXiv
- inspect abstracts, sections, and derivations
- preserve notation fidelity in downstream reasoning and summaries

### 3. Reproducible quantitative work

The retained skill bundle emphasizes:

- symbolic math and numerical methods
- statistics, ML, and model evaluation
- notebook and experiment hygiene
- code-centric research workflows and technical writing

## In Scope

- Mathematics and formal methods
- Computer science research and engineering
- Machine learning, NLP, IR, CV, and systems papers
- Data science, analytics, visualization, and reproducibility
- Adjacent quantitative methods: optimization, numerical analysis, scientific computing, statistics

## Out of Scope

This fork no longer targets broad scientific coverage across biomedicine, chemistry, genomics, clinical research, environmental science, materials science, economics, psychology, or policy research. Those integrations, skills, and setup defaults are intentionally removed or de-prioritized.

## Included Research Stack

Representative bundled skills now center on:

- literature and metadata: `arxiv-search`, `dblp-search`, `openalex-search`, `crossref-search`, `semantic-scholar`
- math and quantitative methods: `sympy`, `sympy-math`, `math-computation`, `linear-solvers`, `nonlinear-solvers`, `numerical-integration`, `numerical-stability`
- data and ML: `scipy-analysis`, `statsmodels`, `statsmodels-stats`, `statistics`, `scikit-learn`, `scikit-learn-ml`, `polars`, `plotly`, `matplotlib`, `seaborn`
- research engineering: `code-science`, `coding-agent`, `paper-analysis`, `paper-writing`, `review-writing`, `venue-templates`
- ScienceClaw core workflows: `scienceclaw-retrieval`, `scienceclaw-qa`, `scienceclaw-reasoning`, `scienceclaw-ie`, `scienceclaw-summarization`, `scienceclaw-verification`

## Quick Start

```bash
git clone https://github.com/beita6969/ScienceClaw.git
cd ScienceClaw

# Install Node, Python stack, curated MCP support, and bundled skills
chmod +x setup.sh && ./setup.sh

# Then onboard / run
npx openclaw onboard
npx openclaw gateway
```

### Default setup goals

`setup.sh` now prepares a math/CS/data-science stack:

- Node + pnpm + OpenClaw runtime
- Python scientific and notebook packages
- academic MCP tooling relevant to technical literature
- workspace-local bundled skills under `~/clawd/skills`

## Project Structure

```text
ScienceClaw/
├── SCIENCE.md      # domain protocol for math / CS / data science research
├── skills/         # bundled skill definitions
├── mcp-servers/    # bundled MCP servers (arXiv LaTeX server retained)
├── src/            # OpenClaw runtime, agents, skills, memory, gateway
├── ui/             # web UI
├── extensions/     # plugin system
├── deploy/         # Docker / Fly / Podman configs
└── docs/           # platform and workflow docs
```

## Contact

mingdazhang@ieee.org

## License

MIT — see [LICENSE](LICENSE).
