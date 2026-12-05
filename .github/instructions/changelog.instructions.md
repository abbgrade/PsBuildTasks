---
description: "Use when creating or editing CHANGELOG.md files or recording user-facing changes. Covers Unreleased entries, Keep a Changelog sections, and release versioning."
name: "Changelog Guidelines"
applyTo: "**/CHANGELOG.md"
---
# Changelog Guidelines

- Follow the existing changelog format and Keep a Changelog conventions. Preserve historical release entries and wording unless correcting an error or the user explicitly directs notes to a versioned section.
- By default, record user-facing changes under `## [Unreleased]`. Use concise bullets that describe the impact to users, not implementation details.
- Name affected commands, functions, workflows, documentation, or other components when known, and summarize what changed; avoid generic entries that identify only a broad subsystem.
- On a `release/<version>` or `hotfix/<version>` branch, record updates in the matching version section instead of `Unreleased`. Use the exact version from the branch. If the section is missing, create it in the repository format; ask rather than guessing if a required release date is unknown.
- If the user explicitly directs notes to an existing version section, move those notes there even if the section is already released. Preserve its version and date; treat this as changelog placement only, not authorization for a version bump or other release actions.
- Group entries under relevant `Added`, `Changed`, `Deprecated`, `Removed`, `Fixed`, or `Security` headings. Add only headings that have entries; do not add empty categories or placeholder entries.
- Keep `## [Unreleased]` at the top, followed by released versions in descending order.
- Preserve existing version headings and dates. A release/hotfix branch authorizes creating its matching changelog section if missing, but not changing project version metadata or taking other release actions. For a user-requested release, use the requested version and date; ask rather than guessing if a required date is unknown, and leave an `Unreleased` section at the top.
- Add an entry only for a meaningful user-facing change. Do not log routine maintenance, internal-only changes, or documentation edits that do not affect users.
- Omit obscure edge cases unless their impact is meaningful to users.
