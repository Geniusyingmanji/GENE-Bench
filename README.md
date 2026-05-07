# GENE-bench: Genome-based Evolutionary Lineage Evaluation

**Paper**: *Ideas Have Genomes: Benchmarking Scientific Lineage Reasoning and Evolutionary Idea Generation*

---

## Dataset Organization

This release is organized into three categories:

```
GENE-bench-release/
│
├── gene_exam/                     # [Benchmark] Closed-form lineage reasoning
│   └── questions/                 # 56 task directories (42 main-challenge + 14 calibration)
│       ├── T1-01_contribution_role/instances.json
│       ├── T1-02_genome_field_type/instances.json
│       ├── ...                    # T1 (5 tasks, 125 inst): Genome Abstraction
│       ├── T2-01_five_genome_.../instances.json
│       ├── ...                    # T2 (12 tasks, 313 inst): Inheritance Tracing
│       ├── T3-01_single_step_.../instances.json
│       ├── ...                    # T3 (17 tasks, 409 inst): Evolutionary Reasoning
│       ├── T4-01_genome_consi.../instances.json
│       └── ...                    # T4 (8 tasks, 182 inst): Lineage Verification
│
├── gene_arena/                    # [Benchmark] Lineage-grounded idea generation
│   └── tasks/                     # 50 lineage trace tasks across 11 scientific domains
│       ├── cs_LLMReasoning.json
│       ├── biology_ProteinDesign.json
│       └── ...
│
├── genome_db/                     # [Framework Data] Core genome annotations
│   ├── paper_gene_cards.json      # 2,076 paper genome profiles
│   ├── gene_diffs.json            # 2,063 pairwise GenomeDiff records
│   ├── trace_graphs.json          # 90 directed evolution graphs
│   └── evidence_spans.jsonl       # 23,117 citation context spans
│
├── lineage_traces/                # [Framework Data] Golden lineage traces
│   ├── golden_traces_main.json    # 1,846 CS lineage chains
│   ├── supplementary_noncs_traces.json  # 115 non-CS lineage chains
│   └── scored_edges.jsonl         # 12,201 scored citation edges
│
├── paper_db/                      # [Framework Data] Paper metadata
│   └── paper_db.json              # 29,472 papers with genome linkage
│
└── experiment_results/            # [Results] Model evaluation outputs
    ├── gene_exam/                 # 34 evaluation result files (per-model)
    └── gene_arena/
        ├── generated_ideas/       # 1,432 generated research proposals
        ├── pes_eval/              # 1,350 Population-Evolution Score records
        └── scores/                # Aggregate PES + ELO scores
```

---

## Category 1: Benchmark Tasks

### Gene-Exam (Lineage Understanding)
- **42 main-challenge task types**, **1,029 instances** across 4 capability axes
- **14 calibration task types**, **351 instances** (excluded from paper leaderboard)
- All instances use **anonymous mode** (paper identities replaced with genome descriptions)
- Scoring: exact-match (all fields must be simultaneously correct)

| Axis | Tasks | Instances | What it tests |
|------|-------|-----------|---------------|
| T1 Genome Abstraction | 5 | 125 | Interpret single-paper genome structure |
| T2 Inheritance Tracing | 12 | 313 | Align inherited fields across papers |
| T3 Evolutionary Reasoning | 17 | 409 | Reason about GenomeDiff dynamics |
| T4 Lineage Verification | 8 | 182 | Validate or refute lineage claims |

### Gene-Arena (Idea Generation)
- **50 lineage trace tasks** across 11 scientific domains
- **30 tasks active** in the completed evaluation run (3 per domain × 10 domains)
- 3 progressive settings: Question, Library, Lineage
- Scoring: Population-Evolution Score (PES = Heredity + Variation + Selection)

---

## Category 2: Framework Data

The genome-centric framework data that underlies the benchmark:

| Data | Count | Description |
|------|-------|-------------|
| Paper genome profiles | 2,076 | Typed genes (mechanism, limitation, observation, ...) with roles and heritability |
| GenomeDiff records | 2,063 | Per-field fate labels (Inherited/Mutated/Lost) + dynamics classification |
| Trace graphs | 90 | Directed evolution graphs with lineage/ecology/competitor nodes |
| Evidence spans | 23,117 | Citation context sentences with intent and role scores |
| Golden traces | 1,961 | Curated lineage chains (1,846 CS + 115 non-CS) |
| Scored edges | 12,201 | Citation edges with confidence and influential flags |
| Paper DB | 29,472 | Paper metadata with genome card linkage |

---

## Category 3: Experiment Results

Model evaluation outputs from 15 LLM-based scientists (8 Direct LLMs + 3 Research Agents + 4 CLI Harnesses):

- **Gene-Exam**: 34 evaluation result files containing per-task accuracy and model responses
- **Gene-Arena**: 1,432 generated research proposals + 1,350 PES evaluation records + aggregate scores

---

## Data Formats

### Gene-Exam Instance
```json
{
  "instance_id": "T3-01_single_dynamics_002",
  "task_type": "T3-01_single_dynamics",
  "prompt": "[Genome A]... [Genome B]... Answer ALL parts...",
  "gold_answer": {"dynamics": "Adaptive Radiation", "driver": "mechanism", ...},
  "capability_axis": "Evolutionary Reasoning"
}
```

### Gene-Arena Task (Trace)
```json
{
  "trace_id": "cs_LLMReasoning",
  "domain": "cs",
  "papers": [{"title": "...", "idea_genome": {...}, ...}],
  "edges": [{"source": 0, "target": 1, "dynamics": "Mutation", ...}],
  "open_question": "..."
}
```

### Genome Card
```json
{
  "paper_id": "paper_xxxx",
  "title": "Attention Is All You Need",
  "genes": [
    {"gene_id": "G1", "gene_type": "mechanism", "gene_role": "driver",
     "gene_text": "Multi-head self-attention: Q, K, V projections"}
  ]
}
```

### GenomeDiff Record
```json
{
  "source_title": "Attention Is All You Need",
  "target_title": "FlashAttention",
  "dynamics": "Mutation",
  "gene_fates": {"G1": "MUTATED", "G2": "LOST", "G3": "MUTATED"}
}
```

---

