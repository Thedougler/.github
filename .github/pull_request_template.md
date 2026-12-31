<!-- A briefing that takes one minute to read. Delete Scope or Tradeoffs when it has nothing to say. -->

## Why

<!-- The goal, in the words of the issue or of the person who asked, and what is wrong or missing today. -->

## What changed

<!-- Only what the diff does. Use the smallest view that makes it clear: pseudocode, a call tree, a file tree, Mermaid or a diff sketch. -->

## Scope

<!-- What a reader would expect here and doesn't find, and where it goes instead. -->

## Tradeoffs

<!-- Only the alternatives you rejected that a reviewer would ask about, each with the reason. -->

## Blast Radius

<!-- What this could break outside the diff, and the one fact that makes it safe, with how you proved that fact. -->

**Door:** <!-- two-way: how to undo it; or one-way: what can't be undone -->

## Verification

<!-- One entry for each acceptance criterion of the issue, or without an issue, for each behavior that changed.
     Drive the real app, with the project's verify skill if it has one. Give what you ran on the last commit and the
     result you saw, or a screenshot. "Tests pass" alone proves nothing. -->

- **Criterion:** <!-- as the issue states it -->
  **Before:** <!-- output, screenshot or failing test, without this change -->
  **After:** <!-- the same steps, with it -->

**Tests and checks loosened:** <!-- each one removed, skipped or relaxed, and why; or none -->

**Not verified:** <!-- criteria not met, and what nobody has checked; or nothing -->

Closes #
