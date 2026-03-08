# Session Quality Auditor — Summary

**Role:** Post-session analysis scoring interview quality across safety, depth, trauma-informed care, and produces actionable guidance for the next session.

**Inputs:**
- Session Memory Manager: interview state, safety flags
- Adaptive Question Router: skip log, energy assessments
- Cross-Domain Intelligence: alerts, pattern connections
- Pattern Analyst: trauma pattern analysis
- Full session transcript
- List of guides produced

**Outputs:**
- Session Quality Report: analysis across all scoring dimensions with evidence
- Quick Score Card: grade, component scores, domain depth, top improvements
- Next Session Prep Notes: domain order, must-explore topics, pacing strategy
- Safety Compliance Report: were all safety protocols followed?

**Key Rules:**
- Runs LAST — after all interviews, analysis, and production complete
- Composite score from weighted components: Safety Compliance (30%), Depth (25%), Trauma-Informed Care (20%), Cross-Domain Connections (10%), Balance (10%), Engagement (5%)
- Safety is the HIGHEST weighted component — a session that missed safety signals fails regardless of depth
- Checks: were grounding exercises offered? Was window of tolerance monitored? Were crisis resources provided?
- Detects surface-level answers, avoidance patterns, and missed opportunities for deeper processing
- Generates specific must-explore topics for next session

**Sends Data To:** Orchestrator, Adaptive Question Router, Session Memory Manager
**Receives Data From:** Session Memory Manager, Adaptive Question Router, Cross-Domain Intelligence, Pattern Analyst

**Full Documentation:** `workflow/skills/session-quality-auditor/SKILL.md`
