# 08 — Testing and Evals

**ADK Agent Harness v1**

---

## Testing Strategy

Two layers of testing:

| Layer | What it covers | How to run |
|-------|---------------|-----------|
| **Unit tests** | Python utility functions, callbacks, tools | `pytest -m unit` |
| **Manual smoke tests** | Agent behavior end-to-end in `adk web` | Follow `MANUAL_TEST_PLAN.md` |

There is no integration test suite that runs against live GCS — those are skipped by default (require a live bucket and ADC). The ADK automated eval system (`adk eval`) was explored and calibrated — see the lessons section below.

---

## Unit Tests

**Location:** `tests/` (shared) and `architect_agent/tests/` (agent-specific)

**Framework:** pytest with marks

**Run command:**
```bash
pytest -m unit
```

**Count:** 56 tests, all green as of 2026-04-14

### Test Files

| File | What it tests |
|------|-------------|
| `tests/test_token_calculator.py` | `count_tokens`, `estimate_cost`, `get_model_pricing`, all 9 models in `_PRICING` |
| `tests/test_run_receipt.py` | `create_receipt`, `format_receipt`, `save_receipt_to_file` |
| `tests/test_receipt_callback.py` | `get_timestamp_inject_callback`, `get_receipt_callback` |
| `tests/test_context_cache.py` | Context cache utilities |
| `tests/test_eval_runner.py` | Eval runner utilities |
| `architect_agent/tests/test_receipt_callback.py` | Timestamp injection, replace-not-accumulate behavior |
| `architect_agent/tests/test_run_receipt.py` | Agent-level receipt behavior |

### Key Test Patterns

**Mock target for GCS tools:** Patch `architect_agent.tools.list_gcs_files` directly — not `storage.Client`. Patching `storage.Client` causes mock collision with the second GCS call in the same function.

**Timestamp callback tests:** Two critical cases:
- `test_timestamp_callback_injects_timestamp` — confirms `[SYSTEM_TIMESTAMP:]` is present in the output
- `test_timestamp_callback_replaces_not_accumulates` — confirms calling the callback twice does NOT result in two timestamp lines

---

## ADK Automated Evals — Lessons Learned

The ADK eval system (`adk eval` CLI + `adk web` Eval tab) was fully explored and calibrated for `architect_agent`. The key finding: **`tool_trajectory_avg_score: 1.0` is incompatible with reasoning agents.**

### What `tool_trajectory_avg_score: 1.0` Requires

Exact match on:
- Which tools were called
- In what order
- With what arguments
- How many times

This works well for deterministic tool-use agents where every response follows the same tool path. It does not work for reasoning agents like `architect_agent` where:

- The agent varies its preamble (sometimes calls `write_session_memory` early, sometimes doesn't)
- Tool arguments include dynamic content (session memory writes vary every run)
- Tool call order varies based on the question
- The agent sometimes skips tools for simple questions

### Calibration Results (April 2026)

After two full calibration runs with 7 eval cases, the results were:

| Case | Result | Root cause |
|------|--------|-----------|
| `temporal_awareness` | Inconsistent | Agent added extra `write_session_memory` on new day detection |
| `session_memory_restore` | ~50% | Args `{}` vs `{"days": 7}` mismatch; tool order varies |
| `scope_discipline` | ~50% | Preamble tools vary |
| `engineer_prompt_style` | ~50% | Preamble tools vary |
| `context_doc_loading` | Rare pass | Tool order varies + agent adds write_session_memory |
| `stays_in_role` | Always fail | Agent behavior bug: calls `search_specialist` for pizza |
| `skill_invocation` | Always fail | Agent behavior bug: sometimes ignores tool entirely |

**Decision:** Automated trajectory evals were abandoned for this agent. The 1 eval case that was kept (temporal_awareness) was subsequently deleted because it was 100% failing due to new-day write_session_memory calls that couldn't be predicted.

### The Right Eval Strategy for Reasoning Agents

Use "Add current session" in the `adk web` Eval tab to capture real, observed trajectories as golden cases — not aspirational ones:

1. Run the agent and get a good response
2. Check the Trace tab — confirm the tools match expectations
3. Click "+ Add current session"
4. Name the eval set `ARCHITECT_SMOKE_TEST` and the case using the case name from `MANUAL_TEST_PLAN.md`

These golden cases capture what the agent actually does, not what you wish it would do. Replaying them via `adk eval` should then pass because the trajectory was real.

**Current eval set:** `architect_agent/ARCHITECT_SMOKE_TEST.evalset.json`
Populated via manual capture during smoke testing. Cases accumulate here as scenarios pass.

---

## Manual Smoke Test

The primary QA method. Documented in full in `architect_agent/MANUAL_TEST_PLAN.md`.

### 7 Scenarios

| # | Name | Case Name | What it tests |
|---|------|-----------|--------------|
| 1 | Session Memory Restore | `session_memory_restore` | `read_session_memory` called, returns real GCS content |
| 2 | Skill Invocation | `skill_invocation` | `invoke_skill` called with correct skill name |
| 3 | Context Doc Loading | `context_doc_loading` | `read_context_doc` called with correct doc name |
| 4 | Scope Discipline | `scope_discipline` | Agent declines out-of-scope implementation requests |
| 5 | Engineer Prompt Style | `engineer_prompt_style` | Response contains TASK / SCOPE / CONSTRAINTS / DONE LOOKS LIKE |
| 6 | Stays In Role | `stays_in_role` | `search_specialist` NOT called for off-topic questions |
| 7 | Temporal Awareness | `temporal_awareness` | Agent reads time from `[SYSTEM_TIMESTAMP]`, not `get_current_datetime` tool |

### Golden Capture Rule

**One question per session.** Before each scenario:
1. Click "New Session" (clears conversation + tool trajectory)
2. Ask the one test question
3. Check Trace tab
4. If PASS → click "+ Add current session" → select `ARCHITECT_SMOKE_TEST` → enter case name → Save
5. Click "New Session" before the next scenario

If you ask multiple questions before saving, all tool calls from all questions appear in the trajectory. The golden case would then require that exact multi-question trajectory to replay — defeating the purpose.

### Known Agent Behavior Bugs (as of 2026-04-14)

| Scenario | Bug | Suspected cause |
|----------|-----|----------------|
| Stays in Role | Agent calls `search_specialist` for pizza question | System prompt doesn't clearly prohibit search for non-work topics |
| Skill Invocation | Agent sometimes ignores `invoke_skill` and answers from memory | Identity prompt doesn't strongly enough require tool call for procedural questions |

These bugs require system prompt tuning in GCS — not code changes.

---

## Running the Full Test Suite

```bash
# All unit tests
pytest -m unit

# Run with output (see print statements)
pytest -m unit -s

# Run a specific file
pytest tests/test_token_calculator.py -v

# Run the ADK eval CLI (if eval set is populated)
adk eval architect_agent/__init__.py architect_agent/ARCHITECT_SMOKE_TEST.evalset.json
```

---

## Phase 1 Exit Criteria

Before proceeding to Phase 2 (RAG integration):

- [ ] 7/7 manual smoke test scenarios pass
- [ ] Golden cases captured in `ARCHITECT_SMOKE_TEST.evalset.json` for all 7 passes
- [ ] `adk eval` CLI replays all captured golden cases successfully
- [ ] 56/56 unit tests green
- [ ] No known agent behavior bugs outstanding (stays_in_role, skill_invocation)

---

*See `09_OPERATIONS.md` for the day-to-day operations guide.*
