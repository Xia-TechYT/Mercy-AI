# Mercy AI — Development Plan

Branch: `fdroid-preparation`

This file is the shared task tracker for the current development discussion. Tasks are proposals until their owner starts them.

## Task order

| Priority | Task | Owner | Status |
|---|---|---|---|
| 1 | Preserve typed chat text when switching tabs | Claude | Planned |
| 2 | Preserve the current screen and state after device rotation | Claude | Planned |
| 3 | Remove the ineffective `"".equals(page)` check in `buildNavigation()` | Claude | Planned |
| 4 | Implement text-file open, edit, and save functionality | Claude | Planned |
| 5 | Move screen layouts from Java view construction into XML layouts | Project owner | Planned |
| 6 | Improve memory storage so individual notes can be managed and deleted | Unassigned | Pending |
| 7 | Reconcile the local `ResourceManager.java` and OBB patch with the GitHub branch | Unassigned | Pending |
| 8 | Add and verify the Gradle wrapper | Unassigned | Pending |
| 9 | Add F-Droid metadata and complete the repository preparation checklist | Unassigned | Pending |
| 10 | Review release signing, dependency licenses, and reproducible build readiness | Unassigned | Pending |

## Collaboration rules

- Do not modify `main` directly. Work on a dedicated branch and use a pull request for review.
- Claude owns the Java bug fixes and file open/edit/save task listed above.
- The project owner will write the XML layouts.
- Do not edit files outside an explicitly assigned task.
- Do not begin version 0.3 implementation until the project owner explicitly approves it.
- Update this plan when task ownership or status changes.

## Current repository observations

- The current branch contains `MainActivity.java` and an Android build workflow.
- The current branch tree did not contain `ResourceManager.java`, `gradlew`, or `gradle/wrapper/` when this plan was created.
- The checked-in `app/build.gradle` reports version `0.1.0-alpha` with `versionCode 1`; verify and reconcile this with the locally tested 0.2 APK before a release.
- The build workflow currently invokes a separately installed Gradle version rather than the Gradle wrapper.
