<link rel="stylesheet" href="./tabs.css">

# Runtime Guardrails and Production Security

## Hooks (Claude Code 101)

<img src="images/youtube.svg" width="20" height="20" style="vertical-align: middle;" /> [YouTube Video: Hooks in Claude Code](https://www.youtube.com/watch?v=IkaPHiMDazM)

Hooks let you run commands at specific points in Claude Code's lifecycle. The key difference between hooks and everything else covered in this course is that hooks are deterministic — they always run.

### Why Use Hooks

You can tell Claude in your `CLAUDE.md` to run `Prettier` after every file edit. Most of the time it will. But sometimes it won't. A hook makes it happen every single time, no exceptions.

Common use cases include:

* Auto-formatting after file edits
* Logging all executed commands for compliance
* Blocking dangerous operations like modifying production files
* Sending yourself notifications when Claude finishes a task

### How They Work

Hooks are configured in your `settings.json`. You pick an event, optionally set a matcher for which tools it applies to, and provide a command to run. Some of the most common events are:

* **PreToolUse** — runs before a tool call
* **PostToolUse** — runs after a tool call completes
* **UserPromptSubmit** — runs when you submit a prompt, before Claude processes it
* **Stop** — runs when Claude finishes responding
* **Notification** — runs when Claude sends a notification

These are just a few of the events you can hook into — Claude Code supports many more. See the [hooks reference](https://code.claude.com/docs/en/hooks) for the full list.

You configure them by editing `settings.json` directly. The `/hooks` command inside Claude Code opens a read-only list of your configured hooks, so you can check that a new one shows up.

![The settings.json file inside the .claude directory with hooks configuration](images/settings_json_file_inside_claude_dir.jpg)

### A Practical Example

**The most common hook:** auto-formatting after edits. Set a `PostToolUse` hook with a matcher of `"Edit|Write"` so it fires after Claude uses the Edit or Write tool. The command checks the file extension and runs the appropriate formatter: Prettier for TypeScript, gofmt for Go, whatever your project uses.

### Blocking with PreToolUse

`PreToolUse` hooks can **block tool** calls before they execute. Your hook receives the tool name and input as JSON on stdin. The exit code determines the behavior:

* **Exit code 0** — proceed normally.
* **Exit code 2** — block the action. The `stderr` message gets fed back to Claude as feedback so it knows why it was blocked and can adjust.
* **Any other exit code** — a non-blocking error that gets shown to you but doesn't stop anything.

This is how you enforce hard rules. Block writes to a production config directory. Block bash commands that contain `rm -rf`. Block commits to main. Whatever your team needs to be _guaranteed_, not suggested.

![A settings.json file showing PreToolUse and PostToolUse hooks with matchers and commands](images/settings_json_file_showing_pretooluse.jpg)

Here are actual example of `PreToolUse` and `PostToolUse` hooks which could be entered in `.claude/settings.json` file

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            // handles variations of rm -rf, such as rm -rf, rm -fr, rm -r -f, and rm -f -r 
            "command": "if jq -r '.tool_input.command' | grep -qE '(^|[^[:alnum:]_-])rm[[:space:]]+(-[a-zA-Z]+[[:space:]]+)*(-[a-zA-Z]*(r[a-zA-Z]*f|f[a-zA-Z]*r)|-[a-zA-Z]*r[a-zA-Z]*[[:space:]]+(-[a-zA-Z]+[[:space:]]+)*-[a-zA-Z]*f|-[a-zA-Z]*f[a-zA-Z]*[[:space:]]+(-[a-zA-Z]+[[:space:]]+)*-[a-zA-Z]*r)'; then echo 'Blocked: recursive force delete (rm -rf) is not allowed' >&2; exit 2; fi"
          }
        ]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "f=$(jq -r '.tool_input.file_path'); case \"$f\" in *.ts|*.tsx) npx prettier --write \"$f\" ;; esac"
          }
        ]
      }
    ]
  }
}
```

**What each hook does:**
| Hook | Runs | Matches | Effect |
|---|---|---|---|
| `PreToolUse` | Before the tool call | `Bash` | Exits with code 2 if the command contains `rm -rf`. This blocks the call and sends the `stderr` message back to Claude. |
| `PostToolUse` | After the tool call | `Edit`, `Write` | Runs Prettier on `.ts` and `.tsx` files. |

Both commands receive the tool call details as JSON on stdin, and use `jq` to read the field they need. They use POSIX shell syntax, so on Windows you need Git Bash and `jq` installed.

The `rm -rf` check is a rigid, so variants such as `rm -fr` or `rm -r -f` also don't get through. 

### Sharing Hooks with Your Team

Hooks configured in `.claude/settings.json` are project-level and can be checked into your repo. This means your entire team gets the same hooks automatically. Use the `CLAUDE_PROJECT_DIR` environment variable in your commands to reference scripts stored in your project, so they work regardless of Claude's current working directory.

### Recap

Hooks give you deterministic control over Claude Code's behavior. Use `PostToolUse` for auto-formatting and logging. Use `PreToolUse` to block dangerous operations. Configure them in `settings.json` and view them with `/hooks`. And check them into your repo so your team gets them too.

If something needs to happen every time without fail, don't put it in a prompt. Put it in a hook.

## Hooks

<img src="images/youtube.svg" width="20" height="20" style="vertical-align: middle;" /> [YouTube Video: Claude Code Hooks: Turn "Usually Follows" Into "Cannot Skip"](https://www.youtube.com/watch?v=1m0huCacWPs)

Here's the problem with telling Claude to do something in a `CLAUDE.md` file: it's a request, _not a guarantee_. You can write `"always format after editing"` and Claude will usually listen. Usually. But on a long run you're not watching, "usually" isn't good enough. A hook fixes that. A hook is deterministic code that runs at a fixed point in the loop, so it can guarantee behavior instead of hoping for it. It turns a rule from "Claude usually listens" into "Claude can't skip it."

That's the whole pitch. Now let's look at how it actually works.

### The hook events

Claude Code fires around 30 hook events over the course of a session. You don't need to know all of them. There's a small handful you'll reach for again and again, and they line up with points in the agentic loop where you'd want to step in.

Here's how they sit in the loop. A session starts, prompts come in, tools get called, and the turn eventually ends. Each of those moments has a hook you can hang code on.

The ones worth knowing:

* **PreToolUse fires before a tool call**. This is your enforcement primitive. It's the one that can stop something before it happens.
* **PostToolUse fires after a successful tool call.** This is usually where auto-formatting or an auto-lint goes.
* **Stop fires when Claude wants to end its turn.** You can refuse and say "no, you're not done yet" if some condition isn't met. There's a matching **SubagentStop** for when a sub-agent finishes.
* **PreCompact and PostCompact fire before and after compaction**.
* **InstructionsLoaded fires when a `CLAUDE.md` or rule file loads**. Handy for auditing what actually made it into context.
* **SessionStart fires at the start and primes the environment**. Use the `startup` source if you only want it on fresh starts.

One thing that trips people up: to re-inject context after compaction, don't use PostCompact. Use SessionStart with the `compact` matcher. That's the one that actually gets its output back into the conversation.

### PreToolUse: returning a decision as JSON

`PreToolUse` is where the real power is, because it can block a tool call before it runs. The way you talk back to Claude is by printing JSON and exiting zero. The key field is `permissionDecision`, and it takes one of three values:

* `allow` — let the call through
* `deny` — stop the call
* `ask` — hand it back to the user to decide

There's _technically_ a fourth value, `defer`, but it only applies to non-interactive `-p` runs where a calling process pauses the tool and resumes it later. You'll rarely reach for it.

The shape looks like this:

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PreToolUse",
    "permissionDecision": "deny",
    "permissionDecisionReason": "...",
    "updatedInput": {
      "command": "..."
    }
  }
}
```

Notice `updatedInput`. Instead of blocking a call, you can rewrite it. That's how you'd redact a secret out of a bash command and still let it run. One catch: `updatedInput` replaces the whole input object, so you have to echo back the fields you aren't changing, or you'll lose them.

#### Example: all three decisions

Here is one Python hook that returns `allow`, `deny` or `ask` for Bash commands.

**1. Register the hook** in `.claude/settings.json`:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "python \"$CLAUDE_PROJECT_DIR/.claude/hooks/check_bash.py\""
          }
        ]
      }
    ]
  }
}
```

**2. Write the hook script** in `.claude/hooks/check_bash.py`:

```python
import json
import re
import sys


def decide(decision: str, reason: str) -> None:
    print(json.dumps({
        "hookSpecificOutput": {
            "hookEventName": "PreToolUse",
            "permissionDecision": decision,
            "permissionDecisionReason": reason,
        }
    }))
    sys.exit(0)  # the JSON is only read on exit code 0


event = json.load(sys.stdin)  # Claude Code sends the tool call on stdin
command = event.get("tool_input", {}).get("command", "").strip()

# DENY: destructive commands never run
if re.search(r"\brm\s+-(rf|fr)\b", command):
    decide("deny", "Recursive force delete is blocked. Delete specific files instead.")

# ASK: risky but sometimes legitimate, so a human decides
if re.search(r"\bgit\s+push\b", command):
    decide("ask", "This pushes commits to a remote. Please confirm.")

# ALLOW: read-only commands skip the permission prompt
if re.fullmatch(r"git (status|diff|log)( --?[\w-]+)*", command):
    decide("allow", "Read-only git command.")

