# Validation, Decay & Benchmarking (§7–§9)

## §7 — VALIDATION CHECKLIST

Run before finalizing any prompt or optimized output:

```text
□ Single objective? ¬(compound goals)
□ Behavioral constraints use explicit English? (NEVER / DO NOT / ZERO)
□ Logical relationships use symbolic operators? (10+ word threshold)
□ Output format locked? (language, structure, length)
□ Using API-native structured outputs instead of format instructions?
□ Static content separated from dynamic for cache optimization?
□ No background essays? (context = key-value pairs only)
□ HALT condition present?
□ Examples separated from rules? (LAYER_0 vs LAYER_1)
□ Multi-step logic as pseudocode, not prose?
□ Suppression block included in system prompts?
□ Tool descriptions pruned? (1-line params, no unused optionals)
□ Tool calls parallelized where no data dependency exists?
□ Multi-turn context has decay strategy? (¬(unbounded accumulation))
□ Removed everything that doesn't change the output?
```

**Final test**: Read backwards sentence by sentence. "If I delete this, does the output still work?" → yes → delete.

---

## §8 — MULTI-TURN TOKEN DECAY

Context windows grow unboundedly across turns. Without active management, early-turn content consumes tokens contributing zero signal. Enforce decay:

```text
STRATEGY_1: SLIDING SUMMARY
  Trigger: context_window × 0.4 reached.
  turns[0..current-3] → compress to structured summary:
    DECISIONS_MADE: [key-value list]
    ARTIFACTS_CREATED: [file paths]
    CURRENT_STATE: [1-2 sentences]
    OPEN_ISSUES: [list]
  ¬(verbatim dialogue) ¬(dead-end reasoning)
  KEEP VERBATIM: last 2-3 turns (recency bias).

STRATEGY_2: ARTIFACT EXTERNALIZATION
  if content is referenceable (code, config, schema):
    → write to file → replace in-context with pointer: "See artifact: [path]" (3 tokens vs 500+)
  ¬(keeping full file contents in context after written to disk)

STRATEGY_3: SIGNAL DECAY CLASSIFICATION
  SIGNAL_HIGH (decisions, constraints, preferences) → KEEP (compress to key-value if verbose)
  SIGNAL_MED  (intermediate results, partial outputs) → KEEP until superseded → DROP
  SIGNAL_ZERO (greetings, acks, failed attempts)     → DROP on next compression cycle
```

**Anti-pattern detection:**

```text
- Same code block 2+ times → deduplicate, keep latest
- Error trace + fix applied → drop the trace
- "As I mentioned earlier..." → context is bloated
- Tool results > 500 tokens from 3+ turns ago → summarize ⊕ drop
```

**Rule**: `context_utilization = signal_tokens / total_tokens`. Target: ≥ 0.7. Below 0.5 → trigger STRATEGY_1 immediately.

---

## §9 — SURGICAL AUDIT & BENCHMARKING (Ockham-Tester)

The Razor must prove it cuts fat, not muscle. Use this protocol to measure and validate efficiency:

### 9.1 — Core Metrics

```text
Compression Ratio   = 1 - (Tokens_Razor / Tokens_Base)      Target: 40% - 87%
Logical Fidelity    = Correct_Steps / Total_Required          Target: 1.0 (exact)
Intelligence Density = Fidelity / log₁₀(Tokens + 1)          Target: Maximize (ordinal, self-comparison only)
Context Utilization  = Signal_Tokens / Total_Tokens           Target: ≥ 0.7
```

### 9.2 — Safety Invariants

```text
INVARIANT_1: Fidelity < 1.0 ⇒ Razor is too sharp.
  → Revert to §3.3 Progressive Disclosure (add back LAYER_1 content)
  → Identify which compression step dropped essential signal
  → ¬(optimizing further until fidelity restored)

INVARIANT_2: Compression Ratio < 0.2 ⇒ Razor is too dull.
  → Re-audit with §7 Validation Checklist
  → Check: suppression block present? symbols used? essays removed?

INVARIANT_3: User requests clarification on optimized output ⇒
  → Signal that compression damaged readability
  → Restore natural language for THAT specific section
  → Log pattern to avoid over-compressing similar content
```

### 9.3 — Benchmark Protocol (A/B Validation)

```text
STEP_1: Generate Tokens_Baseline
  → Write/run the prompt WITHOUT Razor transforms
  → Record: token count, output correctness, format compliance

STEP_2: Apply full Razor pipeline (§3 → §4 → §8)
  → Record: Tokens_Razor, output correctness, format compliance

STEP_3: Compute metrics
  → Compression Ratio = 1 - (Tokens_Razor / Tokens_Baseline)
  → Fidelity = compare outputs (same result? same structure?)

STEP_4: Verdict
  if Fidelity == 1.0 ∩ Compression ≥ 0.4:
    → PASS. Razor effective.
  if Fidelity == 1.0 ∩ Compression < 0.4:
    → MARGINAL. Review for missed optimizations.
  if Fidelity < 1.0:
    → FAIL. Revert. Identify destructive transform.
```

**Rule**: ¬(claiming optimization without measurement). Assertion without data = noise.
