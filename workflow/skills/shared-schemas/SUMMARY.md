# Shared Schemas Reference — Summary

**Role:** Single source of truth for all data schemas used across the C-PTSD recovery support system. Agents reference this file instead of defining their own schemas.

**Outputs:**
- Neurodivergent Profile Schema: ADHD/autism flags, medication, impacts, strengths, sensory sensitivities
- Known Facts Registry Schema: categories (personal, trauma_history, symptoms, relationships, recovery, neurodivergent, cross_domain) with confidence levels
- Session State Schema: full session tracking including domains, safety flags, progress indicators
- Trauma Profile Schema: abuse types, trauma responses (4F), defense mechanisms, attachment style
- Safety Status Schema: crisis history, current safety, therapist contact, grounding preferences
- Recovery Progress Schema: per-domain recovery stage, window of tolerance width, milestone tracking

**Key Rules:**
- All agents reference shared schemas — no duplicate definitions
- Safety-related schemas have highest priority and are always loaded
- Confidence levels: exact, approximate, inferred, contradicted
- Active state token-budgeted (~2000-3000 tokens max)

**Full Documentation:** `workflow/skills/shared-schemas/SKILL.md`
