---
name: show-me
description: Explain a topic visually with diagrams, code-shape sketches, charts, Mermaid, or mockups; explain eval cases or how prompts evolved against their evals.
---

# Show Me

Help the user understand the current topic visually. Choose the requested view, read its reference, and follow it. Resolve `references/` paths relative to this skill's directory.

| Request | Reference |
| --- | --- |
| Visual explanation of a topic or change | `references/general.md` |
| What an eval case, behavioral scenario, or eval task tests | `references/eval-showme.md` |
| How a prompt or reminder got its wording against its evals | `references/eval-story.md` |

For an eval request that does not specify a view, explain what the case tests. If the user wants both the prompt story and the cases, tell the story first and lay out the cases after it.
