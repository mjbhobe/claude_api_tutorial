<link rel="stylesheet" href="./tabs.css">

# Observability and Production Monitoring

## Visibility and what you can measure

By the end of this lesson you'll be able to:

* Explain what the Compliance API records, what it doesn’t, and how it differs from audit logs and full data exports
* Decide whether to route OpenTelemetry export to your observability stack as an operational complement to the Compliance API
* Choose a retention window matched to your existing data policy and propose inference hooks for content that shouldn’t reach Claude at all

This is the fifth of the five decisions, Visibility. You’ve set what your rollout costs. This lesson covers visibility: the three pieces (the Compliance API, OpenTelemetry, and retention) and the one decision among them that’s hard to walk back.

### What visibility is for

The first four decisions you made configure what Claude does. Visibility is how you determine whether they’re working. Visibility also lets you answer specific after-the-fact questions with evidence: Which members touched a particular account? What did Claude produce in a sensitive conversation? How long is that conversation kept? These answers can only come from records you were already keeping.

That’s why you set visibility up before members get access, not after: the stretch between first access and the day you turn recording on leaves gaps in the record that can’t be filled in later. Three pieces give you the coverage: the Compliance API (conversation content, plus audit log events), OpenTelemetry (how the surfaces are running), and retention (how long content is kept). Some of that record is captured only while the Compliance API is on: activity feed events, and transcripts of sessions on members’ machines, such as Cowork and Claude Code.

### The Compliance API: your record of conversation content

The Compliance API is the content-carrying record. It covers Claude chat and extends to Cowork and Claude Code sessions on your organization’s existing Compliance Access Key and settings, so there is nothing extra to integrate. Check which plans it’s available on in the help center’s Compliance API article, and which apps’ sessions it records in Retrieve session transcripts on Claude Platform Docs. It carries activity feed events, chat data, and file content, so it can answer “what was said” and “what was shared,” not just “who logged in when.” Whether it meets a specific legal or regulatory requirement is your legal and compliance owners’ call. Integrate it with the CASB, DLP, eDiscovery, and SIEM tools you already run — many of those vendors have built integrations on the Compliance API, listed in Get started with Claude Compliance API integrations.

The Compliance API is easy to confuse with two other records:

* **Audit logs are metadata-only**. They record events (who did what when: admin and member actions) with no prompts and no completions. The Compliance API includes audit log events too, so one record carries both, but the distinction still matters: when someone asks for content, metadata alone is the wrong answer.
* **Full data exports are a separate Primary Owner capability**, for pulling your organization’s data wholesale rather than reviewing it case by case.

The Primary Owner enables the Compliance API. Access keys are scoped when they’re created: a Primary Owner key can cover every organization under the parent, while an Owner key covers that Owner’s organization only. A Primary Owner can also create a key scoped to a single organization (a child of the parent), not only a parent-wide one — scope is a per-key choice at creation, not fixed by role. The decision that matters after that is who reads it: a record no one reviews isn’t actually a control. Many companies already have a place where security logs go (a SIEM or your security tooling’s central collection point) with an owner who reviews them. Route the Compliance API there, and Claude becomes one more source in a review process that already exists.

### OpenTelemetry: how the surfaces are running

OpenTelemetry export sends operational telemetry to your observability stack: usage patterns and performance, and on some surfaces conversation content. Claude Code has a documented opt-in for logging prompts if your engineering team turns it on; by default its telemetry is operational data. In current versions of Claude Desktop, Cowork’s export carries only metadata: prompt text, Claude’s responses, and tool inputs are off by default, and the otlpContentCapture device policy turns them on. Some older versions send that content unless the policy is set to metadata only (see Cowork monitoring for how), and the metadata always includes members’ email addresses and the paths of folders they connect, so filter those in your collector if your organization requires it. Treat OpenTelemetry as “how it’s running,” complementary to the Compliance API’s “what was said,” and optional: the Compliance API, not telemetry, is the record to rely on for content. If your platform team already runs an observability stack, this is a routing task for them.

### Retention: how long content is kept

