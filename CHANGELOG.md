# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project aims to
follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- The VSIX of a release carries a signed build provenance attestation: `gh attestation verify SsmsSharedQueries.vsix
  --repo rbritta/ssms-shared-queries` shows the commit and the workflow that built it. The release workflow builds and
  tests in a job with read access only, and signs and publishes in a second one that runs no code from the repository.

### Changed
- The build runs on `Microsoft.VSSDK.BuildTools` 17.14.2142 and the tests on `Microsoft.NET.Test.Sdk` 18.13.0, `xunit` 2.9.3
  and `xunit.runner.visualstudio` 4.0.2; the workflows on `actions/checkout` 7, `actions/setup-dotnet` 6,
  `actions/upload-artifact` 7 and `microsoft/setup-msbuild` 3, and the release is created with the GitHub CLI in place of
  `softprops/action-gh-release`.

### Fixed
- Dependabot's NuGet check failed on every run: it reads the project before a restore, on Linux, where the VS SDK
  build targets do not exist yet, and the project imported them unconditionally. The import now waits for the file.

## [1.2.2] - 2026-11-14

### Fixed
- The package registration (`InstalledProductRegistration`, what the IDE's About box lists) still said version
  1.0.0. It now carries the release version, and a test checks that the assembly, the VSIX manifest, the
  registration and this file agree on it.

### Added
- The GitHub Release notes are this file's section for the tagged version (`tools/release-notes.ps1`, which refuses
  a tag that does not name the version in the manifest), with tests.
- CI prints a coverage summary of the unit-tested code in the job log.
- AGENTS.md (for AI coding agents), TODO.md (the roadmap), issue forms and a weekly Dependabot check of the
  workflows and the test project's packages.

### Changed
- CI runs on every push and pull request with a read-only token, and a newer push cancels the run it replaces.
- The README follows the shape of the author's other projects (badges, a link line, how to develop) and states the
  real test count; the roadmap moved to TODO.md.
- Line endings are LF in the repository, as in the author's other projects; PowerShell scripts and the solution file
  stay CRLF.

## [1.2.1] - 2026-07-27

### Fixed
- The panel now refreshes itself right after a Submit. A query you just submitted used to keep
  reading "new" (with Lock and Mark deprecated greyed out), and an edited one kept crediting the
  previous author, until you clicked Sync; the tree now shows the submitted state immediately.

## [1.2.0] - 2026-07-09