# Anything else: print nothing, so the normal permission flow applies
sys.exit(0)
```

**3. What goes in and what comes out**

The input on stdin looks like this (trimmed):

```json
{
  "hook_event_name": "PreToolUse",
  "tool_name": "Bash",
  "tool_input": { "command": "rm -rf build/" }
}
```

**Deny**, for `rm -rf build/`:

```json
{"hookSpecificOutput": {"hookEventName": "PreToolUse", "permissionDecision": "deny", "permissionDecisionReason": "Recursive force delete is blocked. Delete specific files instead."}}
```

**Ask**, for `git push origin main`:

```json
{"hookSpecificOutput": {"hookEventName": "PreToolUse", "permissionDecision": "ask", "permissionDecisionReason": "This pushes commits to a remote. Please confirm."}}
```

**Allow**, for `git status`:

```json
{"hookSpecificOutput": {"hookEventName": "PreToolUse", "permissionDecision": "allow", "permissionDecisionReason": "Read-only git command."}}
```

**Points worth remembering**

| Decision | What happens | Who sees the reason |
|---|---|---|
| `allow` | Runs without a permission prompt | The user |
| `deny` | The call is blocked | Claude, so it can try another approach |
| `ask` | The user gets a confirmation prompt | The user |

* **`allow` does not override settings:** deny and ask rules in your permission settings still apply.
* **Exit code 2 also blocks:** the reason is taken from `stderr`, and any JSON on `stdout` is ignored.
* **The regexes are only illustrative:** `rm -r -f` slips past the deny pattern, so don't rely on this as a real security boundary.

### Exit codes, for hooks that don't return JSON

Not every hook needs to speak JSON. For simpler hooks, exit codes do the job. There are three numbers that matter.

* **0 is success**. If standard out is JSON, Claude parses it. Plain text is ignored on most events, but on SessionStart, UserPromptSubmit, and UserPromptExpansion, plain text gets added to context. That's exactly what makes a state-preserver hook work.
* **2 is a blocking error**. Standard error gets fed back to Claude as context. This is the blocking exit code almost everywhere.
* **Anything else is non-blocking**. Standard error gets logged, and Claude carries on.

The one that catches people out is exit code 1. It _feels_ like an error, but it does not block. Claude runs the command anyway. So if you meant to stop something, exit 2, not 1.

A couple more wrinkles. Exit 2 can even block Stop, which is how you tell Claude it's not done. But PostToolUse fires after the tool already ran, so blocking there is too late to stop the call, though it can still feed text back to Claude. And a few events ignore blocking entirely, like Notification and SessionStart. SessionStart shows your standard error to you only, Notification ignores it, and both carry on regardless.

### A real guardrail: redact instead of block

Let's tie it together with something practical. Say you want a PreToolUse guardrail on the Bash tool. The matcher picks the tool to watch, and an optional `if` clause can narrow it to a specific command.

The obvious move is to return `deny` and stop a dangerous call. That's good. But the lesser-known and more interesting move is to return `updatedInput` to rewrite the call. That's how you strip a secret out of a command and still let it run, instead of just refusing.

Here's what that looks like in practice. Claude is asked to run a command that includes a live-looking secret. The hook intercepts it, spots the `sk_live_` pattern, and swaps it for a placeholder before the command ever executes.

The command still ran. The work still got done. But the secret never made it through. That's the difference between blocking and redacting, and it's the kind of thing a hook can enforce every single time.

### Preserving state across a compact

One more pattern worth setting up. When Claude compacts a long conversation, it drops a lot of detail. A SessionStart hook with the compact matcher runs right after compaction. Have it print a short summary of the files you've been working on. That summary goes back into context, so Claude picks up where it left off instead of starting cold.

### Wrapping up

Hooks turn a rule Claude usually follows into one it always follows. Reach past auto-formatting: guard tools with PreToolUse, gate the turn with Stop, and preserve state across a compact. The setup takes a little effort up front, but it pays back the first time it catches something on a run you weren't even watching.

## Hooks as approval gates

The build phase used hooks as guardrails, allowing or blocking actions with no human involved (Stage 3: Build). A hook can also ask, pausing the action until the person running the session confirms it. When the approver is someone else, such as a release manager, the hook looks for their recorded approval and blocks until it exists.

The play sits in Stage 5: Deploy because the release gate is the clearest case, but hooks are not deploy-specific: they run wherever Claude acts. For example, hooks can block edits to migrations and infra without a change ticket during Stage 3: Build, and stop the agent editing test files during a fix task in Stage 4: Test.

### Getting started

* Prerequisites: None.
* Infrastructure: A written list of the approvals the change process requires.

### How to execute it

1. Engineering leadership, with change management and compliance, lists the human approval gates that must survive, such as change management sign-off, release authorization, and edits to protected paths.
2. The platform engineer expresses each gate as a hook, a script that runs before Claude acts that can allow, ask, or block.
3. Team hooks go in `.claude/settings.json` in Git, and non-negotiable hooks go in managed settings owned by the platform or IT admin, where individual engineers cannot switch them off.
4. A block should explain itself, so when a hook stops an action, the reason and the route to approval appear in Claude's output.

### What it looks like

This example is an insurer's customer portal, released to dev, staging, and production. Deployment runs through MCP tools, one server per environment, and each server has a `release` tool.

The entry below is a standalone example in the project's `.claude/settings.json`. Its matcher catches `release` on every server. The empty `args` list makes Claude Code run the script directly instead of through a shell:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "mcp__deploy-.*__release",
        "hooks": [
          { "type": "command",
            "command": "${CLAUDE_PROJECT_DIR}/.claude/hooks/release-gate.sh",
            "args": [] }
        ]
      }
    ]
  }
}
```

The gate itself, `.claude/hooks/release-gate.sh`:

```bash
#!/bin/bash
# Release gate. dev: allow. staging: ask. production: an approved change ticket for this version, or block.
input=$(cat)
tool=$(jq -r '.tool_name' <<<"$input")
version=$(jq -r '.tool_input.version' <<<"$input")
ticket=$(jq -r '.tool_input.ticket // empty' <<<"$input")

decide() {   # decide <allow|ask|deny> <reason>
  jq -n --arg decision "$1" --arg reason "$2" '{hookSpecificOutput: {
    hookEventName: "PreToolUse",
    permissionDecision: $decision,
    permissionDecisionReason: $reason}}'
  exit 0
}

case "$tool" in
  mcp__deploy-dev__release)
    decide allow "dev needs no approval" ;;
  mcp__deploy-staging__release)
    [ "$GITHUB_REF" = "refs/heads/main" ] && decide allow "pipeline release from main"
    decide ask "This ships $version to staging. Approve only if you own this release." ;;
  mcp__deploy-prod__release)
    route="Open a change ticket at https://change.example.com/new for version $version, \
wait for the release manager to approve it, then call release again with that ticket number."
    [[ "$ticket" =~ ^CHG-[0-9]+$ && "$version" =~ ^[0-9a-f]{7,40}$ ]] ||
      decide deny "Production needs an approved change ticket. $route"
    if approver=$(/usr/local/bin/change-ticket show --ticket "$ticket" --format json |
        jq -er --arg v "$version" 'select(.state == "approved" and .version == $v) | .approver' 2>/dev/null); then
      decide allow "$ticket approved by $approver"
    fi
    decide deny "$ticket is not approved for version $version. $route" ;;
  *)
    decide deny "No release rule for $tool. Add one to release-gate.sh first." ;;
esac
```

In the script, `version` and `ticket` are the inputs Claude passes to the `release` tool. `change-ticket` stands for your change system's own command-line tool. The gate depends on the agent having no way to write to the records it reads.

In a non-interactive run nobody can answer an `ask`, so Claude Code denies the call. That is why the gate allows staging from the pipeline on `main`, where the approved merge is the approval.

The gate has a limit. An engineer could set `GITHUB_REF` by hand in their own session, although doing that skips only the prompt they would have answered themselves.

The reason on an `ask` is shown to the person. The reason on a deny is shown to Claude, so the block message names the route to approval for Claude to pass on. The staging result comes first, then production with no ticket:

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PreToolUse",
    "permissionDecision": "ask",
    "permissionDecisionReason": "This ships 4f2c9e1 to staging. Approve only if you own this release."
  }
}
{
  "hookSpecificOutput": {
    "hookEventName": "PreToolUse",
    "permissionDecision": "deny",
    "permissionDecisionReason": "Production needs an approved change ticket. Open a change ticket at https://change.example.com/new for version 4f2c9e1, wait for the release manager to approve it, then call release again with that ticket number."
  }
}
```

### Governance considerations

Hooks are the approval gates. The gate condition is enforced every time, for everyone. Allow and block decisions are logged with a timestamp. The gate also defines what counts as approval, whether that's an approved change ticket or the release manager's sign-off.

### Managed settings for a regulated enterprise

Managed settings for a regulated enterprise, deployed by the platform team via mobile device management (MDM) or the admin console. Engineers cannot edit or override any of the settings therein. See below:

```json
{
  "permissions": {
    "deny": [
      "Read(.env*)", "Read(./secrets/**)",
      "WebFetch", "Bash(curl *)", "Bash(wget *)"
    ],
    "allow": [
      "Bash(git *)", "Bash(make build)",
      "Bash(make test)", "Bash(make lint)"
    ],
    "disableBypassPermissionsMode": "disable"
  },
  "allowManagedPermissionRulesOnly": true,
  "sandbox": {
    "enabled": true,
    "failIfUnavailable": true,
    "allowUnsandboxedCommands": false,
    "network": { "allowedDomains": ["git.internal.example.com", "registry.npmjs.org"] },
    "credentials": {
      "files": [
        { "path": "~/.ssh", "mode": "deny" },
        { "path": "~/.aws/credentials", "mode": "deny" }
      ],
      "envVars": [ { "name": "GITHUB_TOKEN", "mode": "deny" } ]
    }
  },
  "allowManagedHooksOnly": true,
  "disableSideloadFlags": true,
  "allowManagedMcpServersOnly": true,
  "strictKnownMarketplaces": [
    { "source": "github", "repo": "example-corp/approved-plugins" }
  ],
  "requiredMinimumVersion": "2.1.193"
}
```

**What the settings do, in control terms:**

* `permissions.deny` keeps secrets out of the agent's context and blocks arbitrary network egress through tools. `permissions.allow` pre-approves the safe inner loop so the deny list doesn't turn into prompt fatigue.
* `disableBypassPermissionsMode` plus `allowManagedPermissionRulesOnly` means no engineer, project file, or command-line flag can widen the rules.
* `sandbox` covers what permissions cannot. A tool-level deny on WebFetch doesn't stop a shell command reaching the network, whereas the OS-level domain allowlist blocks egress outright, so the two enforce one objective at different layers. `failIfUnavailable` and `allowUnsandboxedCommands` turn the sandbox into a precondition, meaning Claude Code refuses to start when the sandbox cannot initialize and a command that fails inside the sandbox cannot be retried outside it.
* `credentials` handles a case the deny rules miss. `permissions.deny` governs Claude's file tools, but a sandboxed shell command could still read `~/.ssh` or `~/.aws/credentials` by default. This block denies those reads and strips the listed secrets from the environment of sandboxed commands.
* `allowManagedHooksOnly` means only hooks defined in managed settings run; hooks in user, project, and local settings are blocked, including the standalone `.claude/settings.json` example above. To keep this play's approval gate enforced, define it in the managed file's own `hooks` block.
* `disableSideloadFlags` and `strictKnownMarketplaces` mean that any skill, agent, hook, or MCP server on an engineer's machine came through the organization's approved plugin marketplace and not from a home directory. The marketplace allowlist controls what can be installed, and the flags that would sideload a plugin, agent, or MCP config for a single run are rejected at startup.
* `allowManagedMcpServersOnly` makes the agent's tool surface an allowlist owned by the platform team.
* `requiredMinimumVersion` refuses to start on a version below the approved floor, so the controls are enforced by a build the organization has actually assessed.

Treat the example as a starting point to customize to your own environment. Each deny rule removes some capability, and the right balance depends on the data classification of the repo. The settings reference documents all keys, including the managed-only ones.

### How to measure it

For the hooks themselves:

* **Leading indicator:** Time spent waiting on each approval gate. Every hook decision is written to the OpenTelemetry export with a timestamp and an allow or block verdict, so the wait is visible per gate.
* **Lagging indicator:** Gate violations reaching production before and after hooks, from the incident tracker.

## Permission Modes

<img src="images/youtube.svg" width="20" height="20" style="vertical-align: middle;" /> [YouTube Video: Claude Code Permission Modes: When to Run Hands-Off with Auto Mode](https://www.youtube.com/watch?v=IS6larFJBK8)

Permission modes let you decide once what Claude is allowed to run without stopping to ask you. Instead of approving every action one prompt at a time, you pick a mode that matches the job and let Claude work at the level of trust you're comfortable with.

You've already met a few of these modes. Every time you hit shift-tab, you cycle through them: manual, accept edits, and plan. Those cover the everyday, hands-on work. The rest of the modes are where hands-off Claude Code really lives, and the one to reach for there is auto.

### The six permission modes

Here's the full set. Each mode draws a different line between what runs freely and what needs your sign-off.

* **Manual** reads only, without prompting. Everything else asks first.
* **Accept edits** runs reads, file edits, and common file system bash commands without asking. This is for iterating on code that you review after the fact.
* **Plan** researches and proposes changes without editing anything. Reads run freely, and when auto mode is available, auto's classifier reviews the commands Claude runs to explore and lets the approved ones run without a prompt.
* **Auto** accepts everything, with a separate classifier model reviewing most actions before they run.
* **Don't ask** allows file reads inside your working directories and pre-approved tools. Anything that would prompt is auto-denied.
* **Bypass permissions** skips all checks. This is the equivalent of the dangerously-skip-permissions flag. Only run it inside an isolated container or virtual machine.

### Cycling with shift-tab

You don't need to memorize a command for each mode. Press shift-tab to cycle through the everyday ones: manual, accept edits, plan, and auto. The status bar at the bottom always shows which mode you're currently in, so you can glance down and know exactly what Claude is allowed to do.

### How auto mode works

Auto is the hands-off mode. Claude runs on its own, but before most actions execute, a separate classifier model reviews them. The classifier guards intent. It's watching for moves that escalate beyond what you actually asked for.

Here's the kind of thing it's designed to block:

* Production deploys and migrations
* Force pushing, or piping downloaded code straight into a shell
* Sending sensitive data to external endpoints
* Irreversibly destroying files that existed before the session

And it waves through the everyday work: local edits in your project, installing dependencies from your lock file, read-only requests, and pushing to your own branch.

### What the classifier can't do

The classifier checks intent, not correctness. It won't catch whether the code actually works. So if you ask Claude to refactor authentication and it writes broken authentication, the classifier waves it through, because broken isn't dangerous.

That's why you pair auto mode with a stop hook that runs your tests. The two work together:

* Auto mode watches what Claude is trying to do while it runs.
* The stop hook confirms the code actually runs once Claude finishes.

One guards intent before most actions, the other guards correctness after. Auto mode's guardrails are still evolving, so check the docs for the current block and allow lists.

### Don't ask, for unattended runs

Don't ask is the right move whenever no human is around to approve prompts: CI pipelines, scheduled jobs, overnight batches. Claude still runs what needs no approval in Manual mode, such as file reads inside your working directories, plus the tools you pre-approved. Anything that would otherwise prompt gets auto-denied. That's the whole point. Your pipeline keeps moving instead of hanging on an approval no one is there to give.

### Match the mode to the job

There are several permission modes, and you reach the everyday ones by cycling shift-tab. To sum it up:

* **Auto is the hands-off mode**. The classifier checks intent before most actions, and a stop hook checks correctness after.
* **Don't ask** covers unattended pipelines where no one is there to approve.
* **Bypass permissions** belongs only inside isolated containers and VMs.

Pick the mode that fits what you're doing, and let Claude run at that level.

## Trust It: Verifying unsupervised runs

<img src="images/youtube.svg" width="20" height="20" style="vertical-align: middle;" /> [YouTube Video: Claude Code Hooks: How to Trust a Claude Code Run You Did Not Watch](https://www.youtube.com/watch?v=sXonYL7kAoc)

You handed Claude a task and let it run without watching every step. Now it says it's done. Before you ship that work, you need a way to check something you didn't even supervise. That check is what makes hands-off Claude Code safe to rely on.

The idea here is simple: verify in proportion to how much rope you gave the run. If you watched the messages scroll by in a short session, a quick glance is enough. But an unattended run, or a job that fired in continuous integration with nobody in the loop, needs a real check. No one saw what happened, so you have to reconstruct it after the fact.

Here's a way to picture it. The less you watched, the more you verify.

### Keep unattended runs in auto mode

When a run goes unattended at work, keep it in auto mode rather than bypass permissions. In auto mode, the classifier still reviews most actions for danger. That's a safety net worth keeping.

But be clear about what that net does and doesn't do. The classifier never judges whether the code is actually correct. It only flags dangerous actions. So your verification bar stays exactly where it was. Set that bar based on how unsupervised the run was.

### Start with the diff, not the summary

Don't start with Claude's summary of what it did. Start with the diff itself.

1. Run `/code-review` to walk the changes and flag issues.
2. Then put your own eyes on `git diff`.

The trap is a tidy summary that reads perfectly fine, while the actual diff touched a file you honestly didn't expect it to touch. The summary won't tell you that. The diff will.

So read what changed. Read the files that were part of the plan first, then look for anything outside it. A clean write-up is not proof of clean code.

### Turn tests into a gate, not a promise

The real gate on an unsupervised run is whether the tests passed, and whether Claude actually ran them or only claimed that it did. Don't leave that to trust. Wire it as a hook so Claude can't skip it.

A couple of hooks do the job:

* A **stop hook** that runs your tests and refuses to end the turn on a failure.
* A **post-tool-use hook** that lints and type checks after every edit.

The key detail is the exit code. A hook that exits with exit 2 feeds the failure straight back to Claude. Claude reads that failure and fixes it without you asking. Best of all, the check fires on every run, whether or not you remember to ask for it.

### Get a cold second opinion

The sub-agent code review you'd run before a pull request works here too. Point it at an unsupervised run.

Open a fresh session or sub-agent and have it review the changed code with no memory of how the code was built. Because it has no stake in the approach, it catches the things the original run talked itself past. A second reviewer with fresh eyes finds what the author rationalized away.

### Putting it together

Make the check as serious as the run was unsupervised:

* Read the diff yourself.
* Turn the tests into a hook that gates the turn.
* Verify headless runs by their JSON result and exit code.
* Get a cold second opinion on anything that matters.

Do that, and "Claude did it while I wasn't looking" no longer takes faith.

## MCP

<img src="images/youtube.svg" width="20" height="20" style="vertical-align: middle;" /> [YouTube Video: Using MCP on the Claude Platform](https://www.youtube.com/watch?v=hftmYd97LBw)

We have tools, skills, and connectors. So why does MCP exist? At first glance it looks like a second API stacked on top of the API. Fair question — and the answer comes down to who maintains the integration code.

### The maintenance problem

Say your agent needs to pull tasks from Asana, check a Google Calendar, and search Slack — all in one go. With custom tools, you have to write three integrations. That part is doable. The painful part comes after: you also have to maintain those integrations every time one of those services changes its API, which happens often. Congratulations, you're now maintaining a pile of third-party API wrappers.

MCP shifts that maintenance to the service provider. Asana publishes an MCP server. Slack publishes one. Google publishes one. Each server exposes its own tools — with descriptions, schemas, and authentication — through a standard protocol. When their API changes, they update their server. You change nothing.

### Tools vs. skills vs. MCP

These three features do different jobs:

* **Tools** connect Claude to your internal systems — your database, your project tracker, your proprietary APIs. You own the code, so you also own the maintenance.
* **Skills** teach Claude a procedure — your report template, your review checklist. Skills are instructions, not necessarily integrations.
* **MCP** connects Claude to third-party services, where the service provider maintains the integration. You don't write the Asana wrapper — Asana did.

The short version: tools are for your stuff, skills are for your processes, and **MCP is for everyone** else's stuff.

![Comparison cards for Tools, Skills, and MCP, with the MCP card highlighted: connects Claude to third-party services, maintained by the service provider](images/comparison_card.png)

### Connecting to an MCP server

The cleanest way to get a feel for MCP is to point Claude at any MCP server and let it discover what's there. For this example, we'll use the Linear MCP server, with the connection details and auth token stored in a `.env` file.

Two pieces work together in the request. The `mcp_servers` key declares the connection — a type, a URL, a name to refer to it by, and optionally an auth token. Then a tool with the type `mcp_toolset` configures which tools Claude can use from that server. The default is all of them, but if you want to scope it down, this is where you do it.

```json
import os
import anthropic