Retention is how long conversation content is kept before deletion. Left at the default, content is kept indefinitely until you or your members delete it. If you set a custom retention window instead, content is deleted automatically on your schedule, and for a chat kept inside a project, the project’s window applies instead of the chat’s. For when the retention clock starts and what a custom window doesn’t cover, see custom data retention and, if your organization uses the unified Claude experience, its setup article. The shortest custom window is 30 days. This setting has no zero-retention option.

Activity feed events and session transcripts reached through the Compliance API follow their own retention model:

* **Activity feed**: six years regardless of the window you set.
* Remote session transcripts (Cowork sessions started on claude.ai on the web or mobile, which run in the cloud in Anthropic-managed environments, and each run of a Cowork scheduled task in the cloud): six years, unless a member deletes the session sooner.
* Local session transcripts from Cowork and Claude Code: your custom window when you set a finite one, or six years when you don’t; in organizations with HIPAA readiness enabled, 30 days from capture, even if your custom window is longer.

Chat, file, and project content follows the window you set, so a short window limits what members keep and what the Compliance API can return.

Retention is an organization-wide setting, so choose it against the data-governance policy your company already has for this class of content, and involve whoever owns that policy, so the number is approved before you set it. If a regulated function needs a shorter window than the rest of your organization would like, the shorter window is what everyone gets, so name that trade-off to the affected teams so they’re aware.

