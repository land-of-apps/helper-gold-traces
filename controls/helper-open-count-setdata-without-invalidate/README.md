# Helper: `removeConversationFromList` writes the open count with `setData` and never invalidates it

<!-- cover:start -->
## At a glance

Helper is a customer support inbox. When a conversation is removed from a list, the dashboard lowers the 'open' count in its browser cache as a guess, but unlike every other update path it never asks the server for the real number afterwards. The sidebar count drifts from the truth by one with each removal until something else refreshes it. PR 806 adds the missing refresh. **Data correctness, caching.** Control case (fixed upstream); captured from the crawl record only.

![What goes wrong](diagrams/issue-flow.svg)

## Recordings

This case was captured from the crawl record only: the upstream repository could not be cloned from this environment, so the code and fix have not been read directly. The defect also lives in the browser cache, which the server-side AppMap recorders do not see.

How it could be recorded: [Recording](#recording).

## Where to look

The defect and the fix are described in the sections below.

---
<!-- cover:end -->

upstream       antiwork/helper
    what it is     Customer support inbox. A Next.js dashboard reads from a tRPC API through
                   TanStack Query. The sidebar shows an open conversation count per
                   category
    stack          TypeScript, Next.js, tRPC, @tanstack/react-query
    BASE           not obtained (see "Access")
    HEAD           not obtained
    pull request   https://github.com/antiwork/helper/pull/806
                   "Fix open count setData missing invalidate call"
    taxonomy       AI-08  cache with no invalidation path
    crawl record   files/crawl-record.json (agent: Devin, kind: fixes, confidence: medium)
    status         captured from the crawl record only
    recordable     not with the server-side AppMap workflow. Browser cache, same class as
                   the Quay case

## Access

Cloning `https://github.com/antiwork/helper.git` failed through this environment's git
proxy with HTTP 403, so the fix commit, its parent, and the surrounding source were not
read. Everything below is from the crawl record. `files/fix.diff` is absent. When access
is available, fill in BASE and HEAD from the PR's merge commit and copy the diff for
`app/(dashboard)/[category]/list/conversationListContext.tsx`.

## The defect, as recorded by the crawl

`removeConversationFromList` in `conversationListContext.tsx` updates the open count
optimistically:

```ts
utils.mailbox.openCount.setData(input, (data) => ({
  ...data,
  [input.category]: data[input.category] - 1,
}));
```

and stops there. The crawl record states that every other mutation path in the dashboard
follows `setData` with `invalidate()`, so the server value replaces the guess on the next
tick, and that the open count query has a stale time. With no invalidate, the decremented
guess is served until an unrelated refetch. After several removals the sidebar count
drifts from the real count by the number of removals since the last full refetch.

## The fix

One line after the `setData` call:

```ts
utils.mailbox.openCount.invalidate();
```

## Why nothing names it

Same reasoning as the Quay case: a client cache whose write path does not reach its read.
Here the write does reach the right key, with a guessed value, and the missing step is the
reconciliation the sibling paths perform. In a trace it is the checklist's sibling-path
shape: `setData` followed by `invalidate` on every mutation path but this one.

## Recording

As for Quay: a jsdom hook test under `appmap-node` with a tRPC client mocked, asserting
`getQueryState(openCountKey).isInvalidated` after `removeConversationFromList`. Not part
of the Linux recording set.

## What is in this folder

    README.md                 this file
    files/crawl-record.json   the AI-08 crawl record, verbatim
