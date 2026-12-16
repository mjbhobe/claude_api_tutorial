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

# <-- continue from here -->

What a connector is
A connector gives Claude access to another application (your drive, your wiki, your ticket tracker) so members can bring their live work context into a conversation instead of pasting or uploading it in. That reach is the value and the risk at once, so connector access is controlled at three separate gates. It is also what can drive early adoption: a team that connects a tool early has live context to work with from day one, so enabling a first connector for a group is one of the higher-leverage moves in a rollout.

The three gates
Between any connector and a member actually using it there are three gates, and all three must be open for Claude to be able to access the connector’s data.

Gate	What it controls	Set by	If it’s closed
Organization gate	Whether the connector is available in your organization at all	An Owner or Primary Owner	Nobody sees the connector, regardless of role
Role gate	Whether a group’s role includes the connector	An Owner or Primary Owner	Some groups have the connector; this member’s group doesn’t
Member gate	Whether this member has connected their own account, authorizing Claude to act as them	The member	The connector is granted, but not usable until this member connects their account
Each group’s connector access is set on its custom role’s Connectors tab. Custom roles that were already in place were set to “Always allow” on every connector, so members keep the access they had until you narrow a role; check each role’s Connectors tab. A role you create now starts at “Needs approval” (members confirm each call) on every connector.

What you control
Within your two gates you hold three controls:

The connectors you add to your organization.
Per-group scoping: which groups get each one.
Where a connector offers it, the access depth: read-only or read-write. In the product, a connector’s write and delete tools are each set to “Always allow”, “Needs approval”, or “Blocked”, so blocking them holds it read-only.
When accessing a connector, Claude inherits the member’s own permissions from the connected service: if a member can’t access a specific file, channel, or record in the source system, that permission boundary carries through the connector too.

Claude Code’s network reach, the allowed domains your platform lead sets in its managed settings (Lesson 6), is the same question applied to the network, so raise it in the same conversation as the connector list.

Enterprise-managed authorization
By default, the third gate belongs to the member: they connect their own account, and you cannot do it for them. For most organizations that works, but it means you cannot guarantee a connector is actually live for the group you scoped it to.

Enterprise-managed authorization (EMA) closes that gap. Instead of each member connecting their own account, you provision access centrally through your organization’s identity provider: once a connector is enabled, everyone in scope gets it automatically on their first login, with permissions inherited from their existing IdP groups and roles. Offboarding runs through the IdP either way. EMA is available only for connectors whose provider has built support for it, so some connectors on your list will still go through the member gate. Authorize MCP connectors for your entire organization covers what EMA does, which connectors and identity providers support it, and how to set it up (MCP is the open standard connectors are built on).

Read and write access
Connector access comes in two levels, and they carry different amounts of risk. Read access, the lower-risk of the two, lets Claude see the system: fetch the doc, search the tracker, read the dashboard, etc. Write access lets Claude change it: file the ticket, edit the page, create a new entry, etc. Giving Claude write access means that Claude, acting as the member, can change or overwrite information (in Cowork and in the unified Claude experience, a member still confirms each write unless Allow “Always allow” for connector tools is on) in the connected application. That’s why write access should get a different level of sign-off: consider having the data-risk owner you named in Lesson 2 approve write grants, so the risk is managed by the person who owns it.

Connectors are the most visible change you will turn on: members notice the moment Claude can suddenly access data directly. Announce each connector as it is made available, and be clear about what does and doesn’t change for members: the connector is now available to them, but each member still chooses whether to turn it on. Route requests for new connectors through the access owner you named in Lesson 2.

Pluto’s connectors
Pluto added its drive and its wiki for every group, read-only, and added the ticket tracker read-write for Engineering, whose workflow files tickets all day, with the risk owner’s sign-off on the write grant. Payments-eng (kept out of Engineering in Lesson 5) stays read-only, and a connector whose data sits outside its remit is left off that group entirely — the tighter posture Payments & Trust takes throughout.