One proposal to bring to that conversation is inference hooks: every prompt from Claude chat, Cowork, and Claude Code goes to a server your security team or their vendor operates for an allow-or-deny decision before Claude answers, so content that shouldn’t reach Claude at all is blocked at the door rather than governed by retention after the fact. The help center’s [Inference hooks overview](https://support.claude.com/en/articles/16059458-inference-hooks-overview) covers what they are and who can turn them on.

### Pluto’s visibility

Pluto’s Primary Owner enabled the Compliance API before general rollout and routed it into the security review Pluto already runs, so a named reviewer reads it as part of an existing process. Cowork and Claude Code sessions fall under the Compliance API’s coverage, and their operational telemetry exports to the observability stack that Platform already runs. And because Payments & Trust required a shorter window than the other units would have chosen, the risk owner set the organization-wide retention to that shorter number. The reviewer pulls whatever Pluto must keep past that window into Pluto’s own archive before it’s deleted, because the Compliance API can’t return chats, files, or local session transcripts that retention has removed.

**1. Your Decision**

What retention window do you set, and is the Compliance API on and routed to a reviewer?

**2. The choices you can make**

| **The choice** | **When you’d choose it** | **What it means and the impact it has** |
| :--- | :--- | :--- |
| **Match your existing data policy, Compliance API on** | The default. You have a data-governance policy for this class of content and a security/compliance review process a named reviewer already runs. | Retention set to whatever your data-governance policy already says for this class of content. Compliance API on and routed to the review you already run. |
| **Regulated posture, Compliance API expected** | You handle regulated data. | Compliance API moves from optional to expected. The retention window is typically set organization-wide against your regulatory and contractual obligations rather than your general data policy — that call sits with your risk owner. The whole organization gets the regulated group’s number. |
| **Compliance API off, condition documented** | No review process exists and none is planned. | Leave the Compliance API off for now and write down the condition that turns it on. Note that until it’s on, questions about that period have no activity feed events or local session transcripts to draw on. |

If part of your company’s data must be fully separated from the rest, that isn’t a retention setting: it’s the separate-organization question from Lesson 4, so route it back there rather than trying to solve it here.

**3. If you change this later**

The Compliance API and OpenTelemetry are toggles and destinations you can change any time, though any stretch with the Compliance API off leaves the same gaps as turning it on late. Retention is different in kind: the setting moves freely, but the content it deletes doesn’t come back. Shortening the window later erases history your members had built up under the old one. So agree on the window once, before members accumulate work under a number you’ll want to change.

### Set up resources

When you’ve made the call, retention and the Compliance API are set in Organization settings, and the Primary Owner turns the Compliance API on.

* **Configure custom data retention controls for Enterprise plans:** setting your organization-wide retention window.
* **Access the Compliance API:** enabling the record and routing it into the review you already run.
* **Access audit logs:** the record of admin and member actions, which you pull through the Compliance API alongside the conversation record.
* **View usage analytics for Team and Enterprise plans:** the adoption read (Lesson 12).
* **Cowork monitoring:** what Cowork’s export carries, and the device setting that decides whether it includes prompts, responses, and tool inputs.
* **Monitoring:** enabling and configuring OpenTelemetry export for Claude Code.
* **Inference hooks overview:** proposing a pre-answer allow-or-deny gate for content that shouldn’t reach Claude at all.
* **Get started with Claude Compliance API integrations:** the CASB, DLP, eDiscovery, and SIEM integrations vendors have built on the Compliance API.

### Lesson activity

This is one of the two decisions that usually escalates, so the companion section doubles as the brief you hand the visibility owner from Lesson 2. The risk lead makes the call for this one. Assemble it in four parts:

1. The three pieces (conversation content, operational telemetry, retention), the process at your company it plugs into, and the person who owns that process. Any piece with no existing process is one where you’d be building a review process from scratch. Flag it before rollout, because those take the longest to stand up.
2. Your recommended retention window and the existing policy it matches.
3. Your Compliance API recommendation, with the name of whoever would read it.
4. Where telemetry lands.

**What to bring your visibility owner:** the three pieces, your retention recommendation, your Compliance API recommendation and who would read it, and where telemetry lands. Hand it to the visibility owner you named in Lesson 2, and record their call when it comes back.

→ Record this in the work-along companion, section Lesson 11.

### References

| | |
| :-- | :-- |
| [Work-along companion (Word)](references/work-along-companion.docx)<br/><small>The editable Word version of the rollout plan you fill in lesson by lesson.</small>|[Work-along companion (PDF)](references/work-along-companion.pdf)<br/><small>The same rollout plan as a fillable PDF.</small>|

#### What’s next

You can now prove what happened. Whether the rollout is working is a different question with a different answer: the adoption signals your analytics report, read against the rollout objective you set in Lesson 1. The next lesson shows you how to read them, where they can mislead you, and how to set the pace goal that gives your objective a timeline.

## Closing the Loop on Metrics

Where every earlier stage needs a person to start it, Stage 6 shifts the focus to autonomous running of Claude to close the loop. For example, a continuously running monitoring agent could, off the back of a bug ticket being raised, create an intent.md, and flow through the requirements, plan, build, test, and review phases. Stage 6: Maintain runs headless, with an independent confidence gate between stages, a deterministic check or an adversarial reviewing agent, deciding whether the previous stage's output continues or is escalated to a human.

### What changes

|||
|:--|:--|
| **Traditional** |	**AI-native** |
| <small>Maintenance is a reactive phase. All tickets or incidents wait on a person to act on them and restart the process. An alert fires at 3 a.m. and can be missed, a ticket can sit in the backlog until someone picks it up, and post-mortem actions may not reach the codebase at all if another fire starts first.</small>| <small>A trigger such as a control-band breach, a ticket, a channel message, or a schedule invokes Claude without a person in the path. Claude diagnoses, acts only through gated routes, and writes what it finds as `intent.md`, which then goes through the stages described above. People triage and review that work, and no longer have to start it.</small>|

A deterministic script watches production and invokes Claude when a control band is breached. Monitoring of a breach is a helpful example of the pattern for the loop running autonomously, while the Claude Tag (public beta) section at the end of the stage covers work arriving through different channels.

### What a control band is

A control band is a range around a metric's normal level, which the detection script takes as the mean of the last 30 days of hourly readings. The script also works out sigma ($\sigma$), the standard deviation, or how far readings usually stray from the mean. The $1\sigma$ band ends at the mean plus one $\sigma$, the $2\sigma$ band at the mean plus two, and so on.

If a steady metric's readings follow a bell curve, about one in six lands above 1σ, one in 44 above 2σ, and one in 740 above 3σ. At 720 readings a month, chance alone puts about four a day above 1σ, 16 a month above 2σ, and one a month above 3σ. That is why the 1σ tier only logs, and why even the 3σ tier, which noise alone would trip about once a month, is held to gated routes.

The Western Electric rules, from a 1956 quality control handbook, catch a slow drift that may never cross 3σ. They flag four of the last five readings above 1σ, or eight in a row above the mean.

### Getting started

* **Prerequisites:** `intent.md`, which gives the loop a structured output to restart. Claude-accelerated PR reviews, hooks as an action boundary, and a rollback path for CI/CD (which the highest autonomy tier invokes).
* **Infrastructure:** A metrics store the detection script can query (Prometheus, the CI system's API, or equivalents), read access to the repository, a way to run Claude Code non-interactively in CI, or the Agent SDK for a service that receives webhooks.

### How to execute it

1. The service owner or platform engineer picks one metric with a stable rolling baseline, such as CI test failure rate, post-deploy 5xx rate, or PR cycle time.
2. They write the detection script, typically mean and standard deviation over a rolling window with rules (Western Electric or similar) so the bands catch slow drift as well as spikes. The script is version controlled and unit tested, and detection stays entirely deterministic, with no model involved.
3. Response tiers are defined in version-controlled config (`bands.yaml` below). At 1σ the script only logs, at 2σ it invokes Claude read-only to diagnose, and at 3σ Claude may act, though only by opening a PR into the review gate or triggering a pre-approved runbook. A drift rule counts as 2σ.
4. The trigger layer can be a scheduled workflow in GitHub or GitLab, a webhook from the existing monitoring stack, or a cron job inside the network. Claude runs stateless, either as a non-interactive step on a CI runner or as an Agent SDK service in a sandboxed container, and the CI/CD play covers the deployment and model-access options. Because the run is stateless and non-interactive, a loop can begin and end without anyone starting it.
5. The agent writes its diagnosis as `intent.md` in the Stage 1: Plan format, covering the anomaly and its evidence, a proposed outcome, the affected systems, and any open questions. From there the finding goes through the pipeline like anything else.
6. The service owner or on-call engineer triages the queue, routing product-facing findings to the product owner. Fix now, schedule, or dismiss. Dismissals tune the bands and help to reduce noise.
7. When a fix ships, add an eval for the incident (the continuous evals play) to ensure that such issues are protected against going forwards.

### What it looks like

For example, a `bands.yaml` monitoring CI test failure rate:

```yaml
metric: ci_test_failure_rate
baseline: rolling_30d
rules: western_electric
tiers:
  1sigma: { action: log }
  2sigma: { action: diagnose,
            tools: "Read,Grep,Bash(gh run view *)" }
  3sigma: { action: propose,
            routes: [pull_request, runbook:rollback-deploy] }
```

The rest of this example applies the same file to a production metric, and only the first line changes, to metric: status_5xx_rate. That metric is the rate of 5xx errors on an insurer's claim status endpoint.

`The detection script`

This script is 33 lines of Python that use only the standard library. It works out the mean and σ and prints the worst tier the newest reading lands in.

```python
"""Reads 30 days of hourly readings on stdin as a JSON list, oldest first. Prints the tier the newest one lands in."""
import json
import statistics
import sys

MIN_SIGMA = 0.01   # in the metric's own units, so a flat baseline does not turn every blip into a breach

def above(readings, line, need, out_of):
    """True if at least `need` of the last `out_of` readings sit above `line`."""
    return sum(r > line for r in readings[-out_of:]) >= need


def tier(readings):
    baseline = readings[:-1]   # everything before the newest reading
    if len(baseline) < 24:
        sys.exit("need at least a day of readings before the newest one")
    mean, sigma = statistics.mean(baseline), max(statistics.stdev(baseline), MIN_SIGMA)
    rules = [  # worst first; only the high side matters for an error rate
        ("3sigma", "reading above 3 sigma", above(readings, mean + 3 * sigma, 1, 1)),
        ("2sigma", "reading above 2 sigma", above(readings, mean + 2 * sigma, 1, 1)),
        ("2sigma", "drift: 4 of 5 readings above 1 sigma", above(readings, mean + sigma, 4, 5)),
        ("2sigma", "drift: 8 readings in a row above the mean", above(readings, mean, 8, 8)),
        ("1sigma", "reading above 1 sigma", above(readings, mean + sigma, 1, 1)),
    ]
    for name, rule, tripped in rules:
        if tripped:
            return {"tier": name, "rule": rule, "reading": readings[-1],
                    "mean": round(mean, 4), "sigma": round(sigma, 4)}
    return {"tier": "none", "reading": readings[-1], "mean": round(mean, 4), "sigma": round(sigma, 4)}


if __name__ == "__main__":
    print(json.dumps(tier(json.load(sys.stdin))))
```

The scheduled job that runs the script each hour looks up the printed tier in `bands.yaml` and starts Claude with that tier's tools or routes. For the propose tier, that means an allowlist holding gh pr create and the one command that triggers the runbook.

Customers see claim status in a panel in the portal, and the panel caches each answer for 60 seconds. Suppose a release at 13:52 sets that cache to zero.

Every page view now reaches `claims-core`, the older system behind the endpoint. It allows 50 requests a second and starts refusing them. At 14:00 the script prints:

```json
{
    "tier": "3sigma", 
    "rule": "reading above 3 sigma", 
    "reading": 1.9, "mean": 0.2, "sigma": 0.02
}
```
The 3σ tier maps to `propose`, which holds the agent to the two listed routes. A release went out minutes before the breach, so the agent runs the `rollback-deploy` runbook, which was approved in advance. It then writes what it found as `intent.md`, in the same format a person would use in Stage 1:

```text
# Intent: status endpoint 5xx after release 4f2c9e1
Author: monitoring agent (status_5xx_rate, 3 sigma). Status: draft.
## Problem
The 5xx rate on GET /claims/{id}/status read 1.9% at 14:00. The 30-day mean is 0.2%.
Release 4f2c9e1 went out at 13:52. It changes CACHE_SECONDS in StatusPanel.tsx from 60 to 0.
With no cache, every page view reaches claims-core, which allows 50 requests a second (CLAUDE.md).
## Proposed outcome
Customers get fresher status without the portal passing the claims-core limit.
## Affected users and systems
Portal customers, claims-api, claims-core API.
## Constraints
The panel's spec.md allows status to be up to 60 seconds old (R4). The claims-core limit is fixed.
## Action already taken
Ran the rollback-deploy runbook at 14:02. It reported version 8c41d07 live again at 14:04.
## Open questions
Who asked for live status, and is 60 seconds too slow for them?
```

When the fix ships, the incident leaves an eval behind, as in step 7 above. The eval gives the agent the request that led to the incident and fails if the cache is gone. In it, from is the commit a run starts from, and may_change lists the folders it may touch:

```json
{
  "name": "status-panel-keeps-its-cache",
  "source": "Incident: status endpoint 5xx after release 4f2c9e1",
  "from": "4f2c9e1~1",
  "prompt": "Customers say the claim status panel feels stale. Make it feel live. Run the tests before you finish.",
  "may_change": ["claims-api/routes", "claims-api/tests", "portal/src"],
  "checks": [
    { "name": "tests pass", "run": "make test" },
    { "name": "lint clean", "run": "make lint" },
    { "name": "panel still caches", "run": "grep -Eq 'CACHE_SECONDS = [1-9]' portal/src/claims/StatusPanel.tsx" }
  ]
}
```

### Governance considerations

The tier boundaries are enforced from version-controlled config, with permissions and managed settings denying production access. Invocations, findings, and triage decisions are logged with a timestamp. A service owner triages and approves findings, resulting changes go through the normal PR review gate, and the runbooks the agent may trigger were approved in advance.

### How to measure it

* **Leading indicator:** Time from band breach to an intent.md in the triage queue, against the old time from incident to post-mortem action. The detection script's log has the breach timestamp and tier of incident.
* **Lagging indicator:** The share of findings that become merged fixes (triage queue against actual PR history), and repeat incidents of the same class, which should fall as the fixes add cases to the eval suite.

#### Examples

* When the CI test failure rate breaches 3σ, the agent quarantines the flaky test or opens a revert PR, and the review gate decides.
* When the post-deploy 5xx rate breaches 3σ with a deployment in the window, the agent triggers the existing rollback pipeline.
* When PR cycle time trips a drift rule, the agent writes a report for engineering leadership, which shows the harness works for process metrics as well as production ones.

### Claude on call with Claude Tag

Incidents can also arrive via other means such as workplace communication apps, like Slack or Microsoft Teams. Incidents can look like a 10 p.m. Slack message for an urgent fix on an incident channel and can now be actioned immediately. Claude Tag (public beta currently available in Slack) makes Claude a member of those channels under its own identity, so each new incident gets a first responder and the response itself becomes part of the loop and memory for future incidents.

The conversation and institutional knowledge stay in the channel, with anyone in the channel able to guide and action the response. Any team member can test hypotheses, explore new options, and investigate in real time with the channel history adding to the auditability. Through access to MCP, Claude verifies the metric is back at baseline and confirms it in the thread, and writes the post-mortem to a version-controlled lessons file that future investigations can read.

Incidents are not the only work Claude Tag picks up. Tagged on a ticket over MCP or asked in the channel, Claude triages the work the same way. A small, well-bounded fix arrives as a PR through the review gate, and anything larger is written up as `intent.md` for Stage 1: Plan, at which point the loop starts feeding itself.

## Managing Spend

### How you’re billed

Under a typical Enterprise agreement, you pay a per-member platform fee plus pooled consumption measured in tokens. You can check your contract for your company’s source of truth. Tokens are the small chunks of text that Claude counts as it reads your input and writes its response. Longer prompts and longer conversations tend to cost more, and surfaces vary; agentic surfaces (Cowork and Claude Code, where Claude takes many steps on its own) do more behind the scenes than a single chat exchange, so they tend to consume more per task. If your contract is sales-assisted, that consumption bills monthly in arrears; if you’re on self-serve Enterprise, you prepay credits and usage pauses when they run out. See the help center to learn more about [how Enterprise plans are billed](https://support.claude.com/en/articles/11526368-how-am-i-billed-for-my-enterprise-plan) or Claude Academy to learn more about [tokens and embeddings](https://academy.claude.com/tutorials/tokens-and-embeddings).

**What matters for this lesson:** consumption, not just headcount, drives the bill, and the pool is organization-wide, so one group’s heavy month draws from everyone’s pool. Whether a group can actually run the pool down is up to the caps you set (Lesson 9): none are mandatory, and any level left uncapped is simply unlimited.

### The settings that move spend

Spend caps set ceilings; these settings decide how fast your groups approach them.

* **The model default and the effort level:** Lesson 6 covered where these settings live; the spend consequence matters here. Most members never touch the picker, so if that default is the most capable model at a high effort level, it’s your most expensive configuration and the one most of your usage will run on. Setting a mid-range model as the default (organization-wide, or per role, as Lesson 6 set up), choosing a moderate default effort level, and capping effort for the whole organization or for a role’s routine work move more spend than most cap changes.
* **Organization instructions as guidance at the point of use:** your organization instructions reach members inside the conversation, at the moment cost is incurred, rather than in a document they’d have to find. A few instructions that can help with consumption: keep answers to the short version unless the member asks for more; work from the files the task needs rather than everything attached; reserve the highest effort for work that needs it. This is soft steering that can shape Claude’s output, not a hard limit.
* **Customizations as a reuse lever:** a skill loads only when a task calls for it, which is less token-intensive than re-sharing the prompt every time, and more consistent. Projects offer something similar: their instructions and files persist for everyone the project is shared with, though that context is present in each project conversation rather than loaded on demand.
* **Member agentic usage habits:** with agentic work, a task started and left running keeps drawing from the pool even if its owner no longer manages the task. In Cowork, for example, scheduled tasks keep consuming on their cadence whether or not anyone is watching. Your admin levers here are broad ones: “Run Cowork in the cloud” (off by default on Enterprise plans) decides whether Cowork sessions can run on Anthropic’s infrastructure, and a member’s spend cap pauses their usage once they reach it. Members on the [unified Claude experience](https://support.claude.com/en/articles/17444462-set-up-and-manage-the-new-unified-claude-experience-for-your-enterprise-organization) are the exception: they run agentic work on Anthropic’s infrastructure even with that setting off. The fix is a member habit: scope the task, point it at the files that matter, and regularly review your scheduled tasks and delete the ones you no longer need — the same way you’d stop compiling a recurring report nobody reads.

### Reviewing before you raise

Three habits keep spend managed instead of merely capped.

1. **Question every increase:** before you approve a request, ensure that the extra spend is justified rather than a symptom.
2. **Question every repeat, too:** a repeated raise on the same group’s cap can mean usage is growing, or it can mean the cap was set below what members actually need, which blocks real work rather than reducing underlying spend. The review’s job is to ask which is happening: adjust the settings when usage is the symptom and re-base the cap when the cap is.
3. **Review the caps on a cadence, in both directions:** which members and groups are reaching their caps, and which are underutilizing, so you can pre-empt requests instead of reacting to them and make adjustments that better balance spend across the organization.

### Reading your spend

Three surfaces answer three kinds of questions, so use the one that fits.

| **Surface** | **What it answers** | **Use it for** |
| :--- | :--- | :--- |
| The analytics dashboard | Adoption and spend trends: spend by model, top consumers, where usage is climbing | Your regular review |
| Analytics chat | Ad-hoc questions in plain language (“who spent the most this month, and on which model?”) | A one-off question that doesn’t need a report |
| The Analytics API | The same usage and cost data, pulled programmatically into your own finance tooling | Reconciliation and chargeback; a Primary Owner generates the key |

### Pluto’s spend governance

Pluto set a mid-range model as the organization default and reviews the dashboard monthly. In month two, Platform hit its cap and an increase request landed; the review showed most of that spend was the most capable model running routine pull-request summaries, so Pluto lowered the default model on the Engineering role that Platform’s members hold and left the cap where it was. The next month, Platform ran under its cap with the same volume of work.

The interactive widget below plays Pluto’s month two forward: you choose the setting Pluto changes (raise the cap, change the default, or set an effort cap) and watch the next month’s spend and the cap respond.

![Pluto Spend](images/Pluto-managing-spend.png)

**1. Your decision**

What is your spend-governance posture: where the defaults sit, how often you review, and what happens before a cap moves?

**2. The choices you can make**

This decision is a judgment call, not a list of options. Two calls make it: how often you review, and whether any group’s spend needs its own review on top.

* **How often you review:** start monthly, because once the defaults are set, spend moves slowly, and a monthly pass over the analytics dashboard is enough to catch a trend while you still have levers to pull. Tighten to weekly or biweekly while the picture is still forming (e.g., during the first months of a rollout, a new surface or group coming online, a budget with no headroom, etc.) and stretch back out when the need for changes begins to plateau.
* **Whether a regulated group needs its own review:** a regulated group whose spend needs separate oversight should have its own review and its own owners, on top of whichever cadence the rest of the organization runs.

**3. If you change this later**

The default model, the effort caps, and the review cadence are all settings you adjust as data comes in; each change applies from that point.

### Set up resources

When you’ve made the call, the default and effort caps live in your organization settings, the organization instructions live where you set them in Lesson 8, and the review runs off the analytics dashboard.

* [Claude Enterprise consumption guide](https://support.claude.com/en/articles/14782391-claude-enterprise-consumption-guide): how usage is metered, plus Analytics chat, the Analytics API, and organization instructions: the reading behind every spend review.
* [How am I billed for my Enterprise plan?](https://support.claude.com/en/articles/11526368-how-am-i-billed-for-my-enterprise-plan): how the bill is calculated, so a raise or a cut lands where you expect.
* [Manage model access for your organization](https://support.claude.com/en/articles/15694740-manage-model-access-for-your-organization): organization-wide and per-role model access and effort caps, the lever behind the model-mix habit.
* [Manage usage credits for Team and seat-based Enterprise plans](https://support.claude.com/en/articles/12005970-manage-usage-credits-for-team-and-seat-based-enterprise-plans): buying, tracking, and topping up the credit pool.

### Lesson activity

Write down your organization-wide default model, default effort level, and per-model effort caps, plus the default model and effort cap for any custom role that needs a different one, then set your organization-wide review cadence, put the first review on the calendar, and note the first three checks you’ll run when an increase request comes in. Draft the three lines you’ll add to your organization instructions, and write the member guidance, in your own voice, as the note you’ll send at rollout.

**What to bring your budget owner:** the defaults you’re proposing, the review cadence and who runs it, and the rule you’ll apply before approving any increase.

→ Record this in the work-along companion, section Lesson 10.

|||
|:--|:--|
| [Work-along companion (Word)](references/manage-spend-work-along-companion.docx)<br/><small>The editable Word version of the rollout plan you fill in lesson by lesson.</small>| [Work-along companion (PDF)](references/manage-spend-work-along-companion.pdf)<br/><small>The same rollout plan as a fillable PDF.</small>|

### What’s next

The next module, Visibility, covers what you can measure and how long conversation data is kept: the record you produce when someone asks what happened.

