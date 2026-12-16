# Workers

istack runs every subagent as a **worker**: an interactive agent (Claude Code, pi, or Codex) in its own terminal of Rex or Herdr. You start, steer, and stop each worker yourself with the steps below. The user watches and steers workers from the multiplexer's sidebar, so a worker never runs through the Agent tool.

## Where workers run

- **Rex**, when your session runs in a Rex terminal: the rex MCP tool `here` returns your `sessionId` and `blockId`, and `REX_BLOCK` is set. Every step uses the rex MCP tools. Read `skill://rex/SKILL.md` on the rex server once per session before the first call.
- **Herdr**, when `HC_TERMINAL_ID` is set. Every step uses the `hc` CLI.
- Neither: stop and tell the user that istack needs its agent running inside Rex or Herdr.

## Running code on esh-orchestrator

On esh-orchestrator, workers never run Docker, test stacks, evals or builds locally. They run them on their own exe.dev VM, per the global rule "Heavy work runs on an exe.dev VM" in `~/.claude/CLAUDE.md`, sized by the project's `CLAUDE.local.md`. The VM is shared and small, and a local stack has run it out of memory and killed other workers. Put this rule in the brief of every worker that edits code.

## Roles and seats

`~/.claude/rules/istack-models.md` has one line per role, `<role>: <seat>[, <seat>]`. A label that lists several roles, such as `feature, refactoring`, serves each of them. `/istack:setup-istack` writes the file. When the file or the role's line is missing, use the role's default from [the setup skill](../skills/setup-istack/SKILL.md#role-defaults) and tell the user that rerunning `/istack:setup-istack` writes the line.

A seat is one harness, model, and effort, and it decides the worker's command:

| Seat | Command |
|---|---|
| `<opus\|sonnet\|haiku\|fable> <effort>` | `claude --model <model> --effort <effort> "<first message>"` |
| `inherit-parent` | `claude "<first message>"`, Claude Code on its default model |
| `pi <provider/model> <effort>` | `pi --model <provider/model> --thinking <effort> "<first message>"` |
| `codex <model> <effort>` | `codex -m <model> -c model_reasoning_effort=<effort> "<first message>"`, with `max` written as `xhigh` |

An effort is `low`, `medium`, `high`, `xhigh`, or `max`. Pick the effort for the job. Raise it one step for the hardest or subtlest work, and lower it for routine work. Keep the seat's harness and model, so a mixed panel stays mixed.

A panel role (`arena runners`, `architect runners`, `interrogate reviewers`) runs one worker per seat, in the order the line lists them. A seat's family is `claude` for Claude Code. For pi and Codex it is the model's name after the last `/`, up to its first `-`, `.`, `:` or digit, so `pi openrouter/google/gemini-4-neon high` is `gemini`.

A worker that reads MCP data (Slack, Notion, Sembly, Sentry), a session transcript, or memory, or that needs an exe.dev VM, runs on Claude Code whatever its role's seat, because pi and Codex lack those tools. Take the first Claude Code seat of `judgment and prose` at the role's effort, or `opus <effort>` when that role has none.

## Start a worker

1. **Brief.** Write it to a file. It is the worker's whole context. It opens with the user's goal in your words, then the scope, the done condition, how to verify, what the report contains, the report path, and the notice target (below).
2. **Report.** Create the report's folder, and delete any file already at the report path, so an old report never reads as this worker's.
3. **Name.** Lowercase letters, digits, `-` and `_`, at most 32 characters, and unique among live workers. Under Rex no window in any session may carry the name, so take one snapshot per run (`sessions_list`, then `sessions_view` for each session) and add the names you start. Under Herdr, `hc ls` gives the snapshot.
4. **Directory.** A worker that edits code gets its own git worktree. Pass an absolute path to a directory that exists, because Rex starts a terminal whose directory is missing in the home directory without an error.
5. **Command.** Build it from the seat, per the table above. The first message is the last argument:
   - Claude Code: `/istack:igoroh-mode You are an istack worker named <name>. Read your brief at <brief> and do that work, inside its scope. When the work is done, write your complete final report to <report> in one write, send your notice, then end your turn.` Claude Code runs a slash command only at the start of a prompt.
   - pi and Codex: `Read <igoroh-mode> in full and follow it. ` followed by the same text, where `<igoroh-mode>` is the absolute path of `skills/igoroh-mode/SKILL.md` in this plugin.
   - When `command -v ccw` finds ccw, run a Claude Code worker under it: put the absolute path it prints and `--` before `claude`. ccw suspends the worker while it idles and wakes it on the next line typed into its terminal. The absolute path makes the terminal run the ccw you found, whatever its own PATH holds.
6. **Terminal.**
   - Rex: the worker is a tab of your own session (the `sessionId` from `here`), which suits a panel, or of the session named for its work, such as `AG-<n> <short title>` for a ticket. Its layout is:

     ```
     {_tag: "Terminal", label: <name>, options: {cwd: <dir>, command: [...], exit: {onCompletion: false}}}
     ```

     `exit: {onCompletion: false}` keeps the tab open after the agent exits, so its screen stays readable. Call `windows_create` with the `sessionId`, `windowLabel: <name>`, `focus: false`, and the layout. When the snapshot has no session with that label, call `sessions_create` with `label` and `initialWindows: [{windowLabel: <name>, layout}]` instead. Keep the `sessionId`, `windowId`, and first `blockIds` entry: they address the worker from now on.
   - Herdr: `hc run --bg --json --name <name> --cwd <dir> -- <command...>`. The result's `address` is the worker's terminal.
7. **Trust prompt.** A Claude Code worker in a folder it has not seen can stop at "trust this folder". Once every worker of the run has started, read each Claude Code worker's screen. When the prompt shows, move the selection to "Yes, I trust this folder" (it can start on "No, exit"), press Enter, and read the screen again.

## Notices

A worker tells its starter when it is done, or blocked on something only a person can answer, with one line: `[notice <name>] done|blocked: <result, PR link, or the question>; report <path>`. The brief names the target and how to send it:

- Rex: the starter's `sessionId` and `blockId` from `here`. The worker types the line there as Steer below says, with `terminals_writeLine` for the text.
- Herdr: the starter's `HC_TERMINAL_ID`. The worker runs `hc send <target> "<line>"`. hc also notes the starter on its own when a worker's turn ends (`<hc from="t7 name">`).

Each notice arrives as a new message, so keep working or end your turn. Never block in the foreground waiting on a worker.

Check a worker's state yourself when a notice is overdue or the worker cannot send one:

- Rex: `terminals_programStatus` lists the statuses the agent reports. Its own record (no `id`) in `done`, `blocked`, or `error` ended its turn. One that has sat `idle` for 20 seconds or more was interrupted or never started, which also ends the turn. A record with `id` `ccw` in `idle`, with no record of the agent's own, is a worker ccw holds suspended, as after a Rex server restart: type a line to wake it. `terminals_process` shows a worker that is gone: `lastExit` is set, or the only process is a login shell (`-bash`), because a Rex server restart brings every tab back as a bare shell.
- Herdr: `hc wait <name> --json --timeout 1`, a snapshot rather than a wait. A `status` of `done`, `blocked`, `error`, or `idle` ended the turn. A `reason` of `exit`, or an error of kind `finished`, means the worker exited. An `idle` worker with no turn yet and no report is still starting.

Then act on the outcome:

- **Done, with a report.** Read the report file, not the screen. You own the result. Check its claims and the diff before you relay them.
- **Done, without a report**, or **exited.** Retry once as a fresh worker. A worker still without a report is a gap, and your reply names it.
- **Blocked.** A person is needed. Read the worker's screen and ask the user.

## Read, steer, stop

- **Read.** Rex: `terminals_readTail` with the worker's `sessionId` and `blockId`, and look at the last 40 lines. Herdr: `hc read <name> --lines 40`. Read the screen before you report on a worker, because the user may have typed into it from the sidebar.
- **Steer.** Rex: `terminals_write` with `[<your name>] <text>`, then `terminals_write` with `\r`, because Claude Code takes a typed line as a paste and does not submit it. Read the screen to check it went in. Rex shows the worker no sender, so the prefix says who wrote. Herdr: `hc send <name> "<text>"`. A record of the turn that ended before your message belongs to that turn, so a state check after a message counts only a status newer than the message.
- **Stop.** Once you accept the report, close the worker. Rex: `windows_close` with its `sessionId` and `windowId`. Herdr: `hc kill <name>`, then `hc rm <name>`.

A follow-up or retry goes to a fresh worker whose brief carries the original brief, every later directive, and the prior report. Message an existing worker only when the work needs state that lives in it: its uncommitted changes, or a process it still runs.

## Panels

A panel is several workers on one task shape, such as one per seat, slice, or angle, then optionally a judge or a synthesizer over their reports. Run it with the steps above:

1. Make a run folder, `~/.cache/istack/runs/<skill>-<slug>`. Each worker's brief and report go to `<dir>/<name>.brief.md` and `<dir>/<name>.md`.
2. Start every worker before you collect any.
3. Collect each worker's notice, and retry per the outcomes above.
4. **Verify**, when the skill asks for it. For each report, rerun every finding's command in that worker's directory. Keep a finding only when the output you see shows the failure and the failure breaks the stated intent.
5. **Judge**, when the skill asks for it. Start one more worker on the judge role, at the first seat whose family differs from yours. When you run on Claude, that is the first pi or Codex seat. When every seat is your family, skip the judge and say so. Its brief lists the report paths and the gaps.
6. **Synthesize**, when the skill asks for it. Start one more worker on the synthesizer role. Its brief lists the report paths and the gaps.
7. Stop every worker once you accept its report.
