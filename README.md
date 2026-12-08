# flow-sandbox-create

A disposable sandbox for testing the release workflow v2's `flow-setup` skill on a repo with no release yet. Not for real work.

## What runs here

Only scenario F41: `flow-setup` brings the repo under the policy and creates its first release, `release/TSTv1.1`, and that release's epic.

The seed has `main` tagged `TSTv1.0`, no `release/*` branch, no "Release candidate" epic, and one issue already labelled `Release candidate`.

The release story runs in `flow-sandbox`.

## Rules

- Everything here is test data, made and changed by the test harness and the agent under test.
- The repo can't be reset. A re-run of F41 needs a new repo.
- Board: "Flow sandbox" (the account's project 5), shared with `flow-sandbox`. Never The PerfLink.
- Delete this repo when testing is done.

The test design is `release-workflow/v2/test-suite.md` in the owner's notes.
