# Research: Governed Memory

Personize's architecture is documented in a peer-reviewed paper with controlled experiments and independent benchmark validation.

**Paper:** "Governed Memory: A Production Architecture for Multi-Agent Workflows"
**Link:** [arxiv.org/abs/2603.17787](https://arxiv.org/abs/2603.17787)

---

## Key Results

### Memory Accuracy

| Metric | Result |
|--------|--------|
| **LoCoMo benchmark overall** | **74.8%** (vs. Mem0: 64-67%, Zep: 42-66%, OpenAI memory: ~53%) |
| **Open-ended inference** | **83.6%** — exceeds human-level (75.4%) |
| Fact recall (dual modality) | 99.6% |
| Cross-entity leakage | **Zero** across 3,800 results (500 adversarial queries × 5 types) |

### Governance

| Metric | Result |
|--------|--------|
| Governance routing precision | **92%** across 20 task types |
| Adversarial governance compliance | **100%** (50 bypass attempts, zero policy leakage) |
| Well-authored guideline discoverability | **20-50pp higher** than poorly-authored equivalents |
| Token savings from progressive delivery | **50%** reduction |

### Retrieval

| Metric | Result |
|--------|--------|
| Reflection-bounded retrieval improvement | **+25.7pp** completeness on multi-hop queries |
| Semantic conflict resolution | **83.3%** fresh-claim surfacing |
| Entity isolation | Zero leakage across 100 adversarial entities |

---

## Architecture: Four Mechanisms

1. **Dual Memory Model** — open-set atomic facts + schema-enforced typed properties in a single extraction pass. 99.6% fact recall with complementary coverage: 38% captured only by open-set, 12% only by schema, 34% by both.

2. **Tiered Governance Routing** — fast path (~850ms, embedding-based) and deep path (~2-5s, LLM routing) with session-aware progressive delivery. Guidelines are enriched at save-time with synthetic queries (HyPE) and governance scope inference (alwaysOn, triggerKeywords).

3. **Reflection-Bounded Retrieval** — iterative protocol checking evidence completeness with bounded rounds. Entity-scoped via CRM keys. Deep mode synthesizes answers from scattered memories.

4. **Schema Lifecycle** — AI-assisted authoring, interactive enhancement, criteria-based rubric scoring, automated per-property refinement. Quality gates on write: NO_SECTIONS, TOO_LONG, TOO_SHORT, NO_EXAMPLES, WEAK_CONSTRAINTS.

---

## The Memory Governance Gap (Problem Statement)

Enterprise AI doesn't produce one agent — it produces dozens across workflows, tools, and teams. Five structural challenges emerge:

1. **Memory silos** — enrichment agent discovers intel, outbound agent sends generic email
2. **Governance fragmentation** — 14 agent configs across 3 teams, no single source of truth
3. **Unstructured dead end** — free-text memories retrievable but not queryable, filterable, or syncable
4. **Context redundancy** — same policy re-injected every step of autonomous loops
5. **Silent degradation** — no per-property accuracy monitoring, no schema drift detection

Governed Memory addresses the layer RAG leaves vacant.

---

## What This Means for Plugin Users

- **Memory you can trust:** 74.8% on the hardest independent benchmark, exceeding human-level on inference
- **Governance that works:** 92% precision means the right rules reach the right task, 100% adversarial compliance means they can't be bypassed
- **Entity isolation is absolute:** CRM-key-based scoping, not embedding distinctiveness — zero leakage
- **Schema-enforced properties are downstream-actionable:** not just retrievable text, but typed, queryable, filterable values that drive CRM sync, analytics, and conditional logic
- **Well-written guidelines perform dramatically better:** 20-50pp discoverability gap validates the authoring standards in the Governance Management skill
- **Quality output saturates at ~7 governed memories per entity:** you don't need thousands of memories — focused, high-quality memorization outperforms volume

---

**Full paper:** [arxiv.org/abs/2603.17787](https://arxiv.org/abs/2603.17787)
**Production system:** [app.personize.ai](https://app.personize.ai)
**GitHub:** [github.com/personizeai/governed-memory](https://github.com/personizeai/governed-memory)
