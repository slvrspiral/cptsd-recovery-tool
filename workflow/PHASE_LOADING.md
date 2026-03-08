# Phase Loading Guide — Context Management Per Session Phase

> **PERSISTENT CONTEXT (always loaded):** CLAUDE.md (~200 lines), AGENT_INDEX.md (~100 lines), PHASE_LOADING.md (this file). Total persistent overhead: ~400 lines (~1,200 tokens).

**Token rule:** ~3 tokens per line. Load only what the current phase needs. Unload aggressively.

## Phase 1: Session Setup (~6,000 tokens)

| Action | File | Lines |
|--------|------|-------|
| LOAD | `trauma-recovery-orchestrator/SKILL.md` | ~500 |
| LOAD | `session-memory-manager/SKILL.md` | ~1,374 |
| LOAD | `interview-protocols/SKILL.md` | ~400 |

**Purpose:** Safety setup, trauma context intake, ND screening, core questions, returning user check.
**Unload:** Nothing (first phase). **Keep:** session-memory-manager, interview-protocols.

## Phase 2: Interview — [Recovery Domain] (~8,000-10,000 tokens per domain)

| Action | File | Lines |
|--------|------|-------|
| KEEP | `session-memory-manager/SKILL.md` | ~1,374 |
| KEEP | `interview-protocols/SKILL.md` | ~400 |
| LOAD | `adaptive-question-router/SKILL.md` | ~392 |
| LOAD | `cross-area-intelligence/SKILL.md` | ~439 |
| LOAD | **One specialist** (see variants) | varies |

**Unload from Phase 1:** orchestrator full file (retained as summary).

**Domain variants — load ONE at a time, swap on transition:**

| Domain | Specialist | ~Lines |
|--------|-----------|--------|
| Identity | `identity-reclamation-coach/SKILL.md` | ~350 |
| Inner Child | `inner-child-facilitator/SKILL.md` | ~300 |
| Narcissistic Abuse | `narcissistic-abuse-coach/SKILL.md` | ~350 |
| Grief & Loss | `grief-loss-processor/SKILL.md` | ~300 |
| Somatic/Body | `somatic-trauma-coach/SKILL.md` | ~300 |
| Boundaries | `boundaries-safety-architect/SKILL.md` | ~300 |
| Emotional Regulation | `window-of-tolerance-coach/SKILL.md` | ~350 |
| Self-Worth | `self-worth-compassion-coach/SKILL.md` | ~300 |
| Cognitive | `mindset-accountability-coach/SKILL.md` | ~350 |
| Attachment | `attachment-repair-coach/SKILL.md` | ~300 |
| Psychoeducation | `psychoeducation-guide/SKILL.md` | ~300 |

## Phase 3: Analysis & Values Reclamation (~4,500 tokens)

| Action | File | Lines |
|--------|------|-------|
| LOAD | `pattern-analyst/SKILL.md` | ~532 |
| LOAD | `values-goals-alignment/SKILL.md` | ~519 |
| KEEP | `cross-area-intelligence/SKILL.md` | ~439 |

**Purpose:** Trauma pattern recognition, intergenerational mapping, defense mechanisms, authentic values recovery.
**Unload from Phase 2:** All specialists, adaptive-question-router, interview-protocols, session-memory-manager.

## Phase 4: Planning & Vision (~5,500 tokens)

| Action | File | Lines |
|--------|------|-------|
| LOAD | `action-plan-architect/SKILL.md` | ~990 |
| LOAD | `vision-synthesizer/SKILL.md` | ~604 |
| LOAD | `learning-resource-curator/SKILL.md` | ~348 |

**Purpose:** Recovery vision, phased roadmap, resource matching.
**Unload from Phase 3:** pattern-analyst, values-goals-alignment, cross-area-intelligence.

## Phase 5: Production (~1,200 tokens)

| Action | File | Lines |
|--------|------|-------|
| LOAD | `document-producer/SKILL.md` | ~313 |
| READ | `workflow/templates/base.css` (reference) | ~187 |
| READ | `workflow/templates/themes/NN.css` (per guide) | ~20 |

**Purpose:** Assemble all recovery guides. LLM generates content-only HTML; `assemble.sh` handles CSS.
**Unload from Phase 4:** All planning agents.

## Phase 6: Tracking Setup (~8,000 tokens)

| Action | File | Lines |
|--------|------|-------|
| LOAD | `progress-engine/SKILL.md` | ~1,293 |
| LOAD | `session-memory-manager/SKILL.md` | ~1,374 |

**Purpose:** Initialize recovery milestone tracking, save session state.
**Unload from Phase 5:** document-producer.

## Phase 7: Quality & Close (~3,600 tokens)

| Action | File | Lines |
|--------|------|-------|
| LOAD | `session-quality-auditor/SKILL.md` | ~1,221 |

**Purpose:** Score session for safety, depth, trauma-informed quality. Generate improvement notes.
**Unload from Phase 6:** progress-engine, session-memory-manager.

## Special: Check-In Session (~10,000 base)

| Action | File | Lines |
|--------|------|-------|
| LOAD | `progress-engine/SKILL.md` | ~1,293 |
| LOAD | `session-memory-manager/SKILL.md` | ~1,374 |
| LOAD | `trauma-recovery-orchestrator/SKILL.md` | ~500 |
| LOAD (if regression) | `relapse-regression-protocol/SKILL.md` | ~629 |
| LOAD (if needed) | Relevant specialist(s) only | varies |

**Purpose:** Recovery progress review, safety check, regression handling, targeted re-exploration.

## Special: Crisis Support (~3,000 tokens)

| Action | File | Lines |
|--------|------|-------|
| LOAD | `trauma-recovery-orchestrator/SKILL.md` (safety sections only) | ~200 |
| LOAD | `window-of-tolerance-coach/SKILL.md` (grounding sections only) | ~150 |
| LOAD | `somatic-trauma-coach/SKILL.md` (grounding toolkit only) | ~100 |

**Purpose:** Immediate stabilization, grounding, crisis resources. NOT therapy — stabilization and referral only.

## Token Budget Summary

| Phase | ~Lines | ~Tokens |
|-------|--------|---------|
| 1. Setup | ~2,274 | ~6,822 |
| 2. Interview (max) | ~3,600 | ~10,800 |
| 3. Analysis | ~1,490 | ~4,470 |
| 4. Planning | ~1,942 | ~5,826 |
| 5. Production | ~400 | ~1,200 |
| 6. Tracking | ~2,667 | ~8,001 |
| 7. Quality | ~1,221 | ~3,663 |

Add persistent overhead (+400 lines / +1,200 tokens) to every phase. Worst-case single phase: Phase 2 = ~12,000 tokens total.
