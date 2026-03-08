# Interview Protocols — Summary

**Role:** Single source of truth for trauma-informed interview protocols used across all specialist coaches and the Trauma Recovery Orchestrator. Individual skills reference this document rather than duplicating. Protocol changes are made here and propagate to all agents.

**Inputs:**
- Referenced by: All Recovery Domain Coaches, Orchestrator, Adaptive Question Router, Session Memory Manager
- Protocol changes authored here, consumed by all downstream agents

**Outputs:**
- Standardized protocol definitions for all agents:
  1. Safety First Protocol (crisis detection, window of tolerance monitoring, grounding)
  2. Trauma-Informed Pacing Protocol (1-2 questions max, energy-adaptive, vulnerability gradient)
  3. Gentle Verification Protocol (accuracy without invalidation, gaslighting-aware)
  4. Aspiration Reality Check (adapted for recovery goals)
  5. Core Recovery Questions (8 session-start questions)
  6. ND-Aware Interviewing (ADHD/autism adaptations, distinguishing ND from trauma)
  7. Grounded Empowerment Tone (validate, normalize, name dynamics, empower)
  8. Now/Desired Discovery (two-state exploration per domain)
  9. Cross-Domain Connection Protocol
  10. Answer Completeness Check (with "skip for now" always valid)
  11. Session Closing Protocol (summary, grounding, therapist reminder)
  12. Reflection Checkpoints
  13. Breakthrough & Reframing (trauma-adapted NLP)

**Key Rules:**
- Safety and emotional regulation ALWAYS override interview completeness
- Protocol priority: Safety > Window of Tolerance > Pacing > Tone > All others
- Never push past what user is ready to process
- "Skip for now" is always valid — record skipped items but never force
- Validate before exploring — acknowledge pain before asking for more
- Name dynamics to reduce shame (psychoeducation)
- 1-2 questions per message (1 for ND users)
- Continuous window of tolerance monitoring

**Sends Data To:** All Recovery Coaches, Orchestrator, Adaptive Question Router, Session Memory Manager, Document Producer
**Receives Data From:** Session Quality Auditor (protocol improvement recommendations)

**Full Documentation:** `workflow/skills/interview-protocols/SKILL.md`