### Added
- **"Open containing folder"** on a query's right-click menu, opening File Explorer with the file
  selected (mirrors the folder's "Open in File Explorer").
- The panel caption now shows the version, e.g. **"SSMS Shared Queries 1.2.0"**, so an update is
  visible at a glance.

### Changed
- **`.ssq` metadata files are now sparse.** A folder only gets a `.ssq` when it actually has
  metadata (a color, a lock, or a deprecation), and the file is deleted as soon as it no longer
  does - for example when you reset a folder's color. New folders no longer seed an empty `.ssq`,
  so the repository is not littered with metadata files in every folder.
- **Folder colors are inherited at read time.** A subfolder shows its parent's color without
  carrying a `.ssq` of its own, and changing a parent's color now flows down to subfolders that do
  not override it. Setting a color no longer offers to cascade it into every subfolder (inheritance
  makes that unnecessary); reset a folder's color to let it inherit from its parent again.

### Fixed
- The Submit dialog no longer mislabels a metadata-only change: clearing a folder's last setting
  reads as "folder settings" (the folder survives), and only a folder that is actually gone on disk
  shows "deleted folder".
- Setting a folder color opens the picker at the color currently shown (its own or inherited)
  instead of black, so confirming without picking a color no longer writes a stray override.

### Note
- A brand-new, still-empty folder is only shareable once it contains at least one query, since git
  does not track empty folders (previously an empty `.ssq` stood in for that).

## [1.1.2] - 2026-07-09

### Fixed
- Hidden dot-folders such as `.git`, `.github` and `.vs` are no longer shown in the tree. This
  matters when the base directory is pointed at the repository root instead of a dedicated queries
  subfolder. Dot-named files and folders are excluded consistently across the tree, the folder
  content checks, and the color cascade, so a stray `.git` never counts as content or gets a
  `.ssq` written into it.

### Changed
- The query scan prunes hidden dot-folders while walking instead of enumerating everything and
  filtering afterwards, so reloading no longer traverses the entire `.git` object store when the
  base directory is the repository root.

## [1.1.1] - 2026-07-01

### Fixed
- A one-line query now reads "1 line" (singular) instead of "1 lines".

### Docs
- Refreshed the panel screenshot.

## [1.1.0] - 2026-07-01

### Added
- **Search by name and contents.** A single search matches both file names and file bodies in
  one pass (no mode to toggle) and runs automatically ~700 ms after you stop typing (Enter still
  searches immediately). Name matching ignores separators, so `allt` finds `all-tables`, and the
  matched span is highlighted in blue. Queries matched by their body get a blue file icon and a
  "Matches file contents" tooltip. Each file is read at most once per search (cached per term).
  The search box has an inline clear (X) and is disabled until a sync has loaded queries.
- **Auto-sync, spinning-gear status, and setup prompt.** The panel syncs automatically when it
  opens and reloads when you apply the repository settings. A slowly spinning gear with a
  "Syncing..." caption shows while a sync runs. Until the repository is configured - or if a
  sync fails - a friendly setup overlay (a link to the options) is shown instead of an error
  dialog, with a message that matches the cause. **Sync**, **Submit** and search stay disabled
  until the repository is configured and loaded.
- **AI collaboration.** An auto-managed `CLAUDE.md` (plus an `AGENTS.md` mirror) is kept in the
  queries folder, telling any AI assistant how to help with the shared queries: it may read,
  comment, and improve `.sql` files locally, but it must never run git - the human reviews and
  **Submits** through the plugin, so the commit history stays a per-person audit trail. The
  guide is version-stamped and refreshed automatically when a newer plugin ships (the first
  teammate to Submit shares the update); delete its first line to keep your own edits. Right-
  click the repo node > **Edit AI rules** to open it. The markdown guides are hidden from the
  `.sql`-only tree and appear as "AI rules (...)" in Submit. See `docs/AI-COLLABORATION.md`.
- **Open in File Explorer** on any folder's right-click menu.

### Fixed
- **Discard folder changes** now also reverts a just-set folder **color** (or lock), which lives
  in a brand-new, untracked `.ssq` file that `git checkout HEAD --` would leave behind. New
  `.sql` queries are still kept.
- **Clicking a highlighted search match no longer crashes SSMS.** Highlighted letters are text
  `Run`s (not visuals); walking up from one to its tree row now handles that instead of throwing.
- **A bug in the plugin can no longer take down the host.** Plugin exceptions in UI handlers are
  contained and logged (the SSMS window stays up) instead of propagating.
- **Search stays responsive and correct:** it no longer re-reads the whole library on every UI
  action while a search is active, refresh requests coalesce instead of being dropped (no stale
  Submit count / colors), and the blue content-match icon stays correct after you edit and save.
- **Only one sync touches the repository at a time,** so applying settings mid-sync can no longer
  race two git processes on the same working tree.
- The local **operation history** is capped (most recent 500) instead of growing without bound.

### Changed
- Right-click menus regrouped: the destructive **Discard** is isolated from the read actions, and
  **Edit AI rules** moved out of the "New..." cluster with verb-prefixed labels.
- More of the logic is extracted into pure, unit-tested helpers (search matching, version compare,
  repo-name / git-identity parsing, conflict and orphan-guide classification); the xUnit suite
  grew from 70 to 155 tests, still run by a plain `dotnet test`.

## [1.0.0] - 2026-06-28

First public release.

### Added
- Object-Explorer-style docked panel: a folder tree of `.sql` queries with a repo
  node (name, branch, ahead/behind), favorites, and per-folder colors.
- **Sync** (pull) and **Submit** (commit + push) with a readable change list, a
  commit-message prompt, and a keep-mine / take-theirs conflict resolver.
- **Open** a query in the SSMS editor (double-click, or right-click > Open);
  **Insert** a query at the editor cursor (right-click > Insert).
- **Search** box that filters the tree by file name and highlights matches in blue.
- **Favorites** (per-user), **folder colors** (inherited, shared), advisory
  **locks**, and a **deprecated** mark (strikethrough), both shared via the repo.
- **Drag-and-drop** moves, **inline rename**, **new file / new folder**, and a
  **Discard changes** that only reverts the uncommitted part of a file (never
  deletes a committed file; restores deleted files via folder discard).
- Live metadata: line count with a `committed -> current` indicator on edit,
  creator / last author from git, and an **Info** dialog with recent commits.
- Local operation **history**.
- A **per-repository local cache**: each Repository URL is cloned into its own
  subfolder, so switching repositories keeps each clone in place.
- Unit-tested pure core: the git porcelain/log parsing, path helpers, the
  Submit-row mapping, and the `.ssq` metadata are dependency-free and covered by
  an xUnit suite (70 tests) that runs with a plain `dotnet test` (no VS SDK).

### Notes
- Microsoft does not officially support third-party SSMS 21/22 extensions; install
  the prebuilt `.vsix` per-machine (see the README).

[Unreleased]: https://github.com/rbritta/ssms-shared-queries/compare/v1.2.2...HEAD
[1.2.2]: https://github.com/rbritta/ssms-shared-queries/compare/v1.2.1...v1.2.2
[1.2.1]: https://github.com/rbritta/ssms-shared-queries/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/rbritta/ssms-shared-queries/compare/v1.1.2...v1.2.0
[1.1.2]: https://github.com/rbritta/ssms-shared-queries/compare/v1.1.1...v1.1.2
[1.1.1]: https://github.com/rbritta/ssms-shared-queries/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/rbritta/ssms-shared-queries/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/rbritta/ssms-shared-queries/releases/tag/v1.0.0
