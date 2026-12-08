# helper gold trace examples

<!-- cover:start -->
## The issues in this repository

Each issue has its own folder with its own README and `reproduce.sh`. Pick one, open its folder, and follow "Reproduce it". The pictures are drawn from the recordings in that folder.

### [Helper: `removeConversationFromList` writes the open count with `setData` and never invalidates it](controls/helper-open-count-setdata-without-invalidate/)

Helper is a customer support inbox. When a conversation is removed from a list, the dashboard lowers the 'open' count in its browser cache as a guess, but unlike every other update path it never asks the server for the real number afterwards. The sidebar count drifts from the truth by one with each removal until something else refreshes it. PR 806 adds the missing refresh. **Data correctness, caching.** Control case (fixed upstream); captured from the crawl record only.

[![What goes wrong](controls/helper-open-count-setdata-without-invalidate/diagrams/issue-flow.svg)](controls/helper-open-count-setdata-without-invalidate/)

This case was captured from the crawl record only: the upstream repository could not be cloned from this environment, so the code and fix have not been read directly. The defect also lives in the browser cache, which the server-side AppMap recorders do not see.

Details: [controls/helper-open-count-setdata-without-invalidate/](controls/helper-open-count-setdata-without-invalidate/).
<!-- cover:end -->

AppMap gold trace review cases for helper: each case folder holds the setup files Devin wrote (appmap.yml, the gold trace manifest, focused tests, setup scripts), the recordings, the review, and a `reproduce.sh` that rebuilds it.

How every case is built is in [PROTOCOL.md](PROTOCOL.md). Folder layout is the same as the original `evlawler/goldtrace-examples` repository, so relative paths in the scripts still work.

## Cases

- [`controls/helper-open-count-setdata-without-invalidate`](controls/helper-open-count-setdata-without-invalidate) — from `devin/1790200099-controls-crawl-fix-cases`

Copied from `evlawler/goldtrace-examples` on 2026-11-23. That repository is unchanged and still holds the full history and Devin's original branches.
