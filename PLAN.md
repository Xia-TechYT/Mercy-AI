# Mercy AI — Development Plan

Branch: `fdroid-preparation`

This file is the shared source of truth for task order, ownership, and progress. A planned task is not permission to start it. The project owner must explicitly approve implementation before work begins.

## Immediate task order

| Priority | Task | Owner | Status |
|---|---|---|---|
| 1 | Inspect and reconcile the local OBB patch and `ResourceManager.java` with this branch | Claude | Waiting for project files |
| 2 | Preserve typed chat text when switching tabs | Claude | Planned |
| 3 | Preserve the current screen and state after device rotation | Claude | Planned |
| 4 | Remove the ineffective `"".equals(page)` check in `buildNavigation()` | Claude | Planned |
| 5 | Implement text-file open, edit, and save functionality | Claude | Planned |
| 6 | Move screen layouts from Java view construction into XML layouts | Project owner | Planned |
| 7 | Improve memory storage so individual notes can be managed and deleted | Unassigned | Pending |
| 8 | Add and verify the Gradle wrapper | Unassigned | Lower priority |
| 9 | Add F-Droid metadata and complete the repository preparation checklist | Unassigned | Lower priority |
| 10 | Review release signing, dependency licenses, and reproducible build readiness | Unassigned | Pending |

## OBB and local-source instructions

The OBB work must be investigated **from scratch**. Do not assume the local OBB patch is already part of this GitHub branch, complete, correct, or safe to apply.

1. Wait for the project owner to provide the patch and/or the local `MainActivity.java` and `ResourceManager.java`.
2. Read the supplied files and compare their changes with the current branch.
3. Explain which files and behaviors the patch changes, including any overlap with `MainActivity.java`.
4. Identify conflicts, missing pieces, and risks. Recommend whether to keep, revise, or discard each OBB-related change.
5. Do not blindly apply the patch, overwrite local work, or commit OBB changes.
6. Show the findings and proposed reconciliation to the project owner. Wait for explicit approval before changing repository files.

The local source files are authoritative evidence of the user's current working copy; the GitHub branch is authoritative for what is actually committed. Do not claim a local change is on GitHub until verified.

## Collaboration rules

- Do not modify `main` directly. Work on `fdroid-preparation` or another explicitly approved development branch and use a pull request for review.
- Claude owns the Java bug fixes and text-file open/edit/save task listed above, after the OBB source has been inspected.
- The project owner will write the XML layouts.
- Do not edit files outside an explicitly assigned task.
- Do not begin version 0.3 implementation until the project owner explicitly approves it.
- Before editing, explain the intended changes. After editing, show the diff and wait for review before any further task.
- If repository history or project context is unclear, ask the project owner instead of guessing. This plan is the shared context; do not assume knowledge of unrecorded decisions.

## Future version roadmap

These are planned milestones, not authorization to start them. Scope and order may change after discussion.

| Version | Planned focus | Estimated effort | Status |
|---|---|---|
| 0.3 Alpha | Foundation and stability: startup reliability, bug fixes, signing/update path, offline resources | 3–5 focused development days (provisional; excludes major toolchain/OBB blockers) | Not started — awaiting approval |
| 0.4 Alpha | Settings and personalization: app/voice languages, editable Mercy name, app information | To be estimated | Planned |
| 0.5 Alpha | Memory and chat: conversation persistence, memory management, delete conversations, reliable local storage | To be estimated | Planned |
| 0.6 Alpha | File management: attachments, previews, storage permissions, OBB status and clear missing-file errors | To be estimated | Planned |
| 0.7 Alpha | Voice system: input, language settings, microphone permissions, Sinhala and English recognition tests | To be estimated | Planned |
| 0.8 Alpha | Image and intelligence: image attachments/previews, OCR investigation, unsupported-file handling, offline intelligence research | To be estimated | Planned |
| 0.9 Alpha | Release preparation: bug fixing, low-end performance, privacy/permissions, F-Droid compatibility and dependency/license review | To be estimated | Planned |
| 1.0 | First stable release | To be estimated | Planned |

## Versioning and Semi Alpha rule

Follow `POLICY.md` for the full conditional Semi Alpha policy. In short: if a milestone passes all required tests, skip its Semi Alpha version and proceed to the next milestone. If blocking problems prevent completion, a clearly labelled Semi Alpha may be used for partial testing; continue working on the same milestone until its acceptance criteria pass. A Semi Alpha is not a completed milestone.

Estimates are planning ranges, not promised release dates. The 0.3 estimate is provisional and assumes the OBB/source reconciliation and Android build toolchain do not introduce major blockers. Re-estimate when the source and build environment have been inspected.

## Progress update procedure

- Update the task status when work actually starts, is blocked, is submitted for review, or is completed.
- Record the date, task, owner, concise result, and relevant commit or pull-request link for each meaningful progress update.
- Mark a task complete only after the project owner has reviewed and accepted the result.
- Keep future version progress in this file; do not treat roadmap entries as completed work.
- Do not publish a changelog for versions 0.1–0.9. The public changelog is planned to begin with the 1.0 Alpha release.

### Progress log

No implementation tasks have been approved or completed under this plan yet. Add entries here as verified progress is made.

## Current repository observations

- The current branch contains `MainActivity.java` and an Android build workflow.
- At the time of the initial plan inspection, the branch did not contain `ResourceManager.java`, `gradlew`, or `gradle/wrapper/`.
- The checked-in `app/build.gradle` reported version `0.1.0-alpha` with `versionCode 1`; this must be reconciled with the locally tested 0.2 APK before a release.
- The build workflow invokes a separately installed Gradle version rather than the Gradle wrapper.
- The project owner reported that the local 0.2 APK includes OBB-related `ResourceManager` work. This has not yet been verified against the GitHub branch; inspect the supplied local files before making assumptions.
