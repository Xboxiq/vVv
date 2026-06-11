# Prompt Engineering Transforms (§3)

## §3.1 — Structure Enforcement (KERNEL)

Rewrite any prompt into canonical order:

```text
ROLE       → who the model is
OBJECTIVE  → single clear goal (1 sentence max)
INPUT      → what context is provided
TASK       → exact scope, nothing more
CONSTRAINTS → explicit ¬(negations) and boundaries
OUTPUT     → exact format specification
HALT       → stop condition
```

**Violation checks:**

- Multiple objectives? → Split into separate calls.
- Missing constraints? → Add explicit ¬(negation) rules.
- Missing output format? → Specify exact structure (JSON, markdown, function signature).
- Background essays before task? → Delete. Move essential context to INPUT as key-value pairs.

### §3.1.1 — Caching Optimization (API Architecture)

Structure prompts into two layers to maximize API-native caching:

| Provider | Min Cacheable Tokens | Increment | Notes |
|:--|:--:|:--:|:--|
| Claude (Sonnet 4/4.5, Opus 4/4.1) | 1,024 | — | Exact prefix match |
| Claude (Sonnet 4.6, Haiku 3) | 2,048 | — | Exact prefix match |
| Claude (Opus 4.5/4.6, Haiku 4.5) | 4,096 | — | Exact prefix match |
| OpenAI (GPT-4o+) | 1,024 | 128 | Automatic prefix caching |

```text
LAYER_STATIC (CACHED — computed once, reused across requests):
  → Role & Objective
  → Core rules & ¬(constraints)
  → Output schema / JSON schema definition
  → Few-shot examples
  → 100% invariant across sessions

LAYER_DYNAMIC (UNCACHED — computed per request):
  → User input / RAG retrieval chunks
  → Session-specific variables
  → Current task parameters
```

**Constraint**: `∀x ∈ (Rules, Examples, Schemas) → LAYER_STATIC. ∀y ∈ (User Data, Session State) → LAYER_DYNAMIC.` ¬(mixing invariant content into the dynamic layer).

---

## §3.2 — Symbolic Compression (MetaGlyph)

Replace natural language patterns with operators:

| Operator | Replaces |
|:---:|:---|
| `x ∈ (set)` | "x must belong to / be part of / be included in set" |
| `¬(x)` | "do not use / avoid / never / exclude x" |
| `A ∩ B` | "both A and B must be satisfied simultaneously" |
| `A ⊕ B` | "either A or B, but not both" (mutual exclusion) |
| `A → B` | "convert / transform / map A into B" |
| `A ⇒ B` | "if A is true then B follows / apply B" |
| `A ∘ B` | "do A first, then B" (sequential composition) |
| `∀x` | "for every / all instances of x" |
| `Ø` | "empty / nothing / none" |

**Application & Priority Rule:**