The interactive widget below runs Pluto’s three gates for a single connector: open or close any gate and watch who controls it and what each member experiences.

Exercise: the learner toggles three cascading gates, organization, group, and member authentication, for a sample connector and watches how many members gain access. It teaches that access cascades through all three layers, and that enterprise-managed authorization can replace individual member authentication.
Open or close any gate. The connector reaches a member only where every gate above them is open.

Gate 1
Owner
Pluto Enterprise
Customer-data warehouse connector
Added
Gate 2
Owner, per group
B2B
Write tools: Always allow
Open
Payments & Trust
Write tools: Blocked · read-only
Open
Ops
Write tools: Needs approval
Closed
Gate 3
each member
D
Dana
connected
M
Marco
Connect
P
Priya
Connect
S
Sam
Connect
L
Lee
no access
N
Nia
no access
Reaching 1 of 6 members

Enterprise-managed auth · org connects once for everyone
1 · Your decision
Which connectors does each group get, and at what depth: read-only or read-write, per tool?

2 · The choices you can make
Connector access is ultimately a judgment call about risk: for each connector, ask which group’s work needs write access every week.

The choice	When you’d choose it	What it means and the impact it has
Read-only, scoped to the groups whose work lives in that system	Most organizations land here unless the situation below applies.	Read access is immediately useful: fetch and search create real value on their own. This avoids the question of what Claude is allowed to change in your systems while your organization learns what members actually do with the reach. The common pattern is that write comes later, once a workflow has demonstrated the need and the risk owner has signed off.
Write, phased in with sign-off	A group’s workflow clearly needs Claude writing into the system (filing tickets, updating pages), and its risk owner is comfortable with it.	The group starts read-only like everyone else, then gets write once the need has shown itself and the risk owner has signed off. Claude can then change that system on members’ behalf, with the risk sitting with the owner who accepted it.
3 · If you change this later
Connector settings are freely reversible: the connectors you’ve added, each group’s scoping, and read-only versus read-write all move in your organization settings. Widening costs members nothing. Narrowing, however, ought to be handled with care: revoking write access or removing a connector breaks the workflows members built on it. It is best practice to announce any access changes so members are aware of them.

Set up resources
When you’ve made the call, set up your organization’s connectors. The connectors you add and each group’s connector scoping live with your groups and their role assignments in Organization settings, and, where you use EMA, that is where the member gate becomes yours to stand up centrally as well.

Use connectors to extend Claude’s capabilities: what a connector is and does from the member side: the thing you are gating.
Get started with custom connectors using remote MCP: how a custom connector is built and added, so you know what you are approving.
Set up role-based permissions on Enterprise plans: how custom roles control which connectors each group can use.
Authorize MCP connectors for your entire organization: enterprise-managed authorization — what it does, which connectors and identity providers support it, and how to set it up.
Enterprise-managed authorization (MCP documentation): the standard behind EMA.
Configure the sandboxed Bash tool: Claude Code’s network reach: the sandbox’s allowed domains in its managed settings, which your platform lead owns.
Lesson activity
Fill the connector table in your companion: connector, who gets it, and depth (read-only or read-write).

What to bring your risk owner: every row with write access: the workflow that needs it, the group that carries it, and the read-versus-write risk framing from the section above.

→ Record this in the work-along companion, section Lesson 7.

Downloads
Work-along companion (Word)
The editable Word version of the rollout plan you fill in lesson by lesson.

Download
Work-along companion (PDF)
The same rollout plan as a fillable PDF.

Download
What’s next
The next module, Governance, turns inward to how freely members customize Claude itself: the skills they build, how those skills are shared, and the organization instructions that shape Claude for everyone, along with the governance posture that covers all three.


## Claude Tag admin guide

# < -- TODO -- >

## How is a multiplayer agent different traditional agent tool?

# < -- TODO -- >
