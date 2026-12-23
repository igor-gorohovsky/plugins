---
name: pr
description: "Use when writing or updating a PR body."
metadata:
  credits:
    skill: show-me
    author: Dex Horthy
    organisation: Humanlayer
    url: "https://github.com/humanlayer/skills/blob/main/plugins/show-me/skills/show-me/SKILL.md"
    via: "https://github.com/mattpocock/skills/tree/main/skills/engineering/pr"
---

Use this template for writing the PR body:

```markdown
Ticket: <link>

## Goal

<features and refactors: what this makes possible, and what is wrong today, in 2-4 sentences>

## Problem

<fixes, instead of Goal: what is broken, why it happens, why now>

## Summary

<3-6 bullets, one per part that changes>

<diagram, diff-sketch, or tree>

## Review

<details>
<summary><b>Reading order</b></summary>

<files in the order that explains the change, each with what it does>

</details>

## Flows

<details>
<summary><b>Flow 1. <name></b></summary>

<when it runs, a sequence diagram, reading order, "Must hold" rules, tests>

</details>

## Details

<details>
<summary><b>Design notes</b></summary>

</details>

<details>
<summary><b>Deploy</b></summary>

</details>

<details>
<summary><b>Worth knowing</b></summary>

</details>

<details>
<summary><b>Evidence</b>: <result, such as "CI green, 7 of 7 end-to-end scenarios"></summary>

- **Before:** <screenshot/output/failing test run>
  **After:** <screenshot/output/passing test run>

</details>

<details>
<summary><b>Merge danger</b>: <one-way or two-way door>, <blast radius in a few words></summary>

**Door:** <one-way or two-way>

<optional: description>

**Blast Radius:** <one-word description>

<optional: potential ramifications of merge>

</details>
```

## What is open and what is in a dropdown