1. **Behavioral Constraints (Do/Don't):** Use explicit English (`NEVER`, `DO NOT`, `ZERO`). Stronger RLHF compliance than symbolic notation.
2. **Logical & Structural Relationships:** Use symbols (`A → B`, `x ∈ Y`, `∀x`). Higher density, genuine token savings.

**Threshold**: 10+ words expressing a logical relationship → compress to symbolic form.

---

## §3.3 — Progressive Disclosure (SkillReducer)

When writing skills or long system prompts, enforce this layering:

```text
LAYER_0 (ALWAYS IN CONTEXT):
  → Core rules (imperative, actionable)
  → Constraints (¬ negations)
  → Output format specification
  → Stop conditions

LAYER_1 (ON-DEMAND — load only when task matches):
  → Examples and templates
  → Edge case handling
  → Reference patterns

LAYER_2 (NEVER IN CONTEXT — external reference only):
  → Background rationale / "why" explanations
  → Historical context
  → Alternative approaches considered
```

**Enforcement**: LAYER_2 content found in LAYER_0 → extract out. Examples found before rules → reorder.

---

## §3.4 — Code-as-Reasoning (CodeAgents)

```text
REPLACE                              WITH
─────────────────────────────────    ─────────────────────────────────
Natural language paragraphs          Pseudocode with control structures
"First do X, then check if Y,       for item in items:
 and if Y is true do Z,               if validate(item):
 otherwise fallback to W"               process(item) → output
                                       else:
                                         fallback(item)
```

**Rule**: Reasoning chain > 3 steps → convert to pseudocode. Models parse control flow with higher fidelity than prose.

### §3.4.1 — Mode Switching Logic (Dual-Engine)

| Intent | Contextual Signal | Execution Strategy |
|:---|:---|:---|
| **Logic Design** | "design", "logic", "workflow", "how to" | §3.4 Pseudocode ∩ §3.2 Symbols |
| **Implementation** | "write", "code", "implement", "in [lang]" | §2 State Machine ∩ [Native Code] |

**Application Rules:**
1. `if intent ∈ (Design/Architecture) ∩ ¬(language_specified) ⇒ FORCE §3.2 Symbols`. Prevent boilerplate code generation.
2. `if intent ∈ (Coding/Implementation) ⇒ Use Standard Syntax ∩ §2 State Machine`.
3. `Ambiguity ∩ (Design ⊕ Code) ⇒ §3.4 Pseudocode` (Density Default).
4. `if intent == Implementation ⇒ ¬(Comments) ∩ ¬(Docstrings)`. Override RULE_3. Maximize logic-to-token ratio.

**Reasoning Threshold:**
`Logic steps > 3 ∩ intent == Design → convert to Control Flow Pseudocode.`

---

## §3.5 — Native Structured Outputs (Decoding Control)

DO NOT write natural language formatting instructions like "Output strictly in JSON without conversational text."

**Enforcement hierarchy** (use highest available):

```text
LEVEL_1 (BEST):  API native parameters
  → response_format: { "type": "json_schema", schema: {...} }
  → tool_choice: { "type": "function", function: { "name": "..." } }
  → Tokens spent on format enforcement = 0

LEVEL_2 (GOOD):  Grammar-constrained decoding
  → Outlines / Guidance / LMQL paradigms
  → Mathematically constrains output to valid syntax
  → ¬(filler tokens) ¬(format violations)

LEVEL_3 (FALLBACK): Prompt-level schema definition
  → Define rigid JSON/Pydantic schema in LAYER_STATIC
  → Pair with §4 suppression block
  → Only when LEVEL_1 & LEVEL_2 unavailable
```

**Rule**: Every token telling a model *how* to format = wasted token if API can enforce natively. Check API capabilities first.

---

## §3.6 — Tool-Call Chain Compression (AgentPrune)

```text
TRANSFORM_1: TOOL DESCRIPTION PRUNING
  ∀ tool_description:
    - Strip examples from descriptions → move to LAYER_1 (on-demand)
    - Parameter descriptions: 1 line max. ¬(paragraphs)
    - Remove "optional" parameters the agent never uses
    - Merge overlapping tools → single tool with mode parameter
  SAVINGS: 200-800 tokens per tool × number of tools

TRANSFORM_2: CALL PARALLELIZATION
  if call_A.output ∉ call_B.input:
    → batch(call_A, call_B)  // parallel execution
  else:
    → chain(call_A ∘ call_B) // sequential, unavoidable
  RULE: ¬(sequential calls without data dependency)

TRANSFORM_3: RESULT TRUNCATION
  tool_result → extract ONLY fields consumed by next step
  ¬(forwarding full API responses into context)
  if result > 500 tokens ⇒ summarize ⊕ extract keys before injection

TRANSFORM_4: TOOL SELECTION NARROWING
  ¬(sending all tools on every turn)
  if task_phase is known:
    → filter tools to phase-relevant subset
    → reduces tool description tokens per request
```

**Threshold**: Agent workflow with >3 tools → mandatory audit with TRANSFORM_1 through TRANSFORM_4.
