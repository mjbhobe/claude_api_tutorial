<link rel="stylesheet" href="./tabs.css">

# Production Integration, Reliability, and Knowledge Grounding

## Web search: Answers from the sites you trust

The web search tool lets Claude search the web while it works on your request. Dynamic filtering keeps only the relevant parts of the search results, so you use fewer tokens on search-heavy requests. Meridian, a fictional engineering consultancy, cites engineering standards in its proposals.

[YouTube Video: Dynamic filtering & citation](https://www.youtube.com/watch?v=JPDMo4M3kME)

> [!Note]
> The demo in this video was recorded in September 2026. It ran on Claude Sonnet 5 (`claude-sonnet-5`). Results may differ on newer models.

Claude answers from what it learned in training, so it doesn't know about anything newer than that, or anything that was never in it. When a question needs those facts, someone has to look them up, and that legwork falls to you.

With the web search tool, Claude does that legwork itself, searching the web while it works on your request and answering from what it finds.

One of Meridian's proposals cites four Canadian engineering standards by clause, and Meridian carries professional liability if any reference is wrong. So before the proposal goes out, Meridian wants each reference checked against official sources.

### Add the tool to your request

> [!Note]
> **Web search is a server tool. It runs on Anthropic's infrastructure**, so you don't write a handler for it or send back a `tool_result`.

Adding it takes one entry in your tools list. The entry's type picks the version of the tool, and Meridian sets it to `web_search_20260209`. Its name is always `web_search`. The tool reference lists the current versions, so copy the type value from there.

On Claude 4.6 and later models, `web_search_20260209` and later versions use dynamic filtering by default. Claude runs code that filters the search results, so only relevant content reaches the context window.

Claude usually does all its searching during one request. Your code sends that request and gets back the finished answer.

The API can pause a long-running turn and return a `stop_reason` of `pause_turn`. When it does, send the response's content back as an assistant message, with the same tools, and Claude continues.

Each search is billed on top of what you pay for tokens. Not every cloud platform offers web search.

### Name the sites Claude may use

So far, nothing in the request limits which sites Claude can search, and that's a problem for Meridian. The open web is full of forum posts and reseller sites, but Meridian can stand behind only official sources.

So you tell the search where it may look. `allowed_domains` is another field in the tool's entry, and it limits search results to the sites you name. Meridian names four sites. Two belong to the bodies that publish these standards and certify to them, `csagroup.org` and `cwbgroup.org`. Two belong to governments, `ontario.ca` and `canada.ca`.

`allowed_domains` takes a list. Write each item as a bare domain with no `https://`, and its subdomains are included.

### Read the answer and its sources

Claude's answer can arrive in several text blocks, with the searches in between. So join every text block to get the whole answer.

Each search also adds a `web_search_tool_result` block to the response. It holds the list of results the search returned, and _each result has a **title** and a **url**_.

Of Meridian's four references, Claude found that two check out, a third checks out except for its subclause number, and the fourth is wrong.

### Put the program together

Meridian's program puts these steps together. In the program, excerpt holds the passage from the proposal, and QUESTION holds Meridian's question.

**Exercise:** given a displayed Python program using the web search tool, pick the line that performs each of five jobs, such as restricting results to named domains or choosing the tool's version. A wrong pick gets a hint, and the right line gets a short note.
Select the line of the program that does this job.

Job 1 of 5

**Question:** Claude's reply comes in several pieces with searches in between, and you want to read it whole.

**Ans:** The `answer(resp)` block and related function does this!

```python
TOOLS = [{
    # the type field of the web-search tool allows you
    # to specify which version of web search should be used.
    "type": "web_search_20260209",
    "name": "web_search",
    # the allowed_domains entry allows you to restrict web-search
    # to select domains only, so you are assured your search is
    # narrowed down to only the applicable websites
    "allowed_domains": ["csagroup.org", "cwbgroup.org",
                        "ontario.ca", "canada.ca"],
}]

def answer(resp):
    """concatenates all web-search blocks and returns one string"""
    return "".join(b.text for b in resp.content if b.type == "text")

messages = [{"role": "user", "content": QUESTION + excerpt}]

resp = client.messages.create(
    model="claude-sonnet-5", max_tokens=4096,
    tools=TOOLS, messages=messages,
)
print(answer(resp))

for block in resp.content:
    # block types == web_search_tool_result are the
    # blocks returned by the web-search tool
    if block.type == "web_search_tool_result":
        if isinstance(block.content, list):
            for result in block.content:
                # you can get the title & URL of each block
                print(result.title, result.url)
```

### Key takeaways

* Web search is a server tool, so you add one entry to tools and don't write a handler. Claude usually does all its searching during one request.
* `allowed_domains` limits search results to the sites you name.
* On Claude 4.6 and later models, dynamic filtering is on by default in `web_search_20260209` and later versions, so only relevant content reaches the context window.

## CI/CD integration and deployment

Run Claude Code non-interactively inside the CI/CD pipeline, sandbox the execution so long-running agents run safely, expose deployment through MCP integrations, and rehearse the rollback paths before the agent ever needs them.

### What changes


|**Traditional**|**AI-native**|
|:--|:--|
|<small>Pipelines run deterministic scripts, and anything that needs judgment waits for a human: for example, triaging the flaky test, writing the changelog, or working out why the build broke. Deployment and rollback are runbooks a human follows under pressure.</small>|<small>Claude runs non-interactively inside the pipeline for the judgment steps, in a sandbox with scoped credentials. Deployment tooling is exposed to the agent through MCP, so the workflow that wrote and tested the change can also ship it and roll it back, inside gates the organization defines per environment.</small>|

### Getting started

* **Prerequisites:** AI in the PR review loop and hooks as approval gates, because the gates must exist before automation accelerates anything through them.
* **Infrastructure:** A CI platform with the `claude-code-action` installed, or any runner that can call `claude -p`; model access through the API, or Amazon Bedrock, Microsoft Foundry, or Vertex AI where traffic must stay on the organization's cloud agreement; MCP servers for the deployment targets; a sandbox profile for agent jobs with no standing production credentials.

### How to execute it

1. The platform engineer starts with _read-only_ judgment steps. Use `claude -p` in a pipeline job to triage a failed build, summarize a flaky test, or draft the changelog.
2. Add write steps behind the existing gates for jobs like fixing lint, updating generated docs, or addressing review comments via the @claude mentions. Anything the agent writes arrives as a PR through branch protection, and the agent has no route to push to main.
3. Execution is sandboxed. Agent jobs run in containers under a network policy with short-lived scoped tokens, and hold no production credentials by default.
4. Expose deployment through MCP. Deploy, status, and rollback become tools, scoped per environment, so the agent's deployment powers are an allowlist rather than a shell script with credentials.
5. Tier the autonomy by environment. In development, the agent deploys freely. In production, the agent prepares the release and the release manager authorizes it, and a hook enforces the production gate. Staging sits somewhere in the middle.
6. Rollback should be the most rehearsed path in the pipeline, a single command that the agent can run and that is exercised regularly in staging. The closing the loop play (Stage 6: Maintain) calls this rollback when a control band is breached, so it has to be proven in advance.

### What it looks like

**Pipeline step:**

```yaml
- name: Triage failed build
  if: failure()
  run: >
    claude -p "Read the build log at out/build.log. Identify the most likely cause, say whether the failure looks flaky or real, and write a three-line summary for the PR thread." >> triage.md
```

The rest of this example is an insurer's customer portal, with deployment exposed as tools and one MCP server per environment. A rule that allows an MCP tool names the server and the tool, not the tool's arguments. So a separate server per environment is what lets an allowlist tell staging from production. The servers are set up in the project's `.mcp.json`:

```json
{
  "mcpServers": {
    "deploy-dev": {
      "type": "http",
      "url": "https://deploy.example.com/mcp/dev",
      "headers": { "Authorization": "Bearer ${DEPLOY_DEV_TOKEN}" }
    },
    "deploy-staging": {
      "type": "http",
      "url": "https://deploy.example.com/mcp/staging",
      "headers": { "Authorization": "Bearer ${DEPLOY_STAGING_TOKEN}" }
    },
    "deploy-prod": {
      "type": "http",
      "url": "https://deploy.example.com/mcp/prod",
      "headers": { "Authorization": "Bearer ${DEPLOY_PROD_TOKEN}" }
    }
  }
}
```

**Every server offers the same three tools:**
| Tool | Input | Returns |
| :-- | :-- | :--|
|`release`|	`version`, and in production a `ticket`|	The release ID, once the rollout finishes|
|`status`|`None`| Waits until five minutes after the last release, then returns each endpoint's 5xx rate over that time|
|`rollback`|`None`|	The version that is live again|

The staging job runs on a push to `main` and pre-approves the staging server's three tools and no others. It holds the staging token only, so the other two servers get no valid token and refuse the job. This is the pipeline step for the staging job:

```yaml
- name: Release to staging and roll back if it is unhealthy
  env:
    ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
    DEPLOY_STAGING_TOKEN: ${{ secrets.DEPLOY_STAGING_TOKEN }}   # no other environment's token
  run: >
    claude -p "Release version ${{ github.sha }} of the claims portal to staging,
    then call status. If the 5xx rate on any endpoint is over 1%, roll back.
    Finish with three lines for the release notes: what you released, what status
    reported, and whether you rolled back."
    --allowedTools "mcp__deploy-staging__release,mcp__deploy-staging__status,mcp__deploy-staging__rollback"
    --permission-mode dontAsk >> release-notes.md
```

In `dontAsk` mode Claude Code denies any call that would otherwise prompt, so a deployment tool off the list is refused and the job never waits for an answer.

One `PreToolUse` hook on the release tools decides per environment. It is written out in the hooks as approval gates play, and it gives three tiers:

| Environment | Tools on the allowlist | What happens to `release` | Who approves |
| :--- | :--- | :--- | :--- |
| Dev | `release`, `status`, `rollback` | The hook allows it | Nobody |
| Staging | `release`, `status`, `rollback` | The hook asks, or allows it from the pipeline on `main` | The engineer, or the approved merge |
| Production | `status`, `rollback` | Denied unless the hook allows it | The release manager, through the change ticket |

In production, `dontAsk` mode still runs a call that a `PreToolUse` hook approves, so with release off the allowlist the hook's allow is the only way through. Production therefore fails closed, because a release is denied if the hook fails to run. rollback stays on the allowlist because it is a runbook approved in advance.

If the runner carries managed settings with `allowManagedHooksOnly`, the hook has to be defined in the managed settings, and with `allowManagedMcpServersOnly` the servers have to be on the managed allowlist.

### Governance considerations

The governing principle is that the agent may act up to the production gate and cannot pass it. The controls below enforce this principle.

* **Branch protection** turns anything the agent writes into a PR, with no direct path to main.
* **The production deploy hook** blocks the release until a named release manager authorizes it. Each non-interactive run acts under the agent's own identity, so the pipeline log separates what the agent did from what the engineer who triggered it did.
* **Per-environment permission** tiers set how much the agent may do on the way to the gate.

### How to measure it

* **Leading indicator:** The share of pipeline failures triaged without paging a human, taken from the CI/CD pipeline logs.
* **Lagging indicator:** DevOps Research and Assessment (DORA) measures, which the CI system and deployment tooling already emit.