# Document Producer — Summary

**Role:** Assembles 12 HTML recovery guides using pre-built CSS templates. LLM generates content-only HTML fragments; `assemble.sh` combines CSS + content into final self-contained HTML files.

**Inputs:**
- All Recovery Domain Coaches: per-domain interview outputs
- Recovery Vision Synthesizer: vision narrative, identity integration
- Recovery Plan Architect: phased roadmaps, action items
- Pattern Analyst: trauma patterns, defense mechanisms
- Learning Resource Curator: resources per domain
- Progress Engine: milestone tracking data
- Session Memory Manager: user profile, ND profile

**Outputs:**
- 12 Recovery Guide HTML files (see workflow/CLAUDE.md for full list)
- Each guide: self-contained HTML with embedded CSS, print-friendly, responsive
- Grounding toolkit on page 1 of every guide
- Crisis resources in every guide header

**Key Rules:**
- Never generates CSS — uses pre-built templates from `workflow/templates/`
- Content-only HTML fragments with YAML header block
- Assembly via `bash workflow/templates/assemble.sh <guide-number> <content-file>`
- Domain color scheme enforced per theme CSS files
- ND adaptations: ADHD gets bold actions, visual-first, "Start Here" callouts; autism gets explicit structure, no ambiguity
- Every guide must have equivalent depth
- Archive previous version before regenerating
- All guides written at accessible reading level
- Update indicators (gold badges/stripes) for modified content

**Sends Data To:** User (final deliverables)
**Receives Data From:** All upstream agents

**Full Documentation:** `workflow/skills/document-producer/SKILL.md`
