<%*
const title = await tp.system.prompt("Entry title");

if (!title || !title.trim()) {
    return;
}

const slug = title
    .toLowerCase()
    .normalize("NFD")
    .replace(/[\u0300-\u036f]/g, "")
    .replace(/[^a-z0-9]+/g, "-")
    .replace(/^-|-$/g, "");

if (!slug) {
    new Notice("The title must contain at least one letter or number.");
    return;
}

const date = tp.date.now("YYYY-MM-DD");
const time = tp.date.now("HHmmss");
const year = tp.date.now("YYYY");
const filename = `${date}-${time}-${slug}`;

await tp.file.move(`entries/${year}/${filename}`);
-%>

# <% title.trim() %>

**Date:** <% date %>
**Project:** [Project Name]
**Category:** [Development / Documentation / Testing / Learning / Research]

## Overview

A brief summary of the work or activity documented in this entry.

## What I Worked On

Describe the tasks, features, improvements, or activities undertaken.

## What I Accomplished

- Document relevant implementations or improvements.
- Include completed tasks and meaningful results.
- Mention tests or validations performed, when applicable.

## Challenges & Solutions

Describe significant problems encountered and the approaches used to address them.

## Key Learnings

Document relevant technical concepts, discoveries, and lessons learned.

## Next Steps

- Identify pending tasks or improvements.
- Outline the next development objectives.

## References

- Commits:
- Pull Requests:
- Related Documentation:

---

*Documenting progress, one step at a time.*
