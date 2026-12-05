# Mercy AI Development Policy

This document defines the development, testing, versioning, and release rules for Mercy AI before version 1.0.

## 1. Source control and collaboration

- Work on the designated development branch (currently `fdroid-preparation`), not directly on `main`.
- Keep `main` protected and merge changes through the repository's pull-request process.
- Check the current branch and working tree before making source changes.
- Do not overwrite or discard local work that has not been reconciled with the repository.
- Explain significant changes and review the diff before merging.

## 2. Milestone completion

- Each milestone must have a defined scope and acceptance tests.
- A milestone is complete only after its required features have been implemented and its acceptance tests have passed.
- Test on the available target device(s), including low-end Android hardware where practical.
- Record verified results. Do not mark planned, untested, or partially working features as complete.
- Fix regressions before declaring the milestone complete.

## 3. Conditional Semi Alpha policy

A Semi Alpha version is **conditional**, not an automatic step in every milestone.

- If a milestone passes all required tests without blocking errors or unresponsive behaviour, complete that milestone and move directly to the next milestone. **Skip the Semi Alpha version.**
- If the milestone cannot pass its required tests, a Semi Alpha version may be prepared to provide a clearly identified, partially working test build.
- A Semi Alpha build must state which features work, which are incomplete, and which known issues remain.
- Preserve working features where possible; do not describe a Semi Alpha build as a completed milestone.
- Continue fixing and testing the incomplete milestone. Move to the next milestone only after the original milestone's acceptance criteria pass.
- Do not create Semi Alpha builds for cosmetic or otherwise non-blocking issues unless the release notes clearly justify doing so.

Example:
- All tests pass: `0.5 Alpha` → proceed to `0.6 Alpha`. No `0.5 Semi Alpha` is released.
- Required tests fail: `0.5 Alpha` → `0.5 Semi Alpha` for partial testing → continue work on 0.5 → proceed to 0.6 only after 0.5 passes.

## 4. Testing and issue handling

- Test core flows after each meaningful change, not only at the end of a milestone.
- Check for crashes, freezes, unresponsive controls, data loss, permission failures, and broken navigation where relevant.
- Keep a concise list of reproducible issues and the steps needed to verify fixes.
- Re-test affected functionality after a fix and run regression checks on existing working features.
- Never claim that an issue is fixed until the relevant test has passed.

## 5. Builds and release records

- Distinguish development/test APKs from milestone releases.
- Verify that the APK builds, installs, launches, and can be updated as intended before calling it release-ready.
- Keep version name and version code consistent with the project's Android release configuration.
- Document the tested commit, build type, device/Android version when known, test result, and known limitations.
- Do not publish repeated builds without a meaningful change or testing purpose.

## 6. Documentation

- Use `PLAN.md` for the roadmap, milestone scope, task ownership, estimates, and verified progress.
- Use this `POLICY.md` for rules that apply across milestones.
- Update progress only after it has been verified.
- Keep public changelog/release notes separate from internal planning notes, following the project's release plan.

## 7. Stability and scope

- Prioritize reliability, data safety, privacy, and compatibility over adding features quickly.
- Keep the app suitable for low-end supported devices; avoid unnecessary background work and resource usage.
- If a change introduces a serious regression, pause the affected work, document it, and restore a known-working state before proceeding.