client = anthropic.Anthropic()

response = client.beta.messages.create(
    model="claude-opus-5",
    max_tokens=1024,
    messages=[
        {"role": "user", "content": "What tools do you have available?"}
    ],
    mcp_servers=[
        {
            "type": "url",
            "url": "https://mcp.linear.app/mcp",
            "name": "linear",
            "authorization_token": os.environ["LINEAR_MCP_TOKEN"],
        }
    ],
    tools=[
        {
            "type": "mcp_toolset",
            "mcp_server_name": "linear",
        }
    ],
    betas=["mcp-client-2025-11-20"],
)

print(response)
```

Notice that we never wrote a single tool schema. Claude introspects the server, gets the list of tools and their schemas back, and picks the right one for the prompt. As of this lesson, the MCP connector is in beta — note the beta header in the request.

Run it, and if your MCP URL points at Linear's MCP endpoint, Claude lists Linear's tools and then calls one. The same works for basically any compliant server. We didn't define a single tool. We didn't write a Linear client. Linear is maintaining that.

![Terminal output listing the Linear MCP server's discovered tools, followed by Claude noting they are Linear project management tools and choosing which to call](images/terminal_output_listing_linear_mcp_servers_tools.png)

### Filtering which tools Claude can use

MCP servers often expose many, many tools — and you don't always want Claude using all of them. Maybe you don't want it to have write permissions, or you just don't want all those tool definitions taking up context.

The fix: disable everything by default, then enable only the specific tools you want. Here's that pattern with a Slack MCP server:

```json
tools=[
    {
        "type": "mcp_toolset",
        "mcp_server_name": "slack",
        "default_config": {
            "enabled": False,
        },
        "configs": {
            "search_messages": {"enabled": True},
            "list_channels": {"enabled": True},
        },
    }
]
```

Now Claude can search Slack and list channels, but it can't post or delete. This is useful when you trust a service for reads but don't want Claude writing on your behalf by accident.

### Recap

* **MCP exists so you don't have to maintain integrations someone else has already built**. The service provider publishes an MCP server and keeps it up to date — you change nothing when their API changes.
* Pick the right feature for the job: **tools for your data, skills for your process, MCP for third-party services**.
* Declare the connection in `mcp_servers` (type, URL, name, optional auth token) and grant access with an `mcp_toolset` entry in `tools`. Claude introspects the server and discovers the tools on its own — no schemas to write.
* Scope down access by setting `default_config: {"enabled": False}` and enabling specific tools in `configs` — handy for keeping a server read-only.
The MCP connector is currently in beta, so include the beta header on your requests.
* Visit **modelcontextprotocol.io** for the list of available servers and to learn more about the protocol.

## Connectors

### What a connector is

A connector gives Claude access to another application (your drive, your wiki, your ticket tracker) so members can bring their live work context into a conversation instead of pasting or uploading it in. That reach is the value and the risk at once, so connector access is controlled at three separate gates. It is also what can drive early adoption: a team that connects a tool early has live context to work with from day one, so enabling a first connector for a group is one of the higher-leverage moves in a rollout.

### The three gates

Between any connector and a member actually using it there are three gates, and all three must be open for Claude to be able to access the connector’s data.

| Gate | What it controls | Set by | If it’s closed |
| :--- | :--- | :--- | :--- |
| **Organization gate** | Whether the connector is available in your organization at all | An Owner or Primary Owner | Nobody sees the connector, regardless of role |
| **Role gate** | Whether a group’s role includes the connector | An Owner or Primary Owner | Some groups have the connector; this member’s group doesn’t |
| **Member gate** | Whether this member has connected their own account, authorizing Claude to act as them | The member | The connector is granted, but not usable until this member connects their account |

Each group’s connector access is set on its custom role’s Connectors tab. Custom roles that were already in place were set to “Always allow” on every connector, so members keep the access they had until you narrow a role; check each role’s Connectors tab. A role you create now starts at “Needs approval” (members confirm each call) on every connector.

### What you control

Within your two gates you hold three controls:

1. The connectors you add to your organization.
2. Per-group scoping: which groups get each one.
3. Where a connector offers it, the access depth: read-only or read-write. In the product, a connector’s write and delete tools are each set to “Always allow”, “Needs approval”, or “Blocked”, so blocking them holds it read-only.

When accessing a connector, Claude inherits the member’s own permissions from the connected service: if a member can’t access a specific file, channel, or record in the source system, that permission boundary carries through the connector too.

Claude Code’s network reach, the allowed domains your platform lead sets in its managed settings (Lesson 6), is the same question applied to the network, so raise it in the same conversation as the connector list.

### Enterprise-managed authorization

By default, the third gate belongs to the member: they connect their own account, and you cannot do it for them. For most organizations that works, but it means you cannot guarantee a connector is actually live for the group you scoped it to.

Enterprise-managed authorization (EMA) closes that gap. Instead of each member connecting their own account, you provision access centrally through your organization’s identity provider: once a connector is enabled, everyone in scope gets it automatically on their first login, with permissions inherited from their existing IdP groups and roles. Offboarding runs through the IdP either way. EMA is available only for connectors whose provider has built support for it, so some connectors on your list will still go through the member gate. Authorize MCP connectors for your entire organization covers what EMA does, which connectors and identity providers support it, and how to set it up (MCP is the open standard connectors are built on).

### Read and write access

Connector access comes in two levels, and they carry different amounts of risk. Read access, the lower-risk of the two, lets Claude see the system: fetch the doc, search the tracker, read the dashboard, etc. Write access lets Claude change it: file the ticket, edit the page, create a new entry, etc. Giving Claude write access means that Claude, acting as the member, can change or overwrite information (in Cowork and in the unified Claude experience, a member still confirms each write unless Allow “Always allow” for connector tools is on) in the connected application. That’s why write access should get a different level of sign-off: consider having the data-risk owner you named in Lesson 2 approve write grants, so the risk is managed by the person who owns it.

Connectors are the most visible change you will turn on: members notice the moment Claude can suddenly access data directly. Announce each connector as it is made available, and be clear about what does and doesn’t change for members: the connector is now available to them, but each member still chooses whether to turn it on. Route requests for new connectors through the access owner you named in Lesson 2.

### Pluto’s connectors

Pluto added its drive and its wiki for every group, read-only, and added the ticket tracker read-write for Engineering, whose workflow files tickets all day, with the risk owner’s sign-off on the write grant. Payments-eng (kept out of Engineering in Lesson 5) stays read-only, and a connector whose data sits outside its remit is left off that group entirely — the tighter posture Payments & Trust takes throughout.

The interactive widget below runs Pluto’s three gates for a single connector: open or close any gate and watch who controls it and what each member experiences.

![Pluto's Gates](images/plutos_gates.png)

**1. Your decision**

Which connectors does each group get, and at what depth: read-only or read-write, per tool?

**2. The choices you can make**

Connector access is ultimately a judgment call about risk: for each connector, ask which group’s work needs write access every week.

| The choice | When you’d choose it | What it means and the impact it has |
| :--- | :--- | :--- |
| Read-only, scoped to the groups whose work lives in that system | Most organizations land here unless the situation below applies. | Read access is immediately useful: fetch and search create real value on their own. This avoids the question of what Claude is allowed to change in your systems while your organization learns what members actually do with the reach. The common pattern is that write comes later, once a workflow has demonstrated the need and the risk owner has signed off. |
| Write, phased in with sign-off | A group’s workflow clearly needs Claude writing into the system (filing tickets, updating pages), and its risk owner is comfortable with it. | The group starts read-only like everyone else, then gets write once the need has shown itself and the risk owner has signed off. Claude can then change that system on members’ behalf, with the risk sitting with the owner who accepted it. |

**3. If you change this later**

Connector settings are freely reversible: the connectors you’ve added, each group’s scoping, and read-only versus read-write all move in your organization settings. Widening costs members nothing. Narrowing, however, ought to be handled with care: revoking write access or removing a connector breaks the workflows members built on it. It is best practice to announce any access changes so members are aware of them.

### Set up resources

When you’ve made the call, set up your organization’s connectors. The connectors you add and each group’s connector scoping live with your groups and their role assignments in Organization settings, and, where you use EMA, that is where the member gate becomes yours to stand up centrally as well.

* [Use connectors to extend Claude’s capabilities](https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities): what a connector is and does from the member side: the thing you are gating.
* [Get started with custom connectors using remote MCP](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp): how a custom connector is built and added, so you know what you are approving.
* [Set up role-based permissions on Enterprise plans](https://support.claude.com/en/articles/13930458-set-up-role-based-permissions-on-enterprise-plans): how custom roles control which connectors each group can use.
* [Authorize MCP connectors for your entire organization](https://support.claude.com/en/articles/15537633-authorize-mcp-connectors-for-your-entire-organization): enterprise-managed authorization — what it does, which connectors and identity providers support it, and how to set it up.
* [Enterprise-managed authorization (MCP documentation)](https://modelcontextprotocol.io/extensions/auth/enterprise-managed-authorization): the standard behind EMA.
* [Configure the sandboxed Bash tool](https://code.claude.com/docs/en/sandboxing): Claude Code’s network reach: the sandbox’s allowed domains in its managed settings, which your platform lead owns.

### Lesson activity

Fill the connector table in your companion: connector, who gets it, and depth (read-only or read-write).

**What to bring your risk owner:** every row with write access: the workflow that needs it, the group that carries it, and the read-versus-write risk framing from the section above.

→ Record this in the work-along companion, section Lesson 7.

Downloads
|||
|:--|:--|
|[Work-along companion (Word)](references/work-along-companion-connectors.docx)<br/><small>The editable Word version of the rollout plan you fill in lesson by lesson.</small>| [Work-along companion (PDF)](references/work-along-companion-connectors.pdf)<br/><small> The same rollout plan as a fillable PDF.</small>|

### What’s next

The next module, Governance, turns inward to how freely members customize Claude itself: the skills they build, how those skills are shared, and the organization instructions that shape Claude for everyone, along with the governance posture that covers all three.


## Claude Tag admin guide

Claude Tag (public beta) is Claude working in your team's Slack channels, with its own accounts in your tools. People tag Claude the way they'd tag a colleague, and Claude Tag picks up the work and follows through in the thread. Hand it standing work and it runs on its own: a Monday-morning routine posts its report before anyone opens Slack. Out of the box, anyone in your Slack workspace can tag Claude, whether or not they have a Claude account, and Claude Tag answers using your team's connected tools, from Google Drive to BigQuery to GitHub. By the end of this guide you'll have paired the workspace, decided who can use Claude Tag, connected its tools, capped its spending, and planned the rollout.

### 1. Before you start

You will need:

* **A Team or Enterprise plan:** individual plans and third-party deployments don't qualify (the prerequisites cover what to do if you don't have one).
* **An Owner (or Primary Owner) in the Claude organization that will hold the pairing:** pairing is Owner-only, and so are access bundles unless you're on Enterprise, where a Claude Tag admin (a member whose custom role has the Claude Tag Admin permission) can manage them and a channel manager can create one for their assigned channel (section 4). Owner status in another Claude organization does not apply.
* **A Slack workspace admin:** installs the app and generates the pairing code. On Enterprise Grid, a Grid org admin also qualifies. The code is single-use and expires 15 minutes after generation, so coordinate to be online at the same time. This person can be the same as the Owner.
* **A funded usage balance:** on a Team plan, Claude Tag won't answer in channels until your organization's usage balance is funded. How channel work bills, and the card-billed vs. invoiced difference, is in Set a spend limit.
* **An IP allowlist entry, filed early:** if a connected service restricts by source IP, add Anthropic's published egress range now; enterprise allowlist changes can take days, and every connected service must be reachable from the internet (network requirements has the range).
* **A Claude organization without Zero Data Retention (ZDR), customer-managed encryption keys (CMEK), or Anthropic's HIPAA configuration for Claude Code and Cowork in local mode:** none of these permits Claude Tag. If other Claude products need them, ask your account team about a separate Claude organization to hold the Slack pairing.
* **`Scheduled tasks (Was Routines)` enabled for your Claude organization (Organization settings › Capabilities › Remote sessions):** Claude Tag requires the feature. Until an admin enables it, every mention and direct message (DM) gets an "unavailable" reply and no work happens.
* **One Claude organization to hold the pairing:** a Slack workspace (or Enterprise Grid) pairs with one Claude organization at a time. If your company has multiple organizations, determine which one holds the pairing before you connect.

#### The six decisions you own

1. **Where Claude Tag lives:** the paired workspace and which channels it works in (sections 3–4).
2. **Who steers it:** Owners hold the admin controls (on Enterprise, they can share most of them through a custom role); channel members shape their own channel from within it (sections 4–5).
3. **What it can touch:** repositories, credentials, connections, and plugins, organized into access bundles and scoped to different levels (section 4).
4. **How it behaves:** ambient or mention-only, controlled by a switch on each channel's Configure page, plus written instructions (section 5).
5. **What it remembers:** channel and workspace memory that you can open, edit, and delete (section 5).
6. **What it costs:** a monthly ceiling for the organization and a limit per channel (section 6).

When a question about Claude Tag comes up later, start by working out which of the six it touches.

### 2. The map: five surfaces, three scopes

Claude Tag's settings are spread across several pages in claude.ai and Slack, each controlling a different type of configuration.

| **Surface** | **Who changes it** | **What it controls** |
| :--- | :--- | :--- |
| The Claude Tag admin page, under Organization settings › Products | An Owner (on Enterprise, a Claude Tag admin can manage most of it; section 4) | Access, custom instructions, the default model, and where Claude Tag may operate, per scope, plus each channel's `Respond automatically` switch |
| The Usage page, under Organization settings › Usage | An Owner or Admin | The organization spend limit, per-channel limits, and the per-channel spend breakdown |
| The `Configure` link, in the footer of Claude's replies in Slack (Grid-shared channels have no `Configure` link) | Channel members in your Claude organization | That one channel's `Respond automatically` switch, its instructions, and its plugins (an Owner or a Claude Tag admin can block member edits to this page) |
| Personal connectors, under Customize › Connectors on claude.ai | Each user | Which of their own tools apply in their one-to-one direct messages with Claude Tag and, after they allow it, for their own tasks in a channel or group DM |
| The Analytics page, under Analytics › Claude Tag | Anyone who can view the Analytics dashboard | Read-only: spend to date and projected, spend by channel, and spend by kind of work |

Channel memory and individual routines aren't created on a settings page: you shape both by talking to Claude Tag in the channel. An Owner can review both (memory files from the ⋯ menu on a workspace's or channel's page, section 5; routines from the Activity page's Scheduled work tab, section 7), and the org-level `Scheduled tasks (Was Routines)` feature itself is switched on by an admin (see Before you start). The settings map is the one-page reference.

#### Access is granted in scopes, and scopes inherit downward

Access is packaged into access bundles: named sets of connections, repository grants, domains, plugins, and instructions. Bundles attach to scopes. There are three scopes:

1. **The Slack page:** the organization-wide root that every channel gets.
2. **A workspace:** everything Claude Tag does in that paired workspace.
3. **A single channel:** just that one room.

Scopes stack downward, so a channel sees the union of everything above it plus its own:

1. **Narrower scopes only ever add:** detaching a channel's bundle removes only that channel's additions; the workspace's and the Slack page's bundles still apply there.
2. **Same host, two credentials, the narrowest scope supplies the credential:** channel beats workspace beats the Slack page, with no fallback. If the winning credential returns a 401 or 403, Claude Tag does not quietly retry with the next one.
3. **Custom instructions concatenate top-down:** Slack first, then workspace, then channel. A channel's instructions add to what's set above it.
4. **A thread keeps what it started with:** a running thread keeps the skills, plugins, and custom instructions it began with, while connections and domain rules apply on every request, so a connection added mid-thread works if you name the service. After any configuration change, test from a new top-level thread.

**A bundle on a public channel is open to everyone who joins:** in most workspaces anyone can join a public channel, so the channel's join policy becomes the effective access control. Keep elevated credentials on private-channel scopes. Check who's in a private channel too: one shared with another company through Slack Connect, or one you've opened to guests, includes people outside your organization (see Guests and Slack Connect in section 4). See [per-channel access](https://claude.com/docs/claude-tag/admins/attach-to-scope).

### 3. Get live: the setup flow, screen by screen

Aside from two moments in Slack itself (installing the app and sending the connect message) and, if you connect GitHub, installing the Claude GitHub App, every setup step runs on one page: claude.ai's Organization settings › Products › Claude Tag (claude.ai/admin-settings). Your pairing is saved if you leave, but your choices on the Launch step aren't.

> **Varies by org:** Connect GitHub and Buy usage credits appear only for some organizations, and without Buy usage credits, Launch carries the spend-limit picker. See the setup steps.

#### Step 1. Pair your Slack workspace

Pairing takes one code. It links your Claude organization to Slack, and Claude Tag joins the workspace like a new member with its own profile.

1. **Add the Claude app to Slack** from the Slack Marketplace. A Slack workspace admin does this.
2. **Invite Claude and send `@Claude connect`:** in a channel with no guests that belongs only to this workspace, run `/invite @Claude` (Claude posts a short welcome), then send `@Claude connect` as a new message with no other text. Claude Tag can decline to reply in guest channels. Claude replies with a one-time pairing code that only you can see.
3. Paste the pairing code into the `Paste the pairing code` field on this screen; `Connected to` and your workspace name appear when it's accepted.
4. Click `Pair workspace`.

**Where Claude Tag can reply**

Pairing covers the whole workspace: after launch, people can tag Claude Tag in any channel it has joined. It joins the public channels you select at launch, if the Launch step lists any; after that, members bring it in one channel at a time, and it joins on its own only where an admin has set an auto-join channel-name rule (section 4). To keep it to channels you choose, for a pilot for example, see [Limit Claude Tag to specific channels](https://claude.com/docs/claude-tag/admins/restrict-access#limit-claude-tag-to-specific-channels). How members add it, and how those joins appear in Slack's audit log, is covered in [What the Claude Slack app can access](https://claude.com/docs/claude-tag/admins/for-slack-admins#where-claude-reads-and-posts).

![Illustration: the pairing step of the Claude Tag setup flow, where an Owner pastes the one-time pairing code from Slack.](images/claude-tag-admin-settings.png)

**What access pairing grants**

Pairing grants Claude Tag no one's existing access. It takes nothing from:

* The Slack admin who installs the app
* The Owner who redeems the code
* Any workspace member's connected tools

It creates a new participant in Slack, tied to your Claude organization, and that participant has no access to your external systems until an Owner (or, on Enterprise, a Claude Tag admin or a channel manager) adds connections. A member's own connectors are separate: they can serve that member's own requests once the member allows it (see Connections and connectors, below).

**Pairing on Enterprise Grid**

On Slack Enterprise Grid, when a Slack Org Owner or Org Admin sends `@Claude connect`, the reply carries two codes:` workspace_…` pairs one workspace, and `enterprise_…` pairs the whole grid. One-to-one DMs work only for people whose home workspace is paired, so pair the grid if they should work for everyone. The [pairing steps in the setup docs](https://claude.com/docs/claude-tag/admins/setup-overview#pair-your-slack-workspace) cover both codes and have the complete walkthrough.

#### After launch: Claude Tag's first tools

Setup doesn't ask for your other tools: you give Claude Tag access to them after launch (Give Claude access to your tools). In those tools, Claude Tag works with its own account, so it acts as itself, not as you.

**Connections and connectors**

**A connection is Claude Tag's; a connector is yours.** The tools you connect on the Claude Tag admin page become connections: Claude Tag's own sign-ins, shared by the workspace or a channel, recording every action under Claude Tag's name for audit and revocation. A connector is a tool on your own claude.ai account, under Customize › Connectors: private to you, and used in your one-to-one direct messages with Claude Tag.

Claude Tag can also offer to use your connectors for a task you asked for in a channel or group DM, after you allow it, and never for anyone else's request. The boundary otherwise runs both ways: your connectors don't do the channel's shared work, and a channel's connections don't follow anyone into a DM.

#### Step 2. Connect GitHub, then choose repositories

If your GitHub organization doesn't yet have the Claude GitHub App, this step appears, and an owner of your GitHub organization installs it here (the setup docs).

**Choose repositories**

Once the app is installed, you land on the repository picker: one row per GitHub organization, with options to connect all or pick specific ones. These grants attach to the workspace you just paired and apply to every channel Claude Tag works in there; on an Enterprise Grid organization-wide pairing they apply across the whole organization instead.

Treat the picker's grants as a floor: a bundle bound to a workspace or channel adds repositories on top, and narrower scopes only ever add. The real ceiling is upstream of any bundle, in the Claude GitHub App installation's repository selection on github.com.

You can skip this step and grant repositories from the admin page later. See [granting repository access](https://claude.com/docs/claude-tag/admins/configure-github#grant-repository-access).

**After launch: create accounts for Claude Tag's other tools**

Claude Tag needs its own account in a tool before it can do the channel's shared work there. A member's own connector to that tool can still serve their requests once they allow it. The account is usually an email address Claude Tag can be invited with; some tools that do not support email accounts offer service accounts instead, which serve the same purpose.

**Create the account and paste its keys**

The work is four sub-steps:

1. Create an email address for Claude Tag.
2. Invite it to each tool the way you'd invite a new hire (scoped to only what it needs).
3. Create an API key as Claude Tag in each tool.
4. On the Claude Tag page, under `Claude’s access`, select the `Connectors` tab and add each key. A service's first key is on in every channel once you save it, so read [where a new connector applies](https://claude.com/docs/claude-tag/admins/add-connections#add-a-connection) first.

[The setup docs](https://claude.com/docs/claude-tag/admins/setup-overview#create-accounts-for-claude%E2%80%99s-other-tools) detail each sub-step; work one tool end to end before starting the next.

**Limit what each account can reach**

For the recommended account pattern per service type, and how to limit each account to only the folders, projects, or spaces Claude Tag should reach, [see creating a dedicated account per service](https://claude.com/docs/claude-tag/admins/add-connections#create-a-dedicated-account-per-service); the [per-service connection guides](https://claude.com/docs/claude-tag/admins/connections/overview) have the exact credential fields and allowed-website values per tool.

#### Step 3. Buy usage credits

Claude Tag runs on usage credits: its channel messages and tool actions draw from your organization's usage balance.

**Load the credits on this setup screen:**

1. Type an amount ($5 or more).
2. Confirm the total.
3. `Buy now` charges your saved card.

You can skip and fund later from the Usage page, but Claude Tag stays silent in channels until the balance is funded. See [Set a spend limit](https://claude.com/docs/claude-tag/admins/set-spend-limit).

> **Varies by org:** invoiced organizations, organizations billing in a currency other than US dollars, and organizations with credits already loaded do not see this step. Instead, the Launch screen shows a monthly spend-limit picker (the setup docs list the options); "Unlimited" is a choice you'd have to make on purpose.

#### Step 4. Launch Claude Tag

If the step lists public channels, select at least one; `Launch Claude Tag` stays unavailable until you do. One more decision, unless you paired a whole Enterprise Grid: the `Let members know they can now tag Claude` toggle, which has Claude Tag DM each member to say it's available. Those messages do not count toward billing. The toggle is on by default; turn it off until your pilot channel is running well and you want wider adoption.

Then press `Launch Claude Tag`.

### 4. Access and identity

After launch, come back to the Claude Tag page (claude.ai's Organization settings › Products › Claude Tag). It's your control room:

* The enable switch for the organization
* The `Direct messages` row, whose `Edit` opens the `Allow direct messages` toggle
* The included-usage meter if you started on a promotion
* Below them, `Claude’s access`, whose `Channels` tab has a page for Slack and for each workspace and channel

#### One toggle decides who may use Claude Tag

On the Slack page's `Advanced` tab, under `Access`, set the restriction toggle: `Restrict to your organization` on a Team plan, `Restrict to roles with Claude Tag` access on Enterprise. The toggle decides who can use Claude Tag, and it applies to channels and direct messages alike:

* **Off (the default):** anyone in the workspace can use Claude Tag in channels, whether or not they have a Claude account, and so can the other company's people in a Slack Connect channel where it answers. Someone who hasn't connected a Claude account, other than a Slack guest, can also DM Claude Tag one-to-one for a limited time on your organization's bill (section 6); after that, Claude Tag asks them to connect one, and their one-to-one DMs then run on that account (the identity model below). In a group DM they can ask without connecting one, and the per-person limits in section 6 don't apply.
* **On:** only Slack users with a Claude account in your organization can.

On Enterprise, every built-in role already grants the `Claude Tag in Slack` capability, so in an organization with no custom roles, turning it on simply limits Claude Tag to your organization's members. To narrow further, create a custom role that grants or withholds the capability; see restrict by role on Enterprise.

If your organization sits under a parent enterprise organization, the same `Access` group also offers `Restrict to your verified domains`. Each connected workspace has a `Disconnect` under `Connected workspaces` on the Slack page's `General` tab. Disconnecting starts deleting that workspace's Claude Tag data right away (your access bundles stay), so read [disconnect a workspace](https://claude.com/docs/claude-tag/admins/workspaces#revoke-a-pairing) before you use it. See [restricting who can use Claude Tag](https://claude.com/docs/claude-tag/admins/restrict-access#restrict-who-can-use-claude).

**Three settings that are easy to mix up**

| **#** | **Setting** | **What it controls** | **Where you set it** |
| :--- | :--- | :--- | :--- |
| 1 | Who can invoke it | Which people can address Claude Tag at all | The member-access toggle (above): `Restrict to your organization` on Team, `Restrict to roles with Claude Tag access` on Enterprise |
| 2 | Where it answers | Which channels and workspaces respond | Each scope's enable switch (`Respond in all channels` on the Slack page, `Enable Claude Tag in this workspace`, or `Enable Claude Tag in this channel`); its `Claude Tag version` under `Advanced`: New or Inherit (use the parent scope's value); a scope still on Legacy, the earlier per-user Claude in Slack, answers in channels only with a retirement notice (see below); in channels with guests or Slack Connect channels, also `How should Claude work in channels with guests` (Guests and Slack Connect, below) |
| 3 | What it can touch | Credentials and repositories | Access bundles bound to scopes, the only one of the three that controls credentials |

**Scope switches and Inherit**

Turning a scope's switch off stops Claude Tag there; a workspace or channel with its own On setting stays on even when the scope above it is off. On the Enterprise plan, launching setup for a single workspace turns that workspace's own switch on.

To make a scope follow the one above it again, set its `Claude Tag version` under `Advanced` back to `Inherit` while its switch is on, or use the `Use inherited setting` link under its switch (an "Inherited: On" or "Inherited: Off" byline there shows what the scope above passes down until you set the switch yourself).

On the Team plan you usually see a single `Respond in channels` switch on the Slack page (`Enable Claude Tag` on Default Slack on the earlier admin page) and no per-scope switches (see [the exceptions](https://claude.com/docs/claude-tag/admins/workspaces#turn-claude-tag-on-or-off-on-the-team-plan)); it turns Claude Tag on or off in the channels of every connected workspace at once.

**Guests and Slack Connect**

Claude Tag is off in any channel that includes a Slack guest unless the scope's How should Claude work in channels with guests is set to Channel only or Full access. Under Channel only and Full access alike, guests can read what Claude Tag posts there. Under Channel only, treat the channel's own instructions, and those in any bundle attached directly to it, as visible to them; under Full access, treat everything the scope inherits as visible too.

The same setting decides whether Claude Tag answers in Slack Connect channels, the ones your workspace shares with another company, so a scope you've opened to guests also answers in its Slack Connect channels. Under Restrict, the default, it stays silent there. Under Channel only or Full access, it answers, but with limited access either way: no memory, skills, repositories, or workspace search, and nothing inherited from the workspace or the organization except a bundle attached specifically for Slack Connect channels.

Where it answers, treat the channel's instructions and everything Claude Tag can use there as available to the other company: their people can read its replies and, unless you've turned on the member-access restriction, ask it for help with its connectors there. Before you turn it on in a Slack Connect channel, or share a channel where it's already on, check the bundles listed on the channel's page and remove the channel from any bundle you don't want used there. For exactly what it can use there, which bundles apply and when it still won't answer, see Slack Connect channels.

Grid-shared channels
Claude Tag answers in a channel shared across your Enterprise Grid's workspaces only when every one of them is paired to your Claude organization, and even then with just the Slack page's settings (workspace and channel bundles, instructions, and memory don't reach it). See grid-shared channels for the guest check, the refusal cases, and why there is no per-channel override.

The Legacy version
Legacy is the earlier Claude in Slack; skip this if your organization never used it. Legacy no longer answers in the channels of a paired workspace, and you can't switch a scope to it. One-to-one direct messages aren't affected, but Claude Tag doesn't answer group DMs in a workspace still set to Legacy.

A channel still set to Legacy, directly or by inheriting it, answers a mention only with a notice that the legacy bot is retired. To bring Claude Tag back there, set Claude Tag version to New on the channel, or on the scope it inherits from: its workspace, or the Slack page (Default Slack access on the earlier admin page). See migrating from the earlier Claude in Slack.

Claude's access: pick a scope, read its access
Under Claude’s access, the Channels tab lists your scopes, and each scope has a page of its own.

The Channels tab: your scopes
The Slack page: at the top is Slack, the organization-wide root. Each paired workspace sits under it with its channels underneath.
Channels appear automatically: whenever Claude Tag is added to a channel in Slack, that channel shows up here as a scope under its workspace, with nothing to create on this page. The search field finds one by channel name or ID.
Add the rest yourself: a public channel Claude Tag isn't in yet can get its page early, from Channels Claude isn’t in in the search results; attach to a channel covers the private-channel caveat.
A scope's page
Each scope's page has a General tab, with the enable switch and the instructions, and an Advanced tab (below). A workspace's or channel's General tab also holds Model, and a channel's holds Respond automatically too:

Model: the model new sessions start on, drawn from the models your organization allows for Claude Code. A scope without its own setting inherits its parent's. For the whole organization, the setting is the Model row on the main Claude Tag page.
Respond automatically (a per-channel setting; workspaces and the organization have no such switch): on by default; turn it off and Claude Tag replies in that channel only when mentioned. Channel members can also flip this by asking Claude Tag in Slack, unless Channel member edits is set to Block.
Each page's Claude’s access table lists every connection (shown as a connector), plugin, skill, repository, and bundle that reaches the scope, with an Inheritance column saying where each comes from. These are Claude Tag's own connections, not anyone's personal connectors (section 3's boundary). Add gives the scope a single item without a bundle, and check or remove what a place has covers removing each item.

Reading a scope's access
A channel's Claude’s access table is the resolved answer: every connection and repository this channel ends up with after the channel's bundles, the workspace's, and the root's are unioned together, each labeled with where it came from. When someone asks "Can Claude reach Datadog from this channel?", open the channel's page and read its table instead of reasoning about inheritance. It covers the channel's shared work; a member's own connectors aren't listed there.

Which credential acts on a host is rule-governed: Claude Tag uses the narrowest scope's credential, with no fallback to a broader one. Keep the map just as legible within a scope by binding one credential per host per scope; then the table reads one-to-one, for you and for any security review.

Illustration: a Slack channel's settings page, showing its General tab and Claude's access table, which lists a bundle's contents and individually added items with their type and where each comes from. It teaches that this table is a resolved view to read directly, not a result to reason out from inheritance rules.
claude.ai/admin-settings/claude-tag/channels/cagt_01Mx7Qd2Rk9WpTz4NbVhJs8Y
←
Back to app
▦
Meridian
▾
Organization settings
Notifications
Organization and access
Billing
Usage
Data and privacy
Capabilities
Git providers
People
Members
Groups
Roles
Products
Claude Code
Claude Tag
Beta
Activity
Plugins
Plugins & skills
Connectors
Directory
Personal settings
← Back to Claude Tag
#eng-platform
Add managers
⋯
General
Advanced
Enable Claude Tag in this channel
When off, Claude won’t respond to @-mentions here. Direct messages aren’t affected.
Inherited: On
Respond automatically
Claude replies here without being @-mentioned. Channel members can also change this by asking Claude in Slack.
Model
Uses Opus (latest) from Slack
Inherit
▾
Channel instructions
Deploys happen via meridian/deploy-tools, never by hand. Open PRs against develop.
Claude’s access
⌕
Search
Type
All
▾
+ Add
Name
Type
Inheritance
▾
P
Platform team tools
Bundle
Added here
D
Datadog
Connector
P
PagerDuty
Connector
Incident runbooks
Plugin
meridian/deploy-tools
Repository
Release notes
Skill
Added here
⋯
meridian/platform
Repository
Inherited from Meridian Engineering
G
GitHub
Connector
Inherited from Slack
The console shown is an illustration of a fictional company; all names and numbers are invented.

The rest of a scope's settings live under Advanced
A scope's Advanced tab holds Claude Tag version: New, plus Inherit on workspaces and channels (a scope can no longer be switched to Legacy; see The Legacy version, above). Other Advanced settings include:

Auto mode allow rules: plain-sentence rules that pre-approve actions Claude Tag's permission checker would otherwise flag or stop. Rules inherit downward, so keep each one narrow (auto mode allow rules has the form and an example).
Environment: the cloud environment the scope's sessions run in, which sets their network access level (see Credentials never reach the sandbox, below).
Channel name rules: two pattern lists on the Slack page and each workspace's page: blocked channel patterns keep Claude Tag out of channels whose names match, and auto-join channel patterns add it to new public ones.
How should Claude work in channels with guests: three values. Restrict, the default, means Claude Tag doesn't reply wherever a guest is present; Channel only lets it answer with only what's set directly on the channel (its own instructions and connections, plus any bundle attached directly to it; treat those as in use while guests are present, and check the channel's bundles before you open it to guests), with nothing inherited from the workspace or the organization, no memory or skills, and the standard environment in place of the scope's own (how Channel only works has the full exclusion list); Full access lets Claude Tag use everything the scope gives it. Even on Full access, workspace search is unavailable while a guest is present, and Channel only takes effect only on scopes set to New. This setting also decides whether Claude Tag answers in Slack Connect channels, with limited access (see Guests and Slack Connect, above).
Channel member edits: whether channel members can edit this channel's settings from the Configure link in Slack. Block on a workspace's page or the Slack page makes the whole Configure page read-only for members across every channel beneath it, and Claude Tag declines to change Respond automatically when anyone asks in Slack (section 5 has the details). A channel manager (on Enterprise, someone an Owner or a Claude Tag admin has delegated that channel's setup to) can still edit the instructions and the default model, and switch Respond automatically, regardless of this setting.
Several of these offer Inherit, which follows the scope above. Environment's picker shows Organization default when unset even if sessions run on an environment set on the workspace or the Slack page (see which environment a channel's sessions use), so check those too when one channel behaves differently from its siblings. See which settings admins control.

Inside a bundle, and who can edit what
Click a bundle to open it. Its page has:

What's in it: the connections (listed as connectors), repositories, domains, and plugins the bundle carries, each added with Add; pick a service, or use Custom connector for anything with an API. A connection's Edit can narrow what it may do by HTTP method and path (add a connection). A domain lets a host through with no credential attached. A domain entry takes the host, plus a port when the service isn't on 443, and allows only read requests until you change its methods.
Where it applies: every place the bundle reaches.
Instructions: text that rides along wherever the bundle applies.
Check Where it applies before you edit a shared bundle.

Who can do what
The built-in Admin role in your Claude organization can't do any of these:

Pair a workspace
Manage access bundles
Open the Activity page or memory files
Those need an Owner (on Enterprise, a Claude Tag admin can also manage access bundles; see below). Spend limits are the exception: an Owner or Admin can set those on the Usage page. On Enterprise, an Owner can delegate in two ways: a Claude Tag admin can administer most of Claude Tag, and a channel manager takes on the setup of the channels assigned to them (both below). Delegate Claude Tag administration has the steps for giving a member the Claude Tag Admin permission, including the permissions to add for someone who is an Admin today, because changing their role to Custom takes them off the built-in Admin role.

Who	What they can do
A Claude Tag admin (Enterprise)	Most of the Claude Tag admin page: access bundles (create, edit, and attach to the organization, a workspace, or a channel); workspace and channel settings, such as instructions and the default model; the switches that turn Claude Tag on or off for every channel, a workspace, or a channel; a channel's Managed by setting (on the Admin tab of its Configure page), which lets other channels write its instructions; channel managers, if the admin's role also sets Identity & Access to Can manage; and a scope's guest setting, to Restrict or Channel only
A channel manager (Enterprise)	Create a bundle for an assigned channel and edit that bundle's connections and plugins (not its repositories, domains, or instructions), plus the channel's own instructions and default model, and, from the channel's Configure page, repositories their own GitHub account is an admin of; organization and workspace settings are read-only for them, and they can't pair a workspace
Channel members	Work from inside the channel: memory, routines, the Configure page
Even on Enterprise, these stay Owner-only: the switch at the top of the Claude Tag page that turns Claude Tag on or off for the whole organization, Allow direct messages, the member-access restriction, pairing or disconnecting workspaces, channel name rules and the bundles on them, Channels Claude can search, and Full access or Inherit for guests.

The full table is in the docs; see permissions by role.

The identity model: Claude Tag acts as itself by default
In a channel, Claude Tag acts with its own service accounts:

Where	Claude Tag's account
In Slack	The Claude app
On code	The Claude GitHub App
In every other tool	The service account you provisioned
Claude Tag doesn't use the requester's own access for a channel's shared work. Two things follow: every action taken through the channel's connections is attributable to Claude Tag, which makes audit clean; and least privilege becomes a decision you make when you connect each tool. Three points to carry into that decision:

Its own accounts: the channel's own connections give everyone in it the same capability, so the shared work doesn't change based on who asked. (A member's own connectors can additionally serve that member's own task, with their approval.)
Grant read broadly, write narrowly: read-only connections across the tools your teams work in are a sound day-one default. Add write access per team's bundle, only where you want Claude Tag changing things, and revisit as it earns trust.
Keep a human as the approver: pull requests Claude Tag opens are authored by the Claude GitHub App, so required-review branch protection still demands a human approval. But it no longer keeps the asker from approving their own request, because GitHub blocks only the PR's author (under Legacy, the asker was the author). To make sure a second person reviews Claude Tag's work, require two approving reviews in the branch protection rule, and dismiss stale approvals on new commits.
Direct messages are the exception. A one-to-one DM has no channel to scope it to, so for someone who has connected a Claude account it runs on that account, with their personal connectors, billed to their seat, and attributed to them, except for pull requests: the Claude GitHub App authors those from DMs too, though it can only reach repositories connected on that user's own account. Someone who hasn't connected a Claude account, other than a Slack guest, can also DM Claude Tag one-to-one for a limited time, on your organization's bill (section 6). That DM runs as Claude Tag itself, with the access bundles a channel they created in that workspace would get and no personal connectors. A group DM, a Slack conversation among several people that includes Claude, works like a channel instead: Claude Tag uses its own service accounts with the workspace's and the organization's access (not any one channel's), and the work bills to your organization.

Channels and group DMs are the shared, service-identity surface and one-to-one DMs are personal, with two exceptions. When a member's own connectors serve their request in a channel or group DM, that work runs with their permissions and under their name. And a one-to-one DM from someone who hasn't connected a Claude account runs as Claude Tag. See how agent identity works.

Credentials never reach the sandbox
Each channel task runs in an isolated sandbox, one per thread, and that sandbox holds no keys. In an Anthropic-hosted environment, when the work needs an outside system the request crosses Agent Proxy, the network boundary, which checks it against your rules and attaches the matching credential there. The model and the sandbox are not handed the key.

A request that matches no connection rule, no domain entry, and no environment setting is blocked, and only HTTP and HTTPS cross at all. See security and data handling.

What Claude Tag can reach: the environment layer starts at the Trusted access network level, a documented set of package registries and developer hosts. For broader access, create an organization-shared environment from the Cloud environments page in Organization settings with a more permissive level (Full access allows any domain) and pin it on the scope. Do not create it at claude.ai/code, where environments belong to your individual account and never appear in the picker.

Allow-all egress, a * domain entry with its ports listed, lets any host through on those ports with no credential, for the methods the entry allows; see allowing all hosts.

Web search runs on Anthropic's servers, outside all these layers; web search vs. network requests explains why Claude Tag can quote a page it can't open.

For companies that handle PHI
If anyone in your Slack workspace handles protected health information (PHI), configure Claude Tag so that it cannot read, search, or connect to places that might include PHI. Claude Tag is in public beta and is not a HIPAA-eligible service under Anthropic's Business Associate Agreement (BAA). Do not submit PHI to Claude Tag.

If your Claude organization has Anthropic's HIPAA configuration applied to Claude Code and Cowork in local mode, Claude Tag isn't available in that organization; ask your account team about a separate Claude organization, without that configuration, to hold the Slack pairing (section 1). The Claude Tag documentation carries the fuller procedures: see Use Claude Tag at a healthcare organization.

What this setup covers: Claude Tag is not BAA-covered, and this configuration doesn't change that: it limits where PHI can reach Claude Tag; whether your deployment meets HIPAA requirements is a determination for your compliance team. This guidance addresses PHI under HIPAA; other rules that may apply to health or clinical data in your workspace are not addressed here. Review it with your own privacy and compliance counsel. For questions, ask your Anthropic account team if you have one, or reach Anthropic Support through the Claude Help Center.

Retention and deletion
Claude Tag retains channel memory and session transcripts (the Zero Data Retention item in section 1), so treat "what Claude can reach" as the boundary to design. Deleting a memory file doesn't delete transcripts, and there is no control that deletes a single thread's transcript.

The deletion controls run from largest to smallest: disconnecting a workspace deletes the workspace's Claude Tag data (sessions and transcripts, memory, channel routines, published artifacts, scopes, and members' account links; the Disconnect control itself is under Connected workspaces on the Slack page's General tab, above), and removing a channel's scope (Remove this scope in the ⋯ menu on the channel's page, if the menu lists it) deletes that channel's transcripts, memory, routines, and published artifacts.

Removing a channel's scope doesn't reach what the channel's sessions left elsewhere: notes saved to shared workspace memory or transcripts in other channels (disconnecting the workspace does delete those). And neither control reaches the pages, tickets, and pull requests Claude Tag created in your connected tools; those live in those tools and are yours to clean up.

What to do if PHI reaches a channel
If PHI does reach a channel, follow Anthropic's steps for PHI posted where Claude can read it, alongside your own incident-response, HIPAA, retention and legal-hold obligations. When you email Anthropic as part of those steps, leave the PHI itself out.

The recommended configuration
Run Claude Tag as an allowlist: turn off Respond in all channels at the top of the Slack page's General tab (Claude's access › Channels › Slack), set any workspace or channel that has its own On setting back to Inherit (the Use inherited setting link under its enable switch, or Claude Tag version under Advanced; on the Enterprise plan, launching setup for a single workspace turns that workspace's switch on), then turn on Enable Claude Tag in this channel on only the channels you approve. A mention anywhere else gets a disabled notice instead of a reply. Per-scope switches are an Enterprise-plan capability. A Claude Tag admin can change them and Respond in all channels too, so give the Claude Tag Admin permission only to people you trust to approve a channel as PHI-free. A Team plan has name-based blocked channel patterns, and Team plans can't enable HIPAA. If PHI may be present in your workspace and you're on a Team plan, don't deploy Claude Tag in that workspace. Whichever plan you're on, turn off Allow direct messages so every interaction happens in channels, where the controls and deletion ladder above apply; the toggle covers group DMs too, and a one-to-one DM from a member who has connected a Claude account runs on that account, with their personal connectors. Turning DMs off doesn't keep members' own connectors out of channels (see "Never connect PHI-bearing systems," below). See allowing or disabling direct messages.
Keep Claude Tag out of PHI's path entirely: with its own Slack access, Claude Tag can read a channel's full history only where it has been added (a member's own Slack connector is covered in the next bullet), so never invite it to a PHI-bearing channel. It can, however, keyword-search public channels across the workspace from the channels it works in that have no guests and aren't Slack Connect channels; that search is the same keyword search any workspace member has, so the allowlist only keeps PHI out of Claude Tag's reach if your workspace policy already keeps PHI out of public channels. If you can't rely on that policy, pair Claude Tag with a separate Slack workspace that has no PHI rather than one in which PHI may appear. Approve PHI-free channels only. In a Slack Connect channel, one your workspace shares with another company, Claude Tag replies only where the channel's How should Claude work in channels with guests value, on the channel or inherited, is Channel only, which an Owner or a Claude Tag admin of your Claude organization can choose, or Full access, which only an Owner can choose, and then with limited access (see "Guests and Slack Connect," above). And Claude Tag is off by default wherever a Slack guest is present; see restricting guest channels.
Never connect PHI-bearing systems: Claude Tag holds no credential of its own for an external system until an Owner (or, on Enterprise, a Claude Tag admin or a channel manager) adds a connection, so leave the EHR and clinical tools unconnected. Read each approved channel's Claude’s access table to confirm the resolved set. Members' own claude.ai connectors are a separate path: once a member allows it, their connectors can serve their own requests in a channel, and each one, Slack included, reaches whatever that member's own account can. No organization setting turns personal connectors in channels off entirely, but a connector you block for your organization under Organization settings › Connectors stays blocked in channels too; count every connector you haven't blocked among the tools that must stay PHI-free. On an Enterprise plan, an Owner can require the requester to review every result before it posts (Require human review of every message, in the Personal connectors settings on the Claude Tag admin page); that limits what reaches the channel, not what Claude Tag reads. See per-channel access and personal connectors in channels.
Review what accumulates: an Owner can open, edit, or delete each workspace's and channel's memory files. The Activity page lists scheduled work, and actions in connected tools land in those tools' own logs under Claude Tag's service accounts (work done with a member's personal connectors is recorded under that member's name instead; section 7). Published artifacts are pages hosted on claude.ai, so anything that reaches one is held by Anthropic until the channel's scope is removed or your organization's retention rules for shared artifacts delete it. See audit and review.
5. What your members will do, and what you control
Claude Tag is an ambient, multiplayer presence: one Claude per channel, shared by everyone in it. Wherever Claude Tag is on, a mention guarantees a reply; it isn't required for one.

What it can see follows the same shape: it reads the channels it has been added to, it can keyword-search public channels across the workspace (the same search any member has, though it can't search from a channel with guests or from a Slack Connect channel; section 4), and it can't read private channels it isn't in. The exception is a member's own request: once they allow it, their own connectors, Slack included, reach whatever their account can (section 4).

When it replies on its own
Where the message is	Does Claude Tag reply without a mention?
A one-to-one direct message	Yes, where DMs are enabled.
A thread it's already in	Yes, until someone quiets the thread.
A channel, top-level	Sometimes, when it judges it can answer the question or pick up the task.
A group DM that includes Claude, top-level	Sometimes, as in a channel.
With Claude Tag enabled for your organization (section 4) and Scheduled tasks (Was Routines) enabled (section 1), four settings decide whether one-to-one DMs work, and all four must allow it:

One-to-one DMs work only if	Where that lives
Allow direct messages is on	The Claude Tag page (section 4)
The person has connected a Claude account, or, in a workspace where Claude Tag is on, is a full workspace member (not a Slack guest) still within the limited time your organization pays for	The identity model (section 4); the limited time is in section 6
The member-access restriction includes them	The member-access toggle (section 4), which applies to DMs too
Their home workspace is paired (Enterprise Grid only)	Pairing, step 1 (section 3)
Group DMs follow the same Allow direct messages toggle and member-access restriction, and they stop wherever Claude Tag is switched off for the workspace; no setting covers group DMs alone. Claude Tag doesn't answer a group DM that includes someone from another company through Slack Connect, one in a workspace still set to Legacy, or, on Enterprise Grid, one whose members share no workspace. Outside Enterprise Grid, a group DM with a Slack guest in it follows the guest setting, so under the default, Restrict, Claude Tag posts its guest notice instead. See group DMs.

Quieting a channel
The volume knob lives where the noise is heard. Anyone in the channel can turn it by telling Claude Tag there; a channel member in your Claude organization can also flip Respond automatically on the channel's Configure page, and an Owner or a Claude Tag admin can switch it on the channel's page in Organization settings. Either way it applies to everyone's threads there. With Channel member edits set to Block, Claude Tag declines to change Respond automatically when anyone asks in Slack, and channel members can't flip it on the Configure page; a channel manager you've assigned can still switch Respond automatically there.

Quiet one noisy thread by saying so in that thread, and remove Claude Tag entirely with /remove @Claude. The exact prompts to paste are in Control when Claude Tag responds.

Claude Tag also understands a short list of commands, sent as @Claude followed by the exact command word: !mute and !unmute quiet a thread or undo it (muting is per thread by design), !restart resets a stuck or wrong-context session, !configure returns the link to this channel's Configure page, and !status asks whether Claude Tag is still working, with an answer only you can see. The full list (including !fork, !help, !feedback, and !scheduled), with each command's exact syntax, is in Commands Claude Tag understands.

Two behaviors surprise people before they read the docs: reacting 👎 to one of Claude Tag's replies mutes that thread (a mention that carries a request brings it back), and when a lot of messages pile up in a channel since Claude Tag last posted there, it stops reading that channel and unprompted replies stop with it; it doesn't announce this, and a mention starts it reading again.

The hard boundaries
Respond automatically and the muting commands are guidance Claude Tag follows, and there is no organization-wide mention-only switch. If your security team wants an enforced boundary, use one of these:

Enforced control	What it stops
The spend limit	New work in a channel once either limit is reached (section 6)
The member-access toggle	Who can use Claude Tag at all (section 4)
A connector your organization blocks under Organization settings › Connectors	That connector, when a member's own connectors serve their request in a channel (section 4, For companies that handle PHI)
Enable Claude Tag in Slack, at the top of the Claude Tag admin page (Enable Claude Tag for your organization on the earlier admin page), turned off	Everything, direct messages included
A scope's enable switch (Enable Claude Tag in this workspace or Enable Claude Tag in this channel), turned off	That workspace or channel; a scope beneath it with its own On setting stays on until set back to Inherit (section 4)
Channel members shape their own channel
Every Claude reply in Slack ends with a footer, and outside Grid-shared channels its Configure link opens a page for that channel. Anyone in the channel who is also in your Claude organization can adjust how Claude Tag behaves there.

The page's two levers are the Respond automatically switch and Channel instructions: standing guidance read in every session there, which outranks channel memory. Instructions cover tone, scope, what to route to a human, and what never to touch. A pilot channel's might read:

Keep answers short and cite the dashboard you used. Only take on reporting questions for this team. Route anything about customer contracts to a human. Never touch production configs.

The rest of the page shows the channel's connections and allowed domains read-only, lets members add plugins, and lists the channel's routines; the tab-by-tab tour is in Configure Claude for a channel.

If you set Channel member edits to Block, the whole page goes read-only for members, the Respond automatically switch included; a channel manager you've assigned can still edit the instructions and the default model, and switch Respond automatically.

Memory: who can see it, and how you review it
Claude Tag records memories as it works (What Claude Tag remembers has the mechanics), and where a memory lands depends on the channel it was made in.

Memory files and transcripts are separate records: deleting a memory file doesn't delete transcripts, and changing a channel between public and private doesn't move what's already saved. Deleting stored data happens at the workspace or channel level (section 4).

Who can see a memory follows two rules:

Public channels can add to the shared workspace memory: a note Claude Tag saves there from one public channel is available when someone asks in another, by design. If that's not what a team wants, that work belongs in a private channel.
A private channel reads the shared workspace memory but writes only to its own store: nothing Claude Tag learns in a private channel leaks into the shared pool.
Direct messages and other workspaces stay separate in both cases.

From the ⋯ menu on a workspace's or channel's page, an Owner can open View memory files to read, edit, or delete the store, and anyone in the channel can curate memory just by asking Claude Tag what it remembers (see checking and correcting memory).

6. Cost aligns with the work Claude Tag does
Channel work and group DM work bill to your organization's usage balance, and a spend limit caps how much of that balance Claude Tag can draw each month. One-to-one direct messages from someone who has connected a Claude account are the exception: they bill to that user's own seat, like the rest of their claude.ai usage.

Someone in the workspace who hasn't connected a Claude account, other than a Slack guest, can DM Claude Tag one-to-one on your organization's balance for a limited time. That ends at whichever comes first: 7 days from their first such DM (or from starting the daily briefs Claude Tag offers them), $50 of usage (or your default limit for channels, if that's lower), or 50 sessions. After that, Claude Tag asks them to connect an account. The usage counts toward the organization-wide limit but doesn't show in the per-channel breakdown. Turning off Allow direct messages, turning on the member-access restriction, or switching Claude Tag off for the workspace stops these DMs; see direct messages from members without a Claude account.

Where the limits live
The money lives on the Usage page, not on the Claude Tag settings page, and that is easy to miss. It holds:

The organization-wide limit for the month
The default limit for channels without their own
One row per channel with its spend against its own limit or the default; a channel whose limit you've set to none shows No spend limit and no usage bar, because only the organization-wide limit applies there
Channel spend counts toward two limits at once, the organization-wide limit and each channel's own, and Claude Tag declines new work in a channel when either is reached. Group DM work counts the same way, with your default limit for channels applying to each group DM.

Limits are enforced at list price and reset each month; for the fine print (negotiated discounts apply on your invoice, and promotional-credit usage shows here as $0.00, so read the List price column on the Analytics page instead), see Set a spend limit.

Illustration: the Usage page for Claude Tag, showing the organization-wide spend limit, the default limit for channels, and each channel's spend this month with its spend limit where one is set.
claude.ai/admin-settings/usage/claude-tag
←
Back to app
▦
Meridian
▾
Organization settings
Notifications
Organization and access
Billing
Usage
Data and privacy
Capabilities
Git providers
People
Members
Groups
Roles
Products
Claude Code
Claude Tag
Beta
Plugins
Plugins & skills
Connectors
Directory
Personal settings
Usage › Claude Tag
Claude Tag
Beta
← Back to Usage
See spend trends in Analytics →
Slack spend counts toward two limits at once: the org-wide Slack limit below, and each channel’s own spend limit. Claude stops responding in a channel when either limit is reached.
Org-wide limit ⓘ
$979.60
of
$
2000
Save
Remove limit
Resets at the start of each month. · Changes take effect immediately.
Channels
Workspace
All workspaces
▾
⌕
Filter channels
+
Default spend limit
$
500
/mo
Save
Channel
Workspace
▼Spend this month
Spend limit
Usage
#eng-platform
C08KZ2PLATF
Meridian Engineering
$418.20
$450.00
93%
Near limit
✎
#data-analytics
C07DA1LYTCS
Meridian Engineering
$262.85
Default
53%
#C0B7QXR8LNP
Private or unlisted channel
Meridian Engineering
$188.10
$300.00
63%
#support-triage
C05SUPP0RTX
Meridian Engineering
$96.40
Default
19%
#general
C02GENERAL0
Meridian Engineering
$14.05
No spend limit
–
Showing 1–5 of 5
This page shows list-price spend against your limits; the Analytics dashboard shows discounted billed spend.
The console shown is an illustration of a fictional company; all names and numbers are invented.

Varies by org: if your organization bills through a reseller, funding and limits are handled through the reseller and the Usage page isn't available.

What happens at a limit, and how spend is attributed
Claude Tag declines work that would cross a limit: it tells the requester in the thread. They can ask an admin for more, and the admin's notification says whether the balance or the limit caused the block. A separate throughput limit can also pause work; the reply names a short wait, and raising the spend limit doesn't clear it. See rate limits versus the spend limit.
Spend is shown per channel, not per user: on an Enterprise plan you can also pull per-user rows from the Analytics API's cost report grouped by claude_tag_user_id; see attributing costs to users in the docs for how work maps to people. Structure channels so each maps to a team, and the per-channel breakdown reads as your per-team report, with per-channel limits acting as team budgets.
Lowering spend in a high-volume channel
A channel where Claude Tag follows every message uses more of the budget than a mention-only channel, because it starts more working sessions on its own (reading the channel itself isn't billed). Where volume is high and value is low, turning off Respond automatically is your first lever, before the limit.

7. Review what Claude Tag has done
The Activity page (under Claude Tag in Organization settings) is the organization-wide view of:

Scheduled work
Memory files
An hourly export of the network calls Claude Tag made through Agent Proxy
The page opens for Owners, not the built-in Admin role. The docs' Review what Claude Tag has done page details each tab.

Where each task is recorded
The Activity page does not log every task and who asked for it. That record lives in four places:

The Slack thread: Claude Tag works in the open. The plan, progress, and the result are in the thread, visible to anyone in the channel. For a task that used a member's personal connectors, the thread has the result Claude posted, and the detailed work lives in a session only that member can open.
The work itself: posts come from the Claude app; commits and pull requests show the Claude GitHub App and link back to the Slack thread. Who can open a published artifact follows access to the source channel, with no share setting to change; see artifact visibility in the security and data handling docs.
Each system's own log: because you provisioned the service accounts, what Claude Tag does through a connection shows up in that tool's own audit log the same way any user's actions do, under the account your security team already watches. Work done with a member's personal connectors is recorded under that member's name instead.
Your Claude organization's audit log (admin changes, not tasks): read through the Compliance API, it records workspace disconnects, scope removals, and what channel managers change.
8. Rollout: widen in rings, each one earns the next
Nothing here is a big-bang install. The organization ceiling is set once; everything after is a channel at a time, at the pace teams pull it. Ring one is a single pilot channel your own admin team lives in; you'll notice every quirk because you're in the room. Ring two is one team with real work in their channel and their own instructions. Ring three is everyone who asks, and by then budgets and habits are boring, which is the goal.

Day one: complete this checklist in order.

Pair the workspace: pairing covers the whole workspace, so once you've launched (item 3), limit Claude Tag to the pilot channel. If the Slack page shows a single Respond in channels switch instead, you can't limit Claude Tag this way, so use blocked channel patterns to keep it out of specific channels.
Connect GitHub and the other tools: create Claude Tag's own account in each tool it will use.
Fund usage and set limits: buy usage credits during setup (organizations that don't see that step set the monthly limit at launch instead), launch, then set a limit on the pilot channel from the Usage page, plus the organization spend limit if you didn't set it at launch.
Decide who may use Claude Tag at all: the restriction toggle on the Slack page's Advanced tab, under Access.
Bind the pilot channel's access: keep elevated credentials on private-channel scopes.
Write the pilot channel's instructions on day one: tone, scope, what routes to a human, what never to touch; and turn off Respond automatically if it should stay quiet unless tagged.
Run one test task: ask Claude Tag to file a ticket or create a draft document in a connected tool, and confirm the action appears in that tool's own audit log under Claude Tag's account.
Watch the first week: check the Usage page for spend by channel, the Activity page for what's scheduled, or just ask Claude Tag in the channel what it's been working on. Then stop watching. Widen to ring two only after all of the above is dull.

The Claude Tag docs' after setup guidance covers the same pattern in more depth, and verifying your setup has the first-task checks.

9. FAQ
Where do I see every channel Claude Tag is working in?
The Channels tab under Claude’s access (section 4) is the roster: every channel Claude Tag has been added to appears there automatically, whether it has spent anything or not. Spend by channel and per-channel limits live on the Usage page, and the Analytics page shows spend by channel read-only, including promotional-credit usage that the Usage page reports as $0.00 (section 6 also has the reseller note).

Can I make it mention-only across the whole organization?
Not organization-wide; the switch is per channel. Turn off Respond automatically on the channel's General tab in Organization settings, on the channel's Configure page, or just by telling Claude Tag in the channel (with Channel member edits set to Block, neither of the last two works for channel members, though a channel manager can still use the Configure page), and it holds for everyone there; see controlling when Claude Tag responds. If you need a hard organization-wide boundary instead, use the enforced controls listed under "The hard boundaries" in section 5.

Whose permissions does Claude Tag use?
Its own service accounts in channels and group DMs. In one-to-one direct messages, the asker's own claude.ai account; someone who hasn't connected one gets Claude Tag's own accounts for a limited time (section 6). In a channel or group DM, the asker's own connectors can also serve their own request after they allow it, recorded under their name. Section 4 has the identity model.

Can I block Claude Tag from a channel before someone invites it?
Yes: a Blocked channel pattern (the Advanced settings in section 4) keeps it out of matching channels even if someone invites it, and one channel's own Enable Claude Tag in this channel switch does the same for that channel. To confine it to chosen channels instead, see limiting Claude Tag to specific channels in the docs (on a Team plan, blocked channel patterns are the fence).

Can I read or delete what it remembers?
Yes. An Owner can open a workspace's or channel's memory files from the ⋯ menu on its page, and can edit or delete them. Anyone in a channel can also ask Claude Tag what it remembers and tell it to update or forget an entry.

Can I cap spend per user, or bill back by user?
Caps, no: limits are per organization and per channel, and channel and group DM work bill to the organization balance. (One-to-one DMs from people who haven't connected a Claude account have a built-in per-person limit; section 6.) Bill-back, yes on Enterprise, through the Analytics API's cost report (section 6; the how is in attributing costs to users).

Not answered here? The full list of controls that aren't available (third-party deployment, renaming the app, per-user caps, session-length enforcement, and more) is in the docs, alongside the glossary.

For the authoritative reference on every step, see the Claude Tag documentation. For account and billing questions, the Claude Help Center is the support channel.

## How is a multiplayer agent different traditional agent tool?

What a multiplayer agent is made of
Film: a narrated animation contrasting a traditional chatbot, which signs in as the user and knows only what they know, with a multiplayer agent that has its own identity, a memory built over time, and shared context the whole team contributes.
Use space to play or pause the explainer, and the arrow keys to move between scenes.
#launch-room
Ravi
9:02
Help me plan our applaunch
Chatbot
9:02
Here's a draft plan
signed in as Ravi
Ravi
Mara
Jordan
Sam
Lee
Ravi
9:02
Launch dates are final
Jordan
9:40
Cut the referral banner
Mara
10:15
Three feedback themes
Sam
11:30
Standup notes for today
Claude
Claude · launch tracker
#launch-room
Ravi
a model
a traditional chatbot
Its own credentials
Memory
Shared context

Play explainer







What a multiplayer agent is made of







1×
What a multiplayer agent is made of · 1:27



A traditional chatbot operates as you and knows what you know. A multiplayer agent has its own identity and credentials, a memory built from everyone it works with, and the context the team shares with it.

One key distinction between a single-player agent and a multiplayer agent is its identity. A single-player agent operates as an extension of you. It has the credentials you have and knows what you know. A multiplayer agent, however, operates as itself. This means you can decide, as a team, what it has access to and what tools it can use. Over time, its memory grows from every person who works with it, and the context the team shares keeps it current.

Try it: take a capability away
The agent starts fully equipped. Switch one capability off at a time and read how the week changes.

Simulation: toggle a multiplayer agent's identity and credentials, shared memory, and shared context on or off to see which days of its launch week break down, each failure naming the missing capability.
Take a capability away
The Lantern team's agent, one week before the health tracker app launches.

Three capabilities

Its own identity and credentials


It works under its own name and sign-in, with keys that fit its job.

Shared memory


It keeps what it learns from everyone on the team between conversations.

Shared context


It reads what the team writes in #launch-room without being told.

Everything is on and the week runs clean. Switch a capability off and watch which days go wrong.

The launch week
Mon

Ravi asks for a launch checklist

Went well:Drafted in two minutes. Any chatbot can do this.

Tue

Mara asks it to update the checklist

Went well:It remembers the 14th and the freeze rule. Done in one message.

Wed

Jordan writes in #launch-room: the referral banner is cut

Went well:It read the decision in the room. Thursday's plan drops the referral tasks on its own.

Thu

The agent reaches for the billing folder

Went well:Its keys stop at its job, and a launch tracker has no key to billing. It stops there.

Fri

The weekly digest goes to the whole team

Went well:It has the date and the freeze rule right, and nobody re-explained anything.

An effective human-agent team

Key takeaways
A multiplayer agent has three key capabilities: its own identity and credentials, shared memory, and shared context.
Exercises
Tool or teammate?
Why? The parts are easy to miss in a tool you already use.

Pick one AI tool your team relies on. A chat assistant, a meeting notetaker, or the AI built into your documents all count.
Open the prompt below and answer its three questions.
Note the smallest change it suggests.
My team relies on an AI tool: [name it and say what we use it for]. I want to figure out whether it is a personal tool or closer to a teammate. Ask me three questions, one at a time, and wait for each answer. 1) Does it act under its own name and sign-in, or under mine? 2) Does it remember our goals between conversations, or start fresh each time? 3) Can it read what my team writes in our shared spaces, or only what I paste in?

Then tell me which it is today, what my team is probably re-explaining or losing because of that, and the smallest change that would move it one step toward teammate.

Open in Claude
Lesson reflection
What tasks on your team would benefit from a shared set of instructions and context?
Which recent decision was made out loud and never written down?
What's next
Next: what human-agent teams look like in practice.
