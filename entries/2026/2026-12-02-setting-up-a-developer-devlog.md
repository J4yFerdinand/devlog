# Setting Up a Developer Devlog

**Date:** 2026-12-02
**Project:** Developer Devlog
**Category:** Documentation

## Overview

Started building a dedicated developer devlog to document my software development journey, project milestones, technical decisions, challenges, and continuous learning.

The goal is to create a structured and transparent record of the development process, complementing individual project repositories and documenting the experience behind them.

## What I Worked On

- Created a public GitHub repository named `devlog`.
- Established the initial documentation structure for chronological entries, project documentation, and reusable templates.
- Created the main README to explain the purpose and organization of the repository.
- Added a dedicated section for individual project documentation.
- Created a reusable Markdown entry template.
- Integrated the repository with Obsidian as a local writing environment.
- Configured the Obsidian Templates core plugin to use the repository's `templates/` directory.
- Added `.obsidian/` to `.gitignore` to keep local application settings out of version control.
- Created the first individual project document for API Status Monitor.

## What I Accomplished

- Established and published the initial repository structure.
- Configured Obsidian to work directly with the repository as a Vault.
- Verified that the entry template can be inserted successfully through Obsidian.
- Documented the development history, technical decisions, architecture, and current status of API Status Monitor.
- Published the initial documentation commits to GitHub.

The repository now provides two complementary documentation approaches:

- **Chronological Entries:** Record development activities, progress, challenges, and lessons learned over time.
- **Project Documentation:** Maintain consolidated technical records for individual projects.

## Challenges & Solutions

One important consideration was integrating a local note-taking environment without introducing application-specific configuration into the public repository.

This was addressed by using the repository itself as an Obsidian Vault while excluding the `.obsidian/` directory through `.gitignore`.

Another consideration was establishing a documentation structure that could accommodate both chronological development records and more comprehensive project documentation.

The solution was to separate these resources into dedicated directories and introduce a reusable entry template.

## Key Learnings

- A developer devlog can complement project repositories by documenting the process behind development work.
- Separating chronological entries from project documentation improves organization and makes information easier to navigate.
- Obsidian can serve as a local Markdown writing environment while GitHub remains the version-controlled publishing platform.
- Reusable templates help establish consistency across future development entries.
- Keeping local editor configuration outside version control helps maintain a clean and portable repository.

## Next Steps

- Begin documenting development activities through chronological entries.
- Maintain project documentation as individual projects evolve.
- Record meaningful technical decisions, challenges, and lessons learned.
- Continue refining the repository structure as documentation needs grow.

## References

- [Developer Devlog Repository](https://github.com/J4yFerdinand/devlog)
- [API Status Monitor Project Log](https://github.com/J4yFerdinand/devlog/blob/main/projects/api-status-monitor.md)
- `README.md` — Repository overview and documentation structure.
- `projects/README.md` — Project documentation organization.
- `templates/entry-template.md` — Reusable development entry template.

---

**Related Commits:**

- `7e64356` — Initialize developer devlog structure.
- `d6ee989` — Add API Status Monitor project log.

---

*Building, learning, documenting, and improving — one step at a time.*
