# Automating Devlog Entries with Templater

**Date:** 2026-12-03
**Project:** Developer Devlog
**Category:** Documentation

## Overview

This entry documents the integration of Templater into the Devlog workflow to automate the creation of chronological development entries.

The automated template generates a standardized Markdown structure, separates the note title from its filename, and organizes entries into year-based directories.

## What I Worked On

- Installed and configured the Templater plugin in Obsidian.
- Created an automated Markdown entry template in `templates/entry-template-automated.md`.
- Implemented a title prompt to capture the entry name when creating a new note.
- Added filename normalization to generate lowercase, hyphen-separated slugs and remove accented characters.
- Configured automatic date and year generation.
- Implemented automatic file organization under the corresponding `entries/YYYY/` directory.
- Reused the existing Devlog entry structure to maintain consistency across chronological records.

## What I Accomplished

- Successfully generated a new chronological Devlog entry using the automated Templater template.
- Verified that the generated note contains the requested title and automatically populated date.
- Confirmed that the standard Markdown entry structure is inserted correctly.
- Established a repeatable workflow for creating future development entries.

## Challenges & Solutions

### Separating Note Titles from Filenames

The initial workflow using Obsidian's core Templates plugin did not provide the filename customization required for the Devlog structure.

Templater addressed this limitation by allowing a title prompt, filename normalization, and automatic file organization.

### Markdown Linting Warnings

During template validation, Markdownlint reported MD041 and MD037 warnings.

The generated template was reviewed and adjusted to ensure that the resulting entries follow the repository's Markdown formatting requirements.

## Key Learnings

- Understanding the differences between Obsidian's core Templates plugin and Templater, particularly their automation capabilities.
- Using JavaScript within Templater to automate note creation and file management.
- Applying string normalization to generate consistent filenames from user-provided titles.
- Organizing chronological documentation through dynamically generated year-based directories.
- Maintaining Markdownlint compatibility when generating Markdown content programmatically.
- Separating documentation content from local application configuration to keep the repository portable and clean.

## Next Steps

- Use the automated Templater template for future chronological Devlog entries.
- Keep project documentation updated as development progresses.
- Record significant technical decisions, challenges, and lessons learned.
- Consider improving filename collision handling and year-directory creation if these limitations become relevant.

## References

- Devlog Repository: [Developer Devlog](https://github.com/J4yFerdinand/devlog)
- Automated Template: `templates/entry-template-automated.md`
- Manual Template: `templates/entry-template.md`
- Initial Devlog Setup: `entries/2026/2026-12-02-setting-up-a-developer-devlog.md`

---

*Documenting progress, one step at a time.*
