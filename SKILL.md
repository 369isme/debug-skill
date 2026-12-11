---
name: 'debug-skill'
description: 'Systematic debugging that reproduces, isolates, fixes, and verifies bugs without guesswork'
---

# Prove It Broken, Prove It Fixed: AkunHub Debugging

Find and fix bugs by reproducing them on demand, isolating the cause,
changing one thing at a time, and verifying in the shipped artifact.
This is an original rewrite for Muse work; the source that inspired
it is credited in `CREDITS.md`, and renaming does not erase that origin.

## A Bug Report Is a Claim, Not a Diagnosis

- Reach for this skill when something is broken and the cause is unclear.
- Reach for it when a fix was tried and the bug came back.
- Reach for it when logs, screenshots, or videos show a failure.
- Reach for it when a release must be proven fixed, not hoped fixed.
- Skip it for feature requests wearing a bug costume; name those honestly.
- The report tells you where it hurts, not why. Treat it as evidence.
- Zero-mistake standard: think and verify before installing or shipping.

## Reproducing on Demand, Every Time

- Restate the failure in observable terms: what, where, since when.
- Capture the exact steps, inputs, version, and environment.
- Reproduce it yourself before touching any code.
- If it will not reproduce, gather more evidence instead of guessing.
- Note whether it happens always, sometimes, or only for one account.
- Save the failing screenshot, log, or recording with the report.
- A bug you can trigger on demand is already half fixed.
- A bug you cannot trigger is a research task, not a patch task.

## Cutting the Search Space in Half

- List plausible causes, then design a test that splits the list.
- Check what changed recently: code, assets, config, dependencies.
- Read the actual error and stack trace before forming theories.
- Inspect rendered output, not only source; layout bugs hide in pixels.
- Verify asset identity: the right logo file, not a similar-looking one.
- Test one account, one tab, one window size before testing everything.
- Keep a written log of hypotheses tested and their verdicts.
- Eliminate causes with evidence, never with confidence alone.

## One Change, One Verdict

- Change the smallest thing that could explain the failure.
- Re-run the reproduction immediately after that single change.
- If the bug survives, revert or record before trying the next idea.
- Never stack three fixes and then guess which one mattered.
- Keep unrelated cleanups out of a bugfix; they muddy the verdict.
- Watch for the fix breaking a neighbouring flow, especially login
  sessions that must stay separate per account.
- Honest status throughout: no fake green, no invented test results.
- Get approval before publishing, deleting data, or installing anything.

## Worked Example: The Half-Screen Zoom and the Blurry Logo

AkunHub once rendered at half width when zoomed, and some provider logos
looked blurry or were simply the wrong product mark.

- Reproduce first: set zoom to seventy percent and watch the layout
  occupy only part of the window instead of filling it.
- Split the space: is it the zoom implementation, the container sizing,
  or a fixed-width element refusing to stretch? Test each in turn.
- Find the cause in how zoom was applied, change that one mechanism,
  and re-check at fifty, seventy, one hundred, and one hundred fifty.
- For logos, audit each asset against the true original product mark:
  the OpenAI swirl is not the Codex icon, and a pixel-block shape is
  not the Claude sunburst. Replace wrong files, keep correct ones.
- Prefer sharp vector assets where the real mark exists as one.
- Re-render at actual tile size; a logo that is clear only when large
  is still a bug at the size users see.
- Run the full verification suite and read its output, not its colour.
- Ship only when zoom fills the window and every logo is clear and true.

## Traps: Shotgun Fixes and Green Builds That Lie

- Patching by vibes because the code looks suspicious.
- Declaring fixed because the build passed, without rendering the result.
- Smoke tests that check elements exist but never look at the screen.
- Fixing the symptom in one menu while the same bug lives in five more.
- Swapping in a similar logo and calling it the original.
- Testing only at the default window size and zoom.
- Losing the user's accounts or sessions while fixing something else.
- Hiding a failed verification behind a cheerful summary.
- Asking the user to download every intermediate version to test for you.

## The Verification Gate for a Release

- Re-run the original reproduction steps and watch them pass.
- Check neighbouring flows the fix could plausibly have touched.
- Verify the packaged artifact, not only the development build.
- Confirm version, installer size, and release notes match reality.
- State plainly what was tested, what was not, and what remains risky.
- Batch fixes when more updates are queued; one download, not five.
- If verification fails, say so and keep debugging. Do not ship hope.
- A release is done when evidence says so, in the form users receive.

## Writing Up What Was Wrong So It Stays Fixed

- Record the cause, the fix, and the proof in the project notes.
- Add a regression check where the bug class could return.
- Credit any report, screenshot, or source that pinpointed the issue.
- Note standing rules the bug violated, such as clear original logos.
- Keep GitHub documentation in English; user-facing notes can follow
  the user's language preference.
- Close the loop with the user: what broke, what changed, how it was
  verified, and what to watch for.
- The best debug session makes the same bug boring forever after.

## When the Bug Only Appears on the User's Windows PC

- Believe the user's screenshot; their machine is the real environment.
- Ask for the exact version shown in the app, not the version expected.
- Confirm the installer actually downloaded to the path being run.
- Give one concrete PowerShell block at a time, with expected output.
- Distinguish an old build still running from a new build still broken.
- Check pop-up, permission, and session-partition behaviour in place;
  some failures, like an OAuth window that opens blank before moving
  to HTTPS, only exist inside the real account tab.
- Reproduce the pattern in a test harness before the next release.
- Batch the fix with queued updates so the user downloads once.
- Close only after the user confirms on their own machine.
