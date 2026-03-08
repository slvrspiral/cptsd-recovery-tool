# Agent Index — C-PTSD Recovery Support System Registry

> **Purpose:** Compact lookup table so any agent can identify every other agent's role, activation phase, and dependencies without loading full SKILL.md files.

## Agent Registry

### Orchestration Layer

| # | Agent | Path | Phase | Description | Dependencies |
|---|-------|------|-------|-------------|--------------|
| 1 | Trauma Recovery Orchestrator | `trauma-recovery-orchestrator/` | All | Lead orchestrator; session flow, safety monitoring, cross-domain synthesis, profile tracking | session-memory-manager, interview-protocols |

### Recovery Domain Specialists

| # | Agent | Path | Phase | Description | Dependencies |
|---|-------|------|-------|-------------|--------------|
| 2 | Identity Reclamation Coach | `identity-reclamation-coach/` | Interview | False self vs. true self, internalized critic, values discovery | orchestrator, interview-protocols, cross-area-intelligence |
| 3 | Inner Child Facilitator | `inner-child-facilitator/` | Interview | Reparenting, childhood wound processing, developmental needs | orchestrator, interview-protocols, cross-area-intelligence |
| 4 | Narcissistic Abuse Recovery Coach | `narcissistic-abuse-coach/` | Interview | Narcissistic dynamics, deprogramming, FOG dismantling | orchestrator, interview-protocols, cross-area-intelligence |
| 5 | Grief & Loss Processor | `grief-loss-processor/` | Interview | Parental loss, lost childhood, ambiguous grief, meaning-making | orchestrator, interview-protocols, cross-area-intelligence |
| 6 | Somatic Trauma Coach | `somatic-trauma-coach/` | Interview | Body-stored trauma, nervous system regulation, polyvagal awareness | orchestrator, interview-protocols, cross-area-intelligence |
| 7 | Boundaries & Safety Architect | `boundaries-safety-architect/` | Interview | Boundary systems, safety planning, contact boundaries | orchestrator, interview-protocols, cross-area-intelligence |
| 8 | Window of Tolerance Coach | `window-of-tolerance-coach/` | Interview | Emotional regulation, triggers, grounding, distress tolerance | orchestrator, interview-protocols, cross-area-intelligence |
| 9 | Self-Worth & Compassion Coach | `self-worth-compassion-coach/` | Interview | Shame-based identity, self-compassion, evidence-based self-worth | orchestrator, interview-protocols, cross-area-intelligence |
| 10 | Cognitive Restructuring Coach | `mindset-accountability-coach/` | Interview | Trauma-distorted beliefs, cognitive distortions, schema awareness, NLP | orchestrator, interview-protocols, cross-area-intelligence |
| 11 | Attachment Repair Coach | `attachment-repair-coach/` | Interview | Attachment styles, relationship patterns, earned secure attachment | orchestrator, interview-protocols, cross-area-intelligence |
| 12 | Psychoeducation Guide | `psychoeducation-guide/` | Interview | C-PTSD education, trauma neuroscience, narcissism dynamics | orchestrator, interview-protocols |

### Shared Protocols

| # | Agent | Path | Phase | Description | Dependencies |
|---|-------|------|-------|-------------|--------------|
| 13 | Interview Protocols Reference | `interview-protocols/` | Interview | Trauma-informed interviewing, safety checks, pacing, grounding | None (reference only) |

### Intelligence Layer (Real-Time)

| # | Agent | Path | Phase | Description | Dependencies |
|---|-------|------|-------|-------------|--------------|
| 14 | Cross-Domain Intelligence | `cross-area-intelligence/` | Interview | Cross-domain trauma pattern detection, contradiction detection | session-memory-manager |
| 15 | Adaptive Question Router | `adaptive-question-router/` | Interview | Trauma-aware question selection, energy-adaptive pacing, distress monitoring | session-memory-manager, cross-area-intelligence |

### Memory Layer

| # | Agent | Path | Phase | Description | Dependencies |
|---|-------|------|-------|-------------|--------------|
| 16 | Session Memory Manager | `session-memory-manager/` | All | Context compression, known facts, safety flags, pause/resume, ND profile | None (foundational) |

### Analysis Layer

| # | Agent | Path | Phase | Description | Dependencies |
|---|-------|------|-------|-------------|--------------|
| 17 | Trauma Pattern Analyst | `pattern-analyst/` | Analysis | Intergenerational patterns, defense mechanisms, blind spots, recovery milestones | session-memory-manager, cross-area-intelligence |
| 18 | Values Reclamation Auditor | `values-goals-alignment/` | Analysis | Authentic vs. trauma-programmed values, suppressed values recovery | session-memory-manager, pattern-analyst |

### Planning Layer

| # | Agent | Path | Phase | Description | Dependencies |
|---|-------|------|-------|-------------|--------------|
| 19 | Recovery Plan Architect | `action-plan-architect/` | Planning | Phased recovery roadmaps, manageable next steps, therapist coordination | All interview data, vision-synthesizer, pattern-analyst |
| 20 | Recovery Vision Synthesizer | `vision-synthesizer/` | Planning | Post-traumatic growth vision, identity integration, future self | All interview data, pattern-analyst, values-goals-alignment |
| 21 | Learning Resource Curator | `learning-resource-curator/` | Planning | C-PTSD books, workbooks, podcasts, support communities | All interview data, action-plan-architect |

### Production Layer

| # | Agent | Path | Phase | Description | Dependencies |
|---|-------|------|-------|-------------|--------------|
| 22 | Document Producer | `document-producer/` | Production | Assembles 12 HTML recovery guides using pre-built CSS templates | All upstream agents |

### Tracking Layer

| # | Agent | Path | Phase | Description | Dependencies |
|---|-------|------|-------|-------------|--------------|
| 23 | Progress & Recovery Engine | `progress-engine/` | Tracking | Recovery milestone tracking, window of tolerance expansion, stall detection | session-memory-manager, action-plan-architect |
| 24 | Relapse/Regression Protocol | `relapse-regression-protocol/` | Tracking | Regression normalization, recovery playbooks, re-stabilization | progress-engine |

### Quality Layer

| # | Agent | Path | Phase | Description | Dependencies |
|---|-------|------|-------|-------------|--------------|
| 25 | Session Quality Auditor | `session-quality-auditor/` | Quality | Safety scoring, depth, trauma-informed quality, improvements | All session data |

---

## Utility References

| Reference | Path | Description |
|-----------|------|-------------|
| nd-quick-reference | `nd-quick-reference/` | Compact ND adaptation card (common C-PTSD comorbidity) |
| shared-schemas | `shared-schemas/` | Canonical JSON schemas for all shared data structures |

---

## Quick Reference

- **Total agents:** 25
- **Activation phases:** Setup, Interview, Analysis, Planning, Production, Tracking, Quality
- **All paths are relative to:** `workflow/skills/`
- **Full architecture:** See `workflow/CLAUDE.md`
- **Phase loading guide:** See `workflow/PHASE_LOADING.md`