The open part is a briefing that a reviewer reads in under a minute: the ticket, the Goal or Problem, and the Summary with its visual. Everything else is additional information and goes into dropdowns (`<details>`), grouped under `## Review`, `## Flows` and `## Details`. The model is [Sembly-AI/sembly#12](https://github.com/Sembly-AI/sembly/pull/12).

- **Never hide what changes a reviewer's decision.** These stay open, above the first heading or in the Summary: "for review only", a merge order, a dependency on another PR, a one-way door, a behaviour change in a PR that looks like a refactor.
- **Show a visual change in the open.** One before and after pair goes under the Summary; the other screenshots go into the Evidence dropdown.
- **Scale it to the PR.** Leave out every dropdown and every heading that has nothing to say. A small PR has the Goal or Problem, the Summary, Evidence and Merge danger. Flows are for a PR that changes how several parts work together.
- **Name each dropdown so that a reviewer knows whether to open it.** Use a bold title. Evidence and Merge danger also carry their result on the title line, so it can be read closed.
- **One topic per dropdown.** Use `###` headings inside a long one. Do not nest dropdowns.
- **A dropdown is not a place for a log.** Test-run output, full histories and round-by-round notes stay out of it too.
- **Leave a blank line after `<summary>` and before `</details>`.** Without it GitHub does not render the Markdown, tables and Mermaid inside.

## Keep it current

The body describes the PR as it is now, for a reviewer who reads it for the first time. It is not a log of how the PR got there. After each push that changes the PR, rewrite the parts the push affects, along with the title and the screenshots, so the whole body matches the current diff. Do not add round-by-round history, "this round" or "Updated" sections, or notes on what changed between pushes. A decision that a reviewer needs stays in, written as the current state, not as a change from an earlier version.

## Sections

Skip all preambles and keep prose brief. Use the user's domain language from `GLOSSARY.md`.

### Goal

For a feature or a refactor. Say what is possible or simpler after this PR, then what is wrong or missing today. Write it for a reviewer who does not know the project: no file names, no internal names without a word on what they are.

### Problem

Only for a fix, in place of Goal: a bug, an incident, a regression, log or alert noise. It comes before Summary, so the reviewer knows what is wrong before reading the change. Answer, each in a line or two:

- **What is broken:** the symptom, where, and how much, with a number and its source (a log query, a ticket, a failing test).
- **Why it happens:** the cause in the code, with the file, function or library version that does it. Show a race or a flow as a short call tree or sequence, marking the step that fails.
- **Why now:** what started it (a release, a dependency bump, a config or traffic change, with its date and PR). When nothing changed, say that it is old, how long it has been there, and what made it visible.
- **Who it hurts:** users, callers, alerts, cost, or nobody.

When the fix is not the obvious one (a workaround instead of an upgrade, a filter instead of a root-cause change), say why in the Problem or the Summary.

### Summary

Start with a few bullets, one per part that changes: its name in bold, then what it does now. Say also what does not change when a reviewer would expect it to. Then show one visual, open, not in a dropdown. For a change across folders that is a `diff` file tree with a short comment on each line.

Pick the smallest view that makes the key point clear.

- Show logic or an algorithm as pseudocode:

```text
on(save)
  if content is unchanged
    return cached result
  write new content
  return fresh result
```

- Show runtime control flow as a call tree:

```text
submitForm
  createSession
    persistPrompt
    launchAgent
  navigateToSession
```

- Show UI structure as a component tree, including state and module boundaries that matter:

```text
<SessionPage> (apps/example/src/routes/session.tsx)
  useSessionEvents()
  <SessionToolbar>
    <RunSkillButton> (packages/ui)
```

- Show file responsibility or a broad refactor as a shallow file tree:

```text
src/
├── commands/       # parses user actions
├── sessions/       # owns session state
└── transport/      # sends API requests
```

- Show component interaction, control flow, or data flow with Mermaid:

```mermaid
sequenceDiagram
    participant User
    participant UI
    participant Daemon
    User->>UI: choose command
    UI->>Daemon: send expanded prompt
    Daemon-->>UI: stream result
```

- Use `diff` when the point is what changes and the surrounding shape already exists. Match the diff shape to the topic.

For a component change:

```diff
 <SessionPage>
   useSessionEvents()
   <SessionToolbar>
+    <RunSkillButton />
   <SessionTimeline>
+    <SkillResultCard />
```

For a file-layout change:

```diff
 src/
 ├── commands/
+│   └── show-me.ts       # expands the slash command
 ├── sessions/
-└── transport.ts
+└── transport/
+    ├── client.ts
+    └── stream.ts
```

For a call-tree or call-stack change:

```diff
 submitForm
   createSession
     persistPrompt
+    expandSkillMention
     launchAgent
-  navigateToSession
+  navigateToSession
+    subscribeToEvents
```

For a state or control-flow change:

```diff
 on(save)
-  write content
+  if content is unchanged
+    return cached result
+  write new content
+  invalidate cache
```

- Show the whole block when most of it is new, when omitted context would hide ownership or order, or when the user needs a copyable target shape:

```ts
function expandSkill(command: string): string {
  const skillName = command.slice(1);
  return `use the ${skillName} skill`;
}
```

#### Guidance

Place each visual next to the short text it supports. Keep only the calls, files, props, states, and boundaries needed to answer the user's current question or the options to resolve the current discussion point.

You may use one of these, you may use several, it is unlikely you will use all of them. Use your judgement and don't overwhelm the user.

### Review

How to read the PR. Add only what helps with this one:

- **Reading order:** the files in the order that explains the change, each with what it does.
- **Where the old code went:** a table of old and new places, for code that moved.
- **What changes in behaviour:** a list, for a refactor that also changes behaviour. Name it in the Summary too.
- **Review with an agent:** a prompt to copy, for a PR that is too large to read in one sitting.
- **Checklist:** one box per flow, when several people share the review.

### Flows

One dropdown per flow, for a PR where a request passes through several services or modules. Number them, because reviewers refer to them. Each holds, in this order: when it runs, a Mermaid sequence diagram with `autonumber`, the reading order, the rules that **must hold**, and the tests that prove them. Failures that several flows share go into one table, "When something fails".

### Details

- **Design notes:** decisions a reviewer needs and cannot see in the diff, with the reason.
- **Deploy:** variables, secrets by name, migrations, order, and what to do by hand.
- **Worth knowing:** side effects, limits, removed fields, surprises.

### Evidence

Concrete evidence that the change works. Show a before and after.

Screenshots are S-tier - when the environment is set up for it and the change is visual.

Execution-based evidence is A-tier. Test results, console output. Show the exact test that now fails and passes, using pseudocode.

### Merge danger

Describe whether it's a one-way or two-way door. You can walk back through two-way doors, but not one-way doors. A PR that is cheap to roll back is lower risk. Changes that involve destructive actions or hard-to-reverse decisions are one-way doors.

The blast radius is the potential impact or scope of the changes introduced by this PR. Consider all possibilities. Examples are layout shift, breakages for consumers, mobile responsiveness, etc.
