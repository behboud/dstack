# Planning Infrastructure

Where the workflow documents live when several agents or machines work on one task, and how the user reads and comments on them in the browser. For how to talk with the user, follow the Work With the User section in `SKILL.md`.

## Share the Documents

When several agents or machines work on one task, keep the workflow documents in the shared docs folder.

In a shared document, use the clearest representation supported by the host: host-supported mockups or diagrams, linked HTML artifacts, images, or other capable formats. Keep the visual beside the prose it supports. Load no data or assets from the network unless the user explicitly approves it.

## Use the Design System

When a project or organization provides a design system, build every published page on it from the start. Otherwise use the project's existing visual conventions. Before you write HTML, inspect the available hosting guidance and design tokens; do not invent a palette or restyle generic HTML afterwards.

## Publish a Review Site

Publish the PRD, TDD, and slices as one static site, built from the shared documents, with a tab for each.

### Ask Hard Decisions on Subpages

Make a subpage for a decision that is awkward to ask in chat. Show the options side by side with pictures and your recommendation, then ask the user in chat with a link to the subpage.

## Add the Comment System

Inline `assets/review-comments.js` into every published page, in a `<script>` at the end of `<body>`. Use it as is; don't rebuild it. It takes the page's font and colors. Set `--review-accent` on `:root` to the design system's accent color.

- Clicking any block opens a box to comment on it.
- "Copy N comments" puts every comment on the clipboard as one block for the user to paste into the agent chat.
- "Copy and clear" copies the same block, then deletes the comments from the page.
- "Clear" deletes the comments without copying, once the agent has addressed them.

```xml
<page-review page="https://review.example.com/prd.html">
  <comment section="Goals › Success measure" kind="paragraph">
    <target>Reviewers finish a pass in under ten minutes…</target>
    <body>Name the baseline we compare against.</body>
  </comment>
</page-review>
```

## Other skills

If you have a `*-prd-mirror` skill, defer to more specific instructions there.
