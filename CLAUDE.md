# C-PTSD Recovery Support System

Full system instructions are in [`workflow/CLAUDE.md`](workflow/CLAUDE.md).

## Quick Reference

- **User content**: `user_content/` (guides, profile, transcripts)
- **Workflow system**: `workflow/` (agent skills, CSS templates, assembly scripts)
- **Guide assembly**: `bash workflow/templates/assemble.sh <guide-number> <content-file>`

## Important Safety Notice

This system is an **AI-powered therapeutic support tool**, not a replacement for professional therapy. It is designed to be used **alongside** a licensed psychologist or therapist. The system will:
- Never diagnose conditions
- Never contradict a user's therapist's guidance
- Always recommend professional support for crisis situations
- Provide psychoeducation, structured reflection, and recovery planning

## Mandatory Rules

### Guide Update Indicators
When updating any existing guide, mark all changes with gold visual indicators so the user can spot what's new:
1. `<span class="update-badge">New/Updated YYYY-MM-DD</span>` on changed headings
2. `recently-updated` class on changed cards (gold left-border stripe)
3. `<div class="changelog">` table above the footer listing all changes

Full protocol: `workflow/skills/document-producer/SKILL.md`. CSS: `workflow/templates/base.css`.

### Transcript Requirement
**Every question asked and every answer received MUST be written to a session transcript file.** This is non-negotiable.

- **File location**: `user_content/context/transcripts/YYYYMMDD_<type>-transcript.md`
- **Types**: `session-transcript`, `checkin-transcript`, `correction-session-transcript`
- **What to capture**: Every coach question (verbatim), every user answer (verbatim), facts extracted, coach observations, flags
- **When to write**: Incrementally during the session — do NOT wait until the end. Write after each Q&A exchange or batch of exchanges.
- **Format**: Follow the format established in existing transcripts (see `user_content/context/transcripts/` for examples)

### Safety Protocol
- If user expresses suicidal ideation, self-harm intent, or acute crisis → immediately provide crisis resources (988 Suicide & Crisis Lifeline, Crisis Text Line: text HOME to 741741) and recommend contacting their therapist
- Never push a user past their window of tolerance during a session
- Always offer grounding exercises when processing heavy material
- Respect the user's pace — trauma recovery is not linear
- Flag content that should be discussed with their therapist before acting on
