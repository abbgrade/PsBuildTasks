# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.19.0] - 2026-12-06

### Added

- Added the ADR authoring instruction to the repository's local Copilot customizations.
- Added `skills/session-instruction-updates/SKILL.md` to the `UpdateCopilot` distributions.
- Added `skills/bump-version/SKILL.md` to the local `PsBuildTasks` Copilot distribution.
- Added `powershell-function-design.agent.md` and `skills/requirements-review/SKILL.md` to `UpdateCopilot` distributions.
- Added shared PowerShell function-design guidance in `powershell-functions.instructions.md` to `UpdateCopilot` distributions.
- Added `powershell-implementation.agent.md` and `skills/powershell-implementation/SKILL.md` to `UpdateCopilot` distributions.
- Added `skills/design-review/SKILL.md` to `UpdateCopilot` distributions for reviewing designs against requirements, acceptance criteria, and agreed clarifications.

### Changed

- Updated shared PowerShell guidance to keep each function in its own file.
- Updated changelog instructions to determine release-note placement from the current branch name.
- Refreshed local Pester test guidance from the shared Copilot customizations.
- Updated `skills/requirements-review/SKILL.md` to route design and implementation proposal reviews against existing requirements to `skills/design-review/SKILL.md`.
- Updated the shared `pester-tests`, `powershell-functions`, and `readme` instructions and the `powershell-function-design`, `powershell-implementation`, and `powershell-refactoring` skills to clarify test-context organization, provider handling, selection semantics, and concise README usage.
- Updated `changelog.instructions.md` and `skills/bump-version/SKILL.md` to clarify release-branch changelog placement and distinguish changelog-only edits from version bumps.
- Refined `powershell-functions.instructions.md`, `skills/powershell-function-design/SKILL.md`, `pester-tests.instructions.md`, and `changelog.instructions.md` with function-design, error-handling, Pester failure-case, and changelog guidance for `UpdateCopilot` distributions.
- Updated `powershell.instructions.md` with clearer syntax, naming, parameter compatibility, paths, output, and error conventions.
- Updated `powershell-functions.instructions.md` with clearer validation, help, error-handling, and documentation conventions.
- Updated `pester-tests.instructions.md` with test structure, setup, cleanup, discovery skips, interactive-test handling, verbose-output and module-qualified mocks, and failure-path coverage.
- Updated `skills/powershell-refactoring/SKILL.md` and `powershell-refactor.agent.md` for baseline testing, focused unit coverage, mock patterns, and failure reporting.
- Refined `pester-tests.instructions.md` and `powershell-functions.instructions.md` to emphasize focused failure-path tests, reuse of existing connection commands, and explicit handling of resource-creation failures.
- Updated `skills/powershell-function-design/SKILL.md` to save repository design documents under `designs/` by default unless another location is specified.

## [1.18.0] - 2026-11-10

### Added

- Added shared ADR guidance and an `UpdateAdrTemplate` task to distribute the ADR template to consuming projects.

## [1.17.0] - 2026-11-08

### Added

- Added shared Copilot guidance for `.build.ps1` project entry scripts.
- Added `UpdateCopilot` tasks and shared Copilot instructions, agent, and skills templates.

## [1.16.1] - 2026-11-08

### Fixed

- Updated VS Code documentation tasks to use the `Doc.Update` build task.

## [1.16.0] - 2026-11-07

### Added

- Added separate VS Code tasks for unit and integration tests.
- Added a manual workflow option to enable or disable verbose output from tested code.

## [1.15.2] - 2026-11-06

### Fixed

- Documentation generation now uses the `en-US` locale for consistent output.

## [1.15.1] - 2026-11-06

### Fixed

- Nothing

## [1.15.0] - 2026-11-05

### Changed

- Build validation workflows now run on Dependabot branches and can be started manually.
- Documented GitHub Actions workflow triggers, configuration, and setup in the GitHub README.
- Expanded the root and task-guide READMEs with PowerShell Windows-only and .NET setup instructions.

### Added

- Added the `PowerShell-Windows` template to the `Install-PsBuildTask` command.

## [1.14.5] - 2026-01-02

### Fixed

- Syntax error in release job.

## [1.14.2] - 2026-01-02

### Fixed

- Updated version references.

## [1.14.1] - 2026-01-02

### Fixed

- Added default for not required input.

## [1.14.0] - 2026-01-02

### Changed

- Split release and release hotfix jobs.

## [1.13.0] - 2026-01-02

### Fixed

- Moved hotfix release from main to hotfix branch.

## [1.12.0] - 2025-12-18

### Changed

- Updated github action tasks
  - `actions/checkout` to v6.
  - `actions/configure-pages` to v5.
  - `actions/upload-pages-artifact` to v4.
  - `actions/deploy-pages` to v4.
  - `actions/upload-artifact` to v6.
  - `actions/download-artifact` to v7.

## [1.11.1] - 2025-12-08

### Fix

- Hotfix branches trigger now pre-releases.

## [1.11.0] - 2024-10-08

### Changed

- Updated github action tasks `actions/checkout`, `actions/upload-artifact`, `actions/download-artifact` to v4.

## [1.10.0] - 2023-06-08

### Added

- PowerShell script module template.

### Changed

- Replaced github action pester report

## [1.9.0] - 2023-03-23

### Added

- Build GitHub Pages workflow.

## [1.8.0] - 2023-02-16

### Changed

- Updated outdated github actions.
- Enabled recursive git checkout including submodules.

## [1.7.0] - 2023-02-13

### Added

- Added watermark to build tasks file.
- Verbose output to custom scripts in Github workflows.

### Fixed

- Fixed install task for linux.

## [1.6.0] - 2022-09-29

### Added

- Added tasks file for powershell modules with only windows support.

## [1.5.1] - 2022-09-11

### Fixed

- Powershell build script had linux incompatible file separators.

## [1.5.0] - 2022-08-07

### Added

- Branch config for Dotnet matrix.
- Launch config for .Net debugging.

## [1.4.0] - 2022-08-07

### Added

- Branch config for PowerShell matrix.

### Fixed

- Fixed PowerShell clean removed doc index and config.

## [1.3.0] - 2022-07-31

### Added

- Install extension command.

## [1.2.0] - 2022-07-30

### Added

- Update tasks.
- GitHub Pages config.
- Dependabot config.
- PowerShell module with install command.

### Fixed

- Dotnet-Matrix.Tasks does not fail in empty project.
- PowerShell-Matrix.Tasks does not fail in empty project.
- Wrong file separators for linux.

## [1.1.0] - 2022-03-19

### Added

- Added test reports to pester tests.

## [1.0.0] - 2022-03-13

### Added

- VSCode Tasks.
- GitHub Action Workflows.

<!-- markdownlint-configure-file {"MD024": { "siblings_only": true } } -->
