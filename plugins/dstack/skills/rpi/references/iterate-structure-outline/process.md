# Iterate a Structure Outline

Revise the phase order, scope, code shapes, and checks of an existing outline, or finish a partially written outline.

Follow these steps in order.

## 1. Read the Outline and Context

Read the selected outline, relevant workflow documents, and named files in full. Understand the agreed behavior, existing progress markers, and the user's feedback.

For a finished outline with no feedback, ask what the user wants to revise. For an unfinished outline, resume its remaining scope and questions.

## 2. Verify the Affected Code and Commands

Check the feedback against source files, existing tests, applicable repository instructions and ADRs, including testing, infrastructure, and UI decisions where relevant. Review verification commands, tools, environments, access, and CI. Use the research agents for gaps and wait for their results.

## 3. Read the Templates and Visual Guidance

Read `references/iterate-structure-outline/references/structure_outline_template.md` and `references/show-me.md`.

## 4. Rework the Phases

Read `references/slicing.md`. Reorganize the work into slices that each make tangible progress, crossing relevant module boundaries where useful. Each phase's checks should work with the code completed by that point. Include code shapes, ownership, test changes, and enough explanation to review each result.

Prefer checks agents can execute and evaluate, including end-to-end flows and browser-based visual inspection where appropriate. Replace existing human checks with agent-executable checks wherever possible. If needed capabilities are missing, plan ADR-compatible setup as a prerequisite or earlier phase, with its own validation, before dependent checks. Distinguish existing commands from planned tooling and obtain authorization when required without bypassing security boundaries.

Apply scope and ordering feedback to the phases and overview together. Incorporate answered questions into the relevant sections. Preserve valid completion markers for work already verified, and identify checks that need another run when scope changes.

## 5. Update the Outline in Place

Keep the existing path and metadata, updating the `repos` list as needed. Use concise descriptions, focused visual views, and checks with expected results and evidence. Human judgment or visual inspection alone is not a reason to assign a check to a person. Only include a human action for physical action an agent cannot perform, or access or permission the agent cannot obtain or request; state the blocker, attempts or required attempts to enable agent verification, and evidence needed. Keep the overview synchronized with the phase titles.

Treat outline feedback as a request to update the outline. A request to implement moves to the implementation process.

## 6. Read the Final-Answer Template and Respond

Read `references/iterate-structure-outline/references/structure_outline_final_answer.md` and provide the updated file path and next command.

Offer to open the document for review in VS Code, Cursor, or the user's preferred editor or browser.
