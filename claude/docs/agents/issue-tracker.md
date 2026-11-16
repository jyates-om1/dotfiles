# Issue tracker: TUCK for planning, POM for official tickets

User-level configuration (Tucker Yates). Applies to every session on this machine.

Two boards, split by purpose:

| Purpose | Board | Why |
| --- | --- | --- |
| **Wayfinder maps and decision tickets** | Jira **TUCK** ("Tucker Personal", team-managed, project id `10964`) | Planning artifacts. Throwaway once the way is clear; they shouldn't clutter a team backlog. |
| **Official implementation tickets** | Jira **POM** ("PhenOM") | Real work, real sprints, real story points. |

Site: `om1inc.atlassian.net`, `cloudId` = `8b0ed204-0b49-4487-8441-bba94ef664cd`. Pass `cloudId` on
every call. Tools come from the connected Atlassian MCP v2 (`mcp__claude_ai_Atlassian_MCP__*`,
`https://mcp.atlassian.com/v2/mcp`); if it isn't available, say so rather than guessing at ticket
contents. Primary tools (`getJiraIssue`, `searchJiraIssuesUsingJql`, `createJiraIssue`,
`editJiraIssue`, `transitionJiraIssue`, `addOrEditJiraIssueComment`) are called directly. Anything
else (`listJiraIssueTransitions`, `createJiraIssueLink`, `listJiraIssueLinkTypes`, ...) is found with
`discover` and run through `executeRead` / `executeWrite` / `executeDestructive`, with `cloudId`
as a top-level argument beside `name` and `inputs`. `getJiraIssue` defaults to a compact view that
drops custom fields and issue links: pass `view: "evidence"` (or explicit `customfield_*` ids).

Tucker's `accountId`: `6282592b46f77e006f2079d7`.

## Precedence

A repo's own `docs/agents/issue-tracker.md` wins for everything **except** `## Wayfinding
operations`, which this file always owns. Concretely, inside `phenom_api_orchestration_service`:
`to-issues`, `to-prd`, and `triage` follow that repo's doc and `.claude/jira-norms.md` (POM);
`/wayfinder` follows this file (TUCK).

## When a skill says "publish to the issue tracker"

Create a **POM** issue with `createJiraIssue`, following `.claude/jira-norms.md` in
`phenom_api_orchestration_service` — naming, description format, Story Points
(`customfield_10025`), parent epic (`customfield_10008`). Maps are the exception: they go to TUCK
(below).

## When a skill says "fetch the relevant ticket"

`getJiraIssue` by key (either project), or `searchJiraIssuesUsingJql` for queries.

## Markdown, not wiki markup

`createJiraIssue` / `editJiraIssue` with `contentFormat: "markdown"` expect **pure Markdown**. Wiki
tokens (`h2.`, `{{...}}`, `{code}`) render literally. Use `##`, backticks, and fenced blocks.

## Wayfinding operations

Used by `/wayfinder`. Everything below lives in **TUCK**.

- **Map**: an **Epic** in TUCK labelled `wayfinder:map`, its description holding the map body
  (Destination / Notes / Decisions so far / Not yet specified / Out of scope).

  ```
  createJiraIssue(cloudId, projectKey: "TUCK", issueTypeName: "Epic", summary: "<map name>",
                  description: "<map body>", contentFormat: "markdown",
                  additional_fields: { labels: ["wayfinder:map"] })
  ```

- **Child ticket**: a **Task** in TUCK whose `parent` is the map epic — Jira's native parent/child,
  so tickets render in the epic's child panel and on the timeline. Label `wayfinder:<type>`
  (`research` / `prototype` / `grilling` / `task`).

  ```
  createJiraIssue(cloudId, projectKey: "TUCK", issueTypeName: "Task", summary: "<question>",
                  description: "## Question\n\n<...>", contentFormat: "markdown",
                  parent: "<MAP-KEY>",
                  additional_fields: { labels: ["wayfinder:research"] })
  ```

  **Verified 2026-08-31:** the MCP `parent` parameter works for Epic parenting in this
  team-managed project — a Task created with `parent: "TUCK-1"` comes back with
  `fields.parent.key = TUCK-1`. No fallback needed.

- **Blocking**: the native **Blocks** link type (id `10000`, inward phrase "is blocked by"), which
  renders the frontier in Jira's own UI. To say ticket X is blocked by ticket Y:

  ```
  executeWrite(name: "createJiraIssueLink", cloudId,
               inputs: { linkType: "Blocks", inwardIssue: "<Y, the blocker>", outwardIssue: "<X, the blocked>" })
  ```

  Get the direction wrong and the frontier inverts, so check the inward/outward note in the operation's
  `discover` description each time. A ticket is unblocked when every issue on its "is blocked by" list has
  `statusCategory = Done`.

- **Frontier query**: open, unblocked, unclaimed children of the map.

  ```
  searchJiraIssuesUsingJql:
    project = TUCK AND parent = <MAP-KEY> AND statusCategory != Done
    AND assignee IS EMPTY ORDER BY created ASC
  ```

  Then `getJiraIssue` each candidate with `view: "evidence"` (returns `issuelinks`) and drop any with an open "is blocked by"
  link. First remaining in created order wins.

- **Claim**: `editJiraIssue(<TICKET>, fields: { assignee: { accountId: "6282592b46f77e006f2079d7" } })`
  — the session's **first write**, before any work, so concurrent sessions skip the ticket.

- **Resolve**: `addOrEditJiraIssueComment` with the answer, then `listJiraIssueTransitions` (via
  `executeRead`) → `transitionJiraIssue` to **Done**, then `editJiraIssue` on the map epic appending a one-line
  context pointer to **Decisions so far**. Don't hardcode transition ids; TUCK is team-managed and
  they can change.

- **Out of scope**: transition the ticket to Done (a closed ticket is unambiguously off the
  frontier) and add the one-liner to the map's **Out of scope** section, not Decisions so far.

- **Refer by name**: narrate tickets by their Jira summary, not `TUCK-42`. Wrap the key/URL inside
  the name when linking.

### Hand-off to POM

The map's destination is reached when nothing is left to decide. Only then do official tickets get
created in **POM** per `.claude/jira-norms.md`. Link each new POM issue back to the TUCK map with
the **Relates** link type so the reasoning stays reachable:

```
executeWrite(name: "createJiraIssueLink", cloudId,
             inputs: { linkType: "Relates", inwardIssue: "<POM-KEY>", outwardIssue: "<MAP-KEY>" })
```

Cross-project links are fine; only `parent` is project-local, which is exactly why maps and their
tickets both live in TUCK.

## Pull requests as a triage surface

**No.** GitHub Issues aren't used for either project. A PR implements a POM ticket that already
exists.
