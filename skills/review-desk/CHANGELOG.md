# Changelog

What changed in the recipe, newest first. Each entry is dated, and that date is the recipe version. To bring a
build up to date, read the entries after the version it records, and take the ones you want (the `review-desk`
skill walks through it). Section numbers refer to `RECIPE.md` as of that entry.

## 2026-12-29

- **List a dependency bot's PRs with your own (B1).** Renovate's PRs in your repos have no other owner, and the search
  for your PRs missed them, so they sat unmerged. A second search, limited to your own repos, adds them to *Your pull
  requests* with the same buttons, and *Opened by* can narrow to them by branch prefix (`renovate/`).

## 2026-12-28

- **Releases (B9; C1).** Release PRs that a repo's tooling opens (Changesets, release-please, a changelog-fragment
  workflow) are authored by a bot, so the search for your own PRs misses them. They get their own section and tab:
  version, what ships, a two-step *Release*, and *Run checks* for the checks GitHub holds on a PR a workflow opened.
- **Exclude repositories from the page (C1).** The filters could narrow to one repository but not leave one out. A
  folded checklist under them now drops the ticked repositories from every list and count, remembered in the browser.
  Reviews still run for them. The button that resets the other filters is now *Clear filters*, and keeps the exclusions.

## 2026-12-27

- **The watcher hides its own thread after a clean run (A4; watcher prompt step 6).** It runs every half hour, and
  each run left a fresh report in the sidebar that said nothing new. A run where nothing failed now hides its own
  thread; a run with a failure (a command, chat, an `error` line, a launch, send or hide) brings it back into view, so
  the report you need to read is the one you see.

## 2026-12-24

- **Fold *In progress* to one line (B2).** Nothing in it needs the owner, and listed in full it pushed *Waiting* off
  the screen. It now shows its count and a tally of what each PR is doing (sent for changes, merging, with the
  reviewer, CI running); press it to open the list, and the page remembers the choice in the browser. *Waiting*
  still folds only past six rows.
- **Let *Waiting on the author* fold (A7).** It is the author's move, and the list can run long above *Approved*. On
  *All*, its heading folds it to one line with the count. It starts open, and the page remembers the choice in the
  browser. Its own tab always shows the list, and it stays open while you are writing on one of its rows.

## 2026-12-18

- **Find the opening thread without listing everything (B6; fix dispatcher prompt).** Listing every thread on every
  machine outgrew the harness's reply limit, and the dispatcher looped on the same call. It now asks the harness's
  search for the PR URL first, then pages through unsettled threads, then the settled threads in the repo's project
  on each machine, halving the page size when a listing is too large. `fixes claim` adds `opened_by` (a bot or app
  that opened every PR, so there is no thread to find) and `projects` (the repo's project per machine).
- **No *Ask … to review* on an approved PR (B7a).** A PR someone approved, still waiting on its checks, offered to ask
  for another reviewer. Hide the button once `reviewDecision` is `APPROVED`.
- **The page check skips summary entries (C3).** The agent bridge's snapshot lists unnamed summary entries for
  controls it leaves out, including those in closed sections; the headless check counted them as unnamed controls
  and failed.

## 2026-12-06

- **Count a bot that works for you as you (B1).** When an agent opens PRs in the owner's repos as a GitHub App
  (`<app>[bot]`), the search for `author:<you>` drops them. Add `author:app/<app>`, which GitHub ORs with the
  first, and let the merge, update and send-changes buttons and the unanswered-thread check accept the bot as
  the owner.
- **Render every 5 minutes, fetch only what changed (B1; C1).** Rendering every minute spent about 40% of
  the owner's GitHub rate limit; with other tools on the same account it ran out, and reviewed PRs fell back
  into *Needs you* because the render could no longer read the owner's review. The timer now runs every 5
  minutes (buttons still re-render at once), each reviewed PR is fetched again only when its `updatedAt`
  moves or every 30 minutes, and the last copy stands in when GitHub refuses. The stale-page warning waits
  12 minutes.
- **Page the search for your PRs (B1).** At about eighty open PRs GitHub refused the single `first: 100`
  search ("Resource limits for this query exceeded"), and *Your pull requests* went empty. Ask for 25 at a
  time and follow the cursor; three tries per page.

## 2026-12-05

- **No proof of a run (reviewer template, How to review 6).** The reviewer no longer asks authors to show they ran
  the change by hand, or to correct the description's evidence lines. An unrun path goes under *Not checked*; a
  risk only a run would show becomes a request for a test.

## 2026-12-04

- **Ask for a review, and assign yourself (B7a; 2).** Your PRs in repos you don't own get you as assignee when they
  have none (once per PR), and rows GitHub won't merge yet with no review requested get *Ask … to review*: the
  likeliest reviewer on the button, the rest of the allowlist in its menu. A new interview row names the likeliest.

## 2026-12-03

- **Merge queues (B4; B8; gotchas).** Into a default branch with a merge queue, the merge button says *Add to merge
  queue*, uses the queue's method, and enqueues the PR through GraphQL `enqueuePullRequest`, because `merge-async`
  fails there ("Custom merge params are not supported when merging via a merge queue"). A PR already in the queue
  waits with no merge button. A stack merge's agent is told to enqueue each PR and wait for it to merge. Read
  `isInMergeQueue` through GraphQL: `gh pr view --json` doesn't have it.

## 2026-12-01

- **The harness (3, The harness; 2; C1).** What Review Desk asks of an agent harness, as a table: each capability,
  what uses it, and the fallback without it. An orchestrating harness runs every agent as a task and the page links
  into each thread; a session CLI is driven by the script; with neither, stage 1 still works. Thread links are
  built from a template fixed at build time and checked before they show. The interview asks which harness and
  fills in the table.

## 2026-11-30

- **Opened by (6, C1 Filters).** A filter for PRs a coding agent opened under your account, or the rest, known by the
  agent's branch prefix. Ask which agents open PRs, and their prefixes.

## 2026-11-27

- **A failed search for your PRs keeps the last list (8, GitHub gotchas).** B1's search gets a cut-short reply now
  and then, and an empty list in its place told the owner they had no open PRs. Retry up to three times, then keep
  the last good list for up to 10 minutes from when it was fetched.

## 2026-11-25

First published version. It covers:

- **Reviews people ask you for (4):** GitHub, chat and ping triggers; the readiness gate; staging into fenced
  files; one locked-down reviewer thread per author per run; the report format; lanes; posting pinned to the
  reviewed commit; decisions sent back to the reviewer as `calls.md`; opt-in automatic first passes; the chat reply
  through a relay; *Check now*.
- **Your own pull requests (5):** one GraphQL search a minute; ready, needs changes, in progress and waiting, with
  reasons. These include unanswered review threads (review bots such as CodeRabbit only comment), found by a second
  query by thread id, which keeps the rate-limit cost low. Also: CI running made obvious; merge through
  `merge-async`; Update branch and Resolve conflicts; Send changes through a fix dispatcher to the thread that opened
  the PR; review on request.
- **Stacks and features (5, B8):** grouping by base branch, parent issue and issue dependencies; tree order with
  each stacked PR indented under the PR it's built on; no lone merge for a stacked PR, except in GitHub's own stacks;
  *Merge the stack* through one agent; one merge at a time per repo.
- **The page (6):** tabs with *All* as the default, filters, plain-text rendering, loading states, light and dark;
  optional agents on the page through WebMCP, with a confirmation dialog the agent can't see.
- **The server (7)**, **GitHub gotchas (8)**, **build order and checks (9)**.
