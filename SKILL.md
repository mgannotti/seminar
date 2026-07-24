---
name: "seminar"
description: "Continue a structured learning seminar from a local curriculum with Socratic discussion, examples, quizzes, teach-back, and optional learning notes. Use whenever the user invokes /seminar or asks to go deeper on the current lesson."
---

# Seminar

## Configuration

Use `SCOUT_SEMINAR_ROOT` when set. Otherwise ask the user for the curriculum
directory. A curriculum may contain:

- `README.md` or `syllabus.md`;
- dated lessons under `lessons\YYYY-MM-DD.md`;
- an optional `_gaps.md` backlog.

## Workflow

1. Read the curriculum index and today's lesson, falling back to the most recent
   dated lesson.
2. Follow the user's requested mode:
   - Socratic challenge;
   - second concrete example;
   - practical translation;
   - jump to another topic;
   - three-to-five question quiz;
   - teach-back with constructive grading.
3. Keep the exchange focused; default to a five-to-ten minute lesson.
4. With approval, append durable learning gaps to `_gaps.md`.
5. Save personal reflections only when the user asks and only to a destination
   they approve.

## Teaching rules

- Be intellectually serious, direct, and specific.
- Distinguish established evidence from interpretation.
- Never invent citations, curriculum content, or learner history.
- Use fictitious organizations in reusable examples.
- Do not expose private learning notes or persona configuration.
