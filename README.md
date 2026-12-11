# Prove It Broken, Prove It Fixed: AkunHub Debugging

Bug fixing with evidence at both ends: reproduce the failure on
demand, isolate the cause, change one thing, verify the shipped form.

## Failures This Skill Hunts

- A layout that fills only half the window at a given zoom.
- Logos that are blurry, or the wrong product mark entirely.
- A fix that passed the build but never survived rendering.
- A bug that returned after being declared solved.
- Login sessions or accounts put at risk by an unrelated patch.

## Opening a Prove-It Session

- Copy `SKILL.md` into a Muse chat, or install this folder as a skill.
- Bring the version, exact steps, and a screenshot or log if you have one.
- Expect reproduction before any code changes are proposed.
- Expect one change at a time, each with its own verdict.
- Approve publishing, deleting, or installing before those steps happen.

## What's Inside the Evidence Kit

- Reproduction discipline: no trigger, no confident fix.
- Search-space cutting with tests that split the suspect list.
- A worked example: the half-screen zoom and the blurry logo audit.
- Traps such as shotgun fixes and green builds that lie.
- A release verification gate checked in the packaged artifact.

## Fresh Investigation, Source Credited

This text is an original rewrite developed for Muse work, above all
AkunHub releases where verification scripts, packaged builds, and real
Windows behaviour must agree. It does not reproduce the original
skill. The inspiring source is credited in `CREDITS.md`.

## Reuse Terms for This Playbook

MIT — see `LICENSE`. Keep the credit in `CREDITS.md` when sharing.
