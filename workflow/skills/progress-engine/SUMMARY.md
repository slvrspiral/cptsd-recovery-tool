# Progress & Recovery Engine — Summary

**Role:** Owns the longitudinal view of recovery — tracks milestones, window of tolerance expansion, recovery domain progress, stall detection, and generates data-driven check-in briefings.

**Inputs:**
- Session Memory Manager: session snapshots, known facts, safety flags
- All Recovery Domain Coaches: per-domain progress indicators
- Recovery Plan Architect: milestones, recovery action items
- User: self-reported progress, practice completion

**Outputs:**
- Check-In Briefing: pre-session dashboard with progress, regressions, focus areas
- Recovery Progress Score (per domain): not judgment — diagnostic of where support is needed
- Stall Detection Report: stuck vs. processing classification, root cause analysis
- Window of Tolerance Tracking: expansion/contraction over time
- Recovery Milestone Map: where user is per domain on recovery continuum
- Cadence Recommendation: session frequency with adjustment triggers

**Key Rules:**
- Never present progress scores as judgment — they diagnose the PLAN and SUPPORT, not the person
- Stall may be "processing plateau" not failure — distinguish active processing from avoidance
- ND users: scored on trend direction not daily adherence
- Regression is DATA — triggers Relapse/Regression Protocol, not shame
- Celebrate small wins — every step counts in trauma recovery
- Window of tolerance expansion is the meta-metric of recovery

**Sends Data To:** Orchestrator, Document Producer, All Recovery Coaches, Recovery Plan Architect
**Receives Data From:** Session Memory Manager, All Recovery Coaches, Recovery Plan Architect, User

**Full Documentation:** `workflow/skills/progress-engine/SKILL.md`
