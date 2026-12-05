<link rel="stylesheet" href="./tabs.css">

# Advanced Agent Architecture and Orchestration 

## What are Subagents?

<img src="images/youtube.svg" width="20" height="20" style="vertical-align: middle;" /> [YouTube Video: Claude Code Subagents](https://www.youtube.com/watch?v=jKErNxuxPXg)

Subagents are specialized assistants that Claude Code can delegate tasks to. Think of them as focused helpers: each one runs in its own conversation context window, does its work, and returns a summary to the main thread. The intermediate steps -- all the file reads, searches, and tool calls -- stay isolated and never clutter your main conversation.

### Why Subagents Matter

Every time you chat with Claude Code, you're adding to the main context window. Every tool call, every file read, every search result gets stored there. That space is finite, and once it fills up, Claude starts losing track of earlier parts of the conversation.

Subagents solve this by spinning up a separate context window. The subagent's starting context includes:

* **A custom system prompt** from your configuration file that defines the subagent's role and behavior
* **A task description** written by the parent agent based on what you asked for

The subagent then works on its own. It reads files, runs searches, edits code -- whatever it needs to do. When it's done, only a summary comes back to your main conversation. Claude Code saves the rest of the subagent's conversation in a separate transcript file.

This means your main context stays clean. You get the answer without all the noise of the journey it took to find it. The tradeoff is that your main conversation doesn't see how the subagent reached its conclusions.

### A Practical Example

Say you're exploring an unfamiliar codebase and you want to know which service handles refunds. Without a subagent, Claude might read 15 files, run several searches, and trace through multiple function calls. All of that fills your context window, even though you only needed one fact.

With a subagent, the experience is much cleaner. You ask the question, the Explore subagent spins up, does all that digging in its own context, and hands back a focused answer.

Your main context window only records the question and the summary -- not the 15 files that were read along the way.

### Built-in Subagents

Claude Code ships with several built-in subagents you can use right away:

* **General purpose subagent:** for multi-step tasks that require both exploration and action
* **Explore:** for fast searching and navigation of codebases
* **Plan:** used during plan mode for research and analysis of your codebase before presenting a plan

### Custom Subagents

Beyond the built-in options, you can create your own subagents with custom system prompts and tool access. This lets you define specialized agents tailored to your workflow -- a code reviewer, a test writer, a documentation generator, or anything else you need.

### Key Takeaways

Subagents give you three main benefits:

* They break work into focused pieces, letting each subagent concentrate on a specific task
* They keep your main context window clean by isolating all the intermediate work
* They bring back just the information you need as a concise summary

Whether you're using the built-in subagents or creating your own, they're a practical way to get more out of longer Claude Code sessions. The less noise in your main context, the longer and more effectively you can work.

## Designing effective subagents

<img src="images/youtube.svg" width="20" height="20" style="vertical-align: middle;" /> [YouTube Video: Designing Effective Subagents](https://www.youtube.com/watch?v=WPxWKT_OaU4)

Now that you know how to create subagents, let's look at the patterns that make them actually effective. A subagent that's poorly configured will wander, run too long, or produce output the main agent can't use. The fixes come down to four things: writing good descriptions, defining an output format, reporting obstacles, and limiting tool access.

### How Subagent Config Data Gets Used

When you send a message to the main context window agent, the `name` and `description` of every available subagent are included in the system prompt. This is how the main agent decides which subagent to launch and when. If you want better control over when a subagent gets triggered automatically, the name and description are what you should tweak.

The `description` also plays a second role. When the main agent launches a subagent, it writes an input prompt to kick off the task. It uses the `description` as guidance for writing that prompt. So the `description` doesn't just control when a subagent runs -- it shapes what the subagent is told to do.

A subagent config file's name and `description` fields, with an arrow showing them flowing into the main agent's prompt input

![Subagents Description](images/sub_agents_description.png)

### Writing Descriptions That Shape Input Prompts

Consider a code review subagent. With a generic description, the main agent might write an input prompt like "use git diff to find the current changes." That's vague. The subagent has to figure out which files matter on its own.

If you update the description to include something like "You must tell the agent precisely which files you want it to review," the main agent will now write a much more specific input prompt that lists the actual files to review.

This same technique works across different types of subagents. For example, adding "return sources that can be cited" to a web search subagent's description causes the main agent to include that instruction when delegating the task.

The main agent delegating to the code-quality-reviewer subagent with a specific input prompt that lists the modified file and review focus areas

![Code Review Subagent](images/code_review_subagent.png)

### Defining an Output Format

The single most important improvement you can make to a subagent is defining an output format in its system prompt. This does two things:

* It creates natural stopping points -- the subagent knows it's done when it has filled in each section of the format.
* It prevents the subagent from running too long. Without a defined output, subagents struggle to decide when enough research has been done and tend to run much longer than necessary.

Here's an example of a structured output format for a code review subagent:

```
Provide your review in a structured format:

Summary: Brief overview of what you reviewed and overall assessment
1. Critical Issues: Any security vulnerabilities, data integrity risks, or logic errors that must be fixed immediately
2. Major Issues: Quality problems, architecture misalignment, or significant performance concerns
3. Minor Issues: Style inconsistencies, documentation gaps, or minor optimizations
4. Recommendations: Suggestions for improvement, refactoring opportunities, or best practices to apply
5. Approval Status: Clear statement of whether the code is ready to merge/deploy or requires changes
```

This format gives the subagent a clear checklist to work through. Once every section is filled in, the subagent knows it can stop.

### Reporting Obstacles

When a subagent discovers a workaround during its work -- like solving a dependency issue or finding that a certain command needs particular flags -- those details need to appear in the summary it returns. If they don't, the main thread has to rediscover the same solutions on its own, which wastes time and tokens.

The kinds of things you want surfaced include:

* Setup issues or environment quirks
* Workarounds discovered during the task
* Commands that needed special flags or configuration
* Dependencies or imports that caused problems

The way to get this information is to explicitly ask for it in the output format. Adding an "Obstacles Encountered" section to your output template surfaces this information reliably.

```
7. Obstacles Encountered: Report any obstacles encountered during the review process. This can be: setup issues, workarounds discovered or environment quirks. Report commands that needed a special flag or configuration. Report dependencies or imports that caused problems.
```

![code-quality-reviewer system prompt](images/code_quality_review_system_prompty.png)

### Limiting Tool Access

Not every subagent needs access to every tool. Think about what a subagent actually needs to do, and only give it the tools required for that job. This does two things: it prevents unintended side effects, and it makes each subagent's role clearer when you have several of them.

Here's how to think about tool access for common subagent types:

* **Research / read-only subagent:** Only needs `Glob`, `Grep`, and `Read`. Cannot accidentally modify files.
* **Code reviewer:** Needs `Bash` access to run `git diff` and see what changed, but still doesn't need Edit or Write.
* **Styling / code modification agent:** This is where you give `Edit` and `Write` access, because the subagent's job is to actually change your code.

### Putting It All Together

Effective subagents share four characteristics:

1. **Specific descriptions** -- The description controls when the subagent is launched and what instructions it receives. Write it to steer both.
2. **Structured output** -- Define an output format in the system prompt so the subagent knows when it's done and returns information the main thread can use.
3. **Obstacle reporting** -- Include a section in the output format for workarounds, quirks, and problems so the main thread doesn't have to rediscover them.
4. **Limited tool access** -- Only give a subagent the tools it actually needs. Read-only for research, bash for reviewers, edit/write only for agents that should change code.

Each of these patterns is simple on its own, but together they turn a subagent from something that vaguely tries to help into a focused, predictable worker that finishes on time and reports back clearly.

## Using Subagents effectively

<img src="images/youtube.svg" width="20" height="20" style="vertical-align: middle;" /> [YouTube Video: Using Subagents Effectively](https://www.youtube.com/watch?v=n5LoKZ8Oa-A)

You know how to create subagents and design them well. Now the question is: `when do they actually help, and when do they get in the way?` The difference comes down to one thing -- whether the intermediate work matters to your main thread.

### When subagents shine

Subagents work best when the exploration is separate from the execution. If each step in a task depends on what the previous step discovered, you want that work in your main thread. But if you just need an answer and don't care about the journey, delegate it.

Subagents excel at tasks where:

* You need a result, not a play-by-play of how it was found
* The exploratory work would clutter your main thread's context
* The task benefits from a fresh perspective or a custom system prompt

#### Research tasks

**Research is the classic subagent use case**. Consider investigating how authentication works in an unfamiliar codebase. Your main thread needs to know where the JWT is validated, but it doesn't need to see every file that was searched along the way.

A research subagent can read dozens of files, trace through function calls, and explore different code paths. All that exploration stays in the subagent's context. Your main thread receives a clean summary like:

>
> JWT validation happens in `middleware/auth.js` line 42, called from the Express router in `route/api.js`

The subagent did the heavy lifting. Your main thread gets exactly what it needs to move forward.

#### Code Reviews

Claude reviews code more effectively when the code is presented as being authored by someone else. If you built a feature over many turns with your main thread, asking that same thread to review it often produces weak feedback. Claude was involved in creating it, so it has trouble seeing it with fresh eyes.

A reviewer subagent sees the changes in a separate context. It runs git diff, reads the modified files, and applies its specialized review criteria without the history of how the code was written. This separation also lets you encode project-specific review standards in the subagent's system prompt, ensuring consistent review criteria across the team.

### Custom System Prompts

Claude Code's default system prompt emphasizes concise, code-focused responses. That works great for coding, but not for everything.

Here are two cases where a custom system prompt makes the subagent genuinely better than the main thread:

* **Copywriting subagent** -- Give it instructions about tone, audience, and style. Claude Code's default prompt tends toward concise technical writing, which really isn't what you want for a landing page or email campaign. A copywriting subagent can have completely different instructions about voice and structure.
* **Styling subagent** -- Tell it in its system prompt to read your design system files first, so it knows your color variables, spacing conventions, and component patterns before it starts writing any CSS.

### When Subagents Hurt

The overhead of launching a subagent -- hiding its work from the main thread and compressing its findings into a summary -- only makes sense when the subagent does something the main thread can't. There are three common anti-patterns to watch out for.

#### Expert Claims

Subagents that claim expertise rarely help. Prompts like `"you are a Python expert"` or `"you are a Kubernetes specialist"` add no value because Claude already has that knowledge. There's nothing a so-called expert subagent can do that your main thread can't do directly.

#### Sequential Pipelines

Sequential subagent pipelines create problems. Consider a three-agent flow: one to reproduce a bug, one to debug it, and one to fix it. Pipelines work when tasks are truly independent. They fail when each step depends on discoveries from the previous step -- and bug fixing almost always does. Information gets lost in the handoff between agents.

#### Test Runners

Test runner subagents tend to hide information you need. When tests fail, you want the full output to diagnose issues. A subagent that returns _"tests failed"_ forces you to create additional debug scripts to get details that would have been visible in direct output. Testing has shown that the test runner pattern performed worst among all configurations.

### The Decision Rule

When you're deciding whether to use a subagent, ask yourself one question: `does the intermediate work matter?`

**If the answer is no** -- you just need the final result -- **delegate it to a subagent**. **If the answer is yes** -- you need to see and react to what's happening along the way -- **keep it in your main thread**.

Use subagents for:

* Research and exploration
* Code reviews
* Tasks that need a custom system prompt

Avoid subagents for:

* "Expert" personas that don't add real capability
* Multi-step pipelines where each step depends on the last
* Running tests where you need full output for debugging

## What is tool use?

<img src="images/youtube.svg" width="20" height="20" style="vertical-align: middle;" /> [YouTube Video: What is tool use on the Claude Platform?](https://www.youtube.com/watch?v=Ao759wXbRc0)

Your existing workflows rely on many technologies, such as project management software, databases and files. Claude cannot check these by itself. It relies on **tools**, which give it access to external data and actions.

### What a tool is

A **tool** is a function that you define and make available to Claude. You describe what it does and what inputs it takes, and Claude decides when to call it.

**Claude does not execute the tool. Your code does.** The flow is:

1. Claude requests a tool call.
2. Your code executes the function.
3. You send the result back to Claude, and it keeps going.

### How tools are defined

A tool definition has three parts: a `name`, a `description` and an `input_schema`. You pass them to Claude in the request body as `tools` array.

The **description** is what Claude reads to decide whether to call the tool. If you write a vague description, you get bad tool use. This is the number one reason agents misfire or don't grab the tools that are available to them. **Be specific.**

Here's what a tool definition looks like:

```json
{
  "name": "lookup_building_code",
  "description": "Look up a specific building code section by its identifier. Returns the full text of that code section.",
  "input_schema": {
    "type": "object",
    "properties": {
      "section": {
        "type": "string",
        "description": "The building code section to look up"
      }
    },
    "required": ["section"]
  }
}
```

So what happens when we use this? Say we send an agent a compliance report. On the first turn, Claude returns `stop_reason: "tool_use"` -- that's our signal. Here's what that response looks like:

![Response indicating tool usage](images/tool_use_response.png)

Our loop calls `lookup_building_code` with the parameter Claude requested, then feeds the result back as a tool result — a user message containing a `tool_result` block tied to the tool call's id:

![Tool Result Block](images/tool_result_block.png)

And Claude keeps going. At that point, we can keep calling tools and returning results to Claude until it has what it needs.

### Multiple tools: letting Claude pick

One tool is useful, but the interesting part is giving Claude multiple tools and watching it pick which one to use, in what order.

Picture this scenario: you're packing for a three-day trip to Denver, and you want both today's weather and the forecast for the next few days. So we declare two tools instead of one:

```typescript
const tools = [
  {
    name: "get_weather",
    description: "Get today's current weather for a city.",
    input_schema: {
      type: "object",
      properties: {
        city: { type: "string", description: "The city to check" }
      },
      required: ["city"]
    }
  },
  {
    name: "get_forecast",
    description: "Get the weather forecast for the next few days for a city.",
    input_schema: {
      type: "object",
      properties: {
        city: { type: "string", description: "The city to check" }
      },
      required: ["city"]
    }
  }
];
```

The loop is identical to the agent loops we've already seen. The only new piece is a `runTool` function that dispatches on the tool name with a `switch` statement — this block of code is just where your code actually runs:

```typescript
function runTool(name, input) {
  switch (name) {
    case "get_weather":
      return getWeather(input.city);
    case "get_forecast":
      return getForecast(input.city);
  }
}

while (true) {
  const response = await client.messages.create({
    model: "claude-sonnet-5",
    max_tokens: 1024,
    messages,
    tools,
  });

  if (response.stop_reason !== "tool_use") {
    // Claude is done — this is the final answer
    break;
  }

  messages.push({ role: "assistant", content: response.content });

  const toolResults = response.content
    .filter((block) => block.type === "tool_use")
    .map((block) => ({
      type: "tool_result",
      tool_use_id: block.id,
      content: runTool(block.name, block.input),
    }));

  messages.push({ role: "user", content: toolResults });
}
```

**And the equivalent Python code would be**

```python
import logging
from collections.abc import Mapping

import anthropic
from anthropic.types import Message, MessageParam, ToolParam, ToolResultBlockParam

# assume our tool functions are defined in a wether 
# subdirectory in the same package
from .weather import get_forecast, get_weather

logger = logging.getLogger(__name__)

# the tools definiton
tools = [
    {
        "name": "get_weather",
        "description": "Get today's current weather for a city.",
        "input_schema": {
            "type": "object",
            "properties": {
                "city": {"type": "string", "description": "The city to check"}
            },
            "required": ["city"],
        },
    },
    {
        "name": "get_forecast",
        "description": "Get the weather forecast for the next few days for a city.",
        "input_schema": {
            "type": "object",
            "properties": {
                "city": {"type": "string", "description": "The city to check"}
            },
            "required": ["city"],
        },
    },
]

def run_tool(name: str, tool_input: Mapping[str, object]) -> str:
    """Dispatch a tool call to the matching function returns tool output as a string"""

    city = tool_input.get("city")
    if not isinstance(city, str):
        raise ValueError("Input 'city' must be a string.")

    match name:
        case "get_weather":
            return get_weather(city)
        case "get_forecast":
            return get_forecast(city)
        case _:
            raise ValueError(f"Unknown tool: {name}")


def run_loop(
    client: anthropic.Anthropic,
    messages: list[MessageParam],
    tools: list[ToolParam],
    max_turns: int = 8,
) -> Message:
    """Call Claude and run tools until it gives a final answer as a Claude message """

    if not messages or max_turns < 1:
        raise ValueError("Provide at least one message and a positive max_turns.")

    # A fixed limit prevents an endless and costly loop.
    for _ in range(max_turns):
        response = client.messages.create(
            model="claude-sonnet-5",
            max_tokens=1024,
            messages=messages,
            tools=tools,
        )

        # Claude is done. This is the final answer.
        if response.stop_reason == "end_turn":
            return response

        # Other reasons, such as a token limit, mean the answer is not usable.
        if response.stop_reason != "tool_use":
            raise RuntimeError(f"Unexpected stop reason: {response.stop_reason}")

        messages.append({"role": "assistant", "content": response.content})

        tool_results: list[ToolResultBlockParam] = []
        for block in response.content:
            if block.type != "tool_use":
                continue
            try:
                content, is_error = run_tool(block.name, block.input), False
            except ValueError as exc:
                # Sending the error back lets Claude correct its request.
                logger.warning("Tool %s failed: %s", block.name, exc)
                content, is_error = str(exc), True
            tool_results.append(
                {
                    "type": "tool_result",
                    "tool_use_id": block.id,
                    "content": content,
                    "is_error": is_error,
                }
            )

        messages.append({"role": "user", "content": tool_results})

    raise RuntimeError(f"No final answer after {max_turns} turns.")
```

And that's the whole pattern. Want a third tool? Add it to the `tools` array/list, add a case to the `switch`/`match`, and you're done.

Run this, and you'll see Claude call `get_weather` and then `get_forecast` — sometimes in the same turn, sometimes one after the other. Then it answers: `pack layers, expect snow flurries today, warming through the week.`

**Now notice how Claude chose.** It read the descriptions, mapped your prompt to `"today's weather"` and `"the next few days,"` and picked the right tool for each. That's why your tool descriptions really matter.

### The tool runner: skip the boilerplate

You've probably already spotted two red flags with what we just wrote:

* That's a lot of code for two simple lookups.
* In a real codebase, you don't want to handwrite JSON schemas for every function you have. It's like writing your code twice.

That's where the **tool runner** comes in. It ships in beta in the Claude SDKs: TypeScript, Python, Ruby, C#, Go, Java, and PHP. You define each tool once, and the runner handles the entire tool use / tool result loop internally.

In TypeScript, the runner's recommended helper, `betaZodTool()`, describes each tool with a short schema written in Zod, a TypeScript library for declaring and validating the shape of data. The helper needs **Zod 3.25.0** or later, which a fresh install gets you:

```bash
npm install zod
```

**Your code shrinks down to:** describe the tool, send the prompt, wait for the result. Here's the same two-tool weather demo wired through the tool runner:

```typescript
import { betaZodTool } from "@anthropic-ai/sdk/helpers/beta/zod";
import { z } from "zod";

// Wrap the same two lookups we ran by hand, each with a short Zod schema
const weatherTool = betaZodTool({
  name: "get_weather",
  description: "Get today's current weather for a city.",
  inputSchema: z.object({
    city: z.string().describe("The city to check"),
  }),
  run: async ({ city }) => getWeather(city),
});

const forecastTool = betaZodTool({
  name: "get_forecast",
  description: "Get the weather forecast for the next few days for a city.",
  inputSchema: z.object({
    city: z.string().describe("The city to check"),
  }),
  run: async ({ city }) => getForecast(city),
});

const runner = client.beta.messages.toolRunner({
  model: "claude-sonnet-5",
  max_tokens: 1024,
  messages: [
    {
      role: "user",
      content:
        "I'm packing for a three-day trip to Denver. What's the weather today and over the next few days?",
    },
  ],
  tools: [weatherTool, forecastTool],
});

// Await the runner to get the final message after all the tool ping-pong has settled
const finalMessage = await runner;
```

**And the equivalent Python code is***

The script below is the Python equivalent and runs on its own. I assumed Python 3.12+ and anthropic 2.16.0, and added synthetic weather data because your snippet does not define getWeather or getForecast. I could not execute it here, so I have not confirmed that it runs.

weather_runner.py:

```python
"""Weather demo using the Claude SDK tool runner (beta)."""

import logging
from typing import Final

import anthropic
from anthropic import beta_tool
from anthropic.types.beta import BetaMessage, BetaMessageParam

# weather.py sits in the same package. Aliases avoid clashing with the tool names.
from .weather import get_forecast as fetch_forecast
from .weather import get_weather as fetch_weather

logger = logging.getLogger(__name__)

PROMPT: Final = (
    "I'm packing for a three-day trip to Denver. "
    "What's the weather today and over the next few days?"
)


# The decorator builds each tool definition, so no handwritten JSON schema is needed.
@beta_tool
def get_weather(city: str) -> str:
    """Get today's current weather for a city.

    Args:
        city: The city to check
    """
    return fetch_weather(city)


@beta_tool
def get_forecast(city: str) -> str:
    """Get the weather forecast for the next few days for a city.

    Args:
        city: The city to check
    """
    return fetch_forecast(city)


def run_with_runner(
    client: anthropic.Anthropic,
    messages: list[BetaMessageParam],
    max_turns: int = 8,
) -> BetaMessage:
    """Let the tool runner call Claude and the tools until there is a final answer.

    Args:
        client: Anthropic API client.
        messages: Conversation so far.
        max_turns: Maximum number of runner iterations.

    Returns:
        Claude's final message.

    Raises:
        ValueError: If messages is empty or max_turns is below 1.
        RuntimeError: If Claude does not finish its answer.
        anthropic.AnthropicError: If the API call fails.
    """
    if not messages or max_turns < 1:
        raise ValueError("Provide at least one message and a positive max_turns.")

    runner = client.beta.messages.tool_runner(
        model="claude-sonnet-5",
        max_tokens=1024,
        max_iterations=max_turns,  # Prevents an endless and costly loop.
        messages=messages,
        tools=[get_weather, get_forecast],
    )
    # The runner executes tools and reports their exceptions back to Claude.
    final_message = runner.until_done()

    # A token or iteration limit leaves the answer unfinished.
    if final_message.stop_reason != "end_turn":
        raise RuntimeError(f"Unexpected stop reason: {final_message.stop_reason}")
    return final_message


def main() -> None:
    """Run the demo and print the answer."""
    logging.basicConfig(level=logging.INFO)
    try:
        final = run_with_runner(anthropic.Anthropic(), [{"role": "user", "content": PROMPT}])
    except (anthropic.AnthropicError, RuntimeError) as exc:
        logger.error("Tool runner failed: %s", exc)
        raise SystemExit(1) from exc
    print("".join(block.text for block in final.content if block.type == "text"))


if __name__ == "__main__":
    main()
```

Same scenario, a fraction of the code:

* **No while loop**, no stop reason switch, no manually pushing tool results back into messages — the runner handles all of that.
* **No handwritten JSON schemas**, just a short Zod schema per tool, which also validates the input Claude sends.
* Each run function wraps the same lookup we ran by hand a minute ago.
* Awaiting the runner returns the final assistant message once everything has settled.

Run it, and you get the same answer.

### Real tools wrap your existing code

In real life, your tools wouldn't be hardcoded weather data. They'd wrap actual functions you already have in your application.

Take a compliance review agent: its tools are thin wrappers around `lookup_building_code` and `search_building_code` functions that already exist in the codebase. With the tool runner, you wrap each of those functions in a short tool definition with its own Zod schema/`@beta_tool` decorator, and the agent cites specific code sections in every finding it writes:

![Compliance review app showing a structural report alongside agent findings,](images/compliance_review_app.png)

### Recap

* **Tools give Claude access to your systems**. A tool is a function you define and expose; Claude decides when to call it, and your code executes it.
* **Tools are JSON schemas** with a `name`, a `description`, and an `input schema`, passed in the request as a tools array.
* **Write specific descriptions**. Vague descriptions are the number one reason agents misfire.
* `stop_reason: "tool_use"` is your signal to run the tool and feed the result back as a tool result.
* For multiple tools, dispatch on the tool name. Adding a tool means adding to the array and adding a case.
* The SDK's tool runner (available in beta across the Claude SDKs) handles the whole loop, and in TypeScript each tool is a short definition with a Zod schema. Or you can run the loop yourself.
* You execute, or you delegate the loop. At the far end of that spectrum, managed agents delegate the whole agent to Anthropic.

## What are Managed Agents?

<img src="images/youtube.svg" width="20" height="20" style="vertical-align: middle;" /> [YouTube Video: What are managed agents on the Claude Platform?](https://www.youtube.com/watch?v=haeslvB0zpg)

**Claude Managed Agents** is a suite of APIs for building and deploying agents at scale. You define agents with specific tools, personas, and capabilities. You configure sandbox environments with the right packages and network controls. Then you fire off sessions from your own application, and Claude does the work inside an isolated container with full file system access, bash execution, and web search.

### The agent loop, hosted for you

Under the hood, this is an **agent loop**: Claude reasons, calls a tool, reads the result, and repeats until the job is done. If you've built agents before, you've probably written this kind of loop yourself. Managed agents takes that same loop and hosts it on Anthropic's infrastructure, so you don't have to run it.

You'll find Managed Agents in its own section of the Claude Console.

The best way to understand what this unlocks is to walk through a few examples.

#### Example 1: A Kanban board that does the work

Picture a Kanban board sitting on top of managed agents. You drag a ticket into the "in progress" column, and that fires off a session automatically. Say the ticket reads `"optimize website performance."`. Here's what happens:

1. Your back end creates a session.
2. The session points to an environment you configured with Lighthouse and Puppeteer pre-installed.
3. Your GitHub repo gets mounted into the container.

Now Claude has the codebase, the tools, and a **rubric** (checklist) that defines what done looks like:

* Lighthouse score above 90
* No render-blocking resources
* All images lazy loaded

Claude runs the audit, then starts compressing images, inlining CSS, and deferring scripts. Every tool call streams back to the board in real time through the event stream, so you can watch the work as it happens.

Then the rubric kicks in. A separate grader, running in its own context window, evaluates the output against your criteria. Claude reads that feedback, goes back in, fixes what it missed, and resubmits. In the demo, that loop takes the Lighthouse score up to 96.

**One more thing:** you can drag a second ticket over while the first is still running. Two sessions, two containers, two separate tasks running in parallel.

![Kanban Development Board with 2 tockets in Progress](images/kanban_board.png)


#### Example 2: A recurring research agent with memory

Here's a different shape of agent: one whose job is to track prices and plan changes across every SaaS tool your company pays for, with a report ready before stand-up.

![Pricing Research App](images/recurring_research_agent.png)

On each run, the agent:

* Searches the web for current pricing pages, checks for plan tier changes, and flags new features that might affect your contracts
* Runs a cost analysis in Python inside the sandbox
* Uses an Excel spreadsheet skill and writes an executive summary
* Posts a link to Slack and creates a review task in Asana, both through MCP servers

The agent also reads from and writes to a **memory store**. Before it starts, it checks what it found last week. After it finishes, it stores what changed. So next Monday's report can say "compute costs are 15% lower since last week" instead of listing the same static pricing data every time.

![Recurring Research Agent's Memory Panel](images/recurring_research_agent_mem_panel.png)

#### Example 3: Incident response with multiple agents

Now imagine an alert fires from your monitoring stack. Your back end receives the alert payload and sends it into a new session as a user message. If an agent needs more from your monitoring stack, it calls a custom tool: your back end runs it and returns the result to the same session. This session uses multi-agent coordination:

A coordinator agent receives the alert and delegates to three specialists.

* Each specialist runs in its own context window on the same shared file system.
* The specialists report back, and the coordinator synthesizes their findings into a single incident summary.

![Incident Response Dashboard](images/incident_response_dashboard.png)

Before the summary goes to Slack, the permission policy fires. You see the draft on screen, approve it, and the message goes out. Sensitive actions wait for a human.

Memory ties all of this together. The coordinator checks past incidents in the memory store and flags a pattern: "this looks like the DNS resolution issue from two weeks ago that was caused by a misconfigured TTL." The next time a similar alert fires, the agent starts with that context instead of diagnosing from scratch.

### The building blocks

Across these examples, managed agents gives developers the tools to deliver a fully managed, stateful agent experience built on:

* **Agents** — definitions with specific tools, personas, and capabilities
* **Sessions** — individual runs you fire off from your own application
* **Environments** — sandboxes with the right packages and network controls
* **Tools** — including custom tools on your back end
* **MCP** — connections to services like Slack and Asana
* **Memory** — a store the agent reads before starting and writes to when done
* **Outcomes** — rubrics and graders that define and check what done looks like
* **Multi-agent coordination** — coordinators delegating to specialists

### Recap

* **Claude Managed Agents** is a suite of APIs for building and deploying agents at scale, hosted on Anthropic's infrastructure.
* It runs the familiar agent loop — reason, call a tool, read the result, repeat — inside an isolated container with file system access, bash execution, and web search.
* Sessions run in environments you configure, work in parallel, and stream tool calls back to your app in real time.
* Rubrics and separate graders let you define success criteria; Claude iterates until it meets them.
* Memory, MCP servers, custom tools, permission policies, and multi-agent coordination round out the stateful agent experience.
* You define what done looks like. Claude works until it gets there.

## Building your first managed agent

<img src="images/youtube.svg" width="20" height="20" style="vertical-align: middle;" /> [YouTube Video: Building your first Claude managed agent](https://www.youtube.com/watch?v=1Rl3gZrlQJo)

If you've built an agent loop by hand, you know the drill: while loops, stop reason switches, tool executions. That works, and for a lot of features it's actually the right shape. But sometimes that loop is going to run for a very long time — minutes, maybe even hours — across many tools, with state to keep, files to write, and work to resume after a network hiccup. At that point, you don't want to run the loop on your server. You want to delegate it. That's what managed agents are.

### What is a managed agent?

A managed agent is an agent loop that runs on Anthropic's infrastructure instead of yours. You describe the agent once, you give it an environment to work in, and you start a session. Anthropic runs the loop, and you just stream the events back out as it works.

Managed agents are enabled by default for every API account — no special access needed.

### The four primitives

There are four primitives, and they come in order:

1. **Agent** — the persona: model, system prompt, and toolset. This is reusable across many runs.
2. **Environment** — where the agent runs: cloud or self-hosted, networking config, and so on.
3. **Session** — a single run of an agent inside a certain environment. The session is the unit of work.
4. **Events** — the messages flowing in and out: the agent's actions, the tool calls, the results, the replies.

Here's how the pieces fit together: your app talks to a session, the session drives work inside the environment, and everything that happens flows back out through the event stream:

![Architecture Diagram showing a working Agent](images/architecture_diagram_showing_managed_agent.png)

Notice the shift here: you're not running a while loop. You're sending events and reading events.

### The smallest possible managed agent

Let's build the smallest managed agent that does something useful: create a file in the temp drive, count its lines, and report back.

For tools, **we'll use the agent toolset** — Anthropic's bundled `file`, `bash`, and `web tools`. They work fine for this task, so we don't have to define any tools ourselves.

#### Step 1: Create the agent

First, we create the agent. Note the agent toolset defined right in the tools array — that's the bundled toolset:

```python
import anthropic

client = anthropic.Anthropic()

agent = client.beta.agents.create(
    name="Line Counter",
    model="claude-opus-5",
    system="You are a helpful agent that completes small file tasks.",
    tools=[
        {
          "type": "agent_toolset_20260401", 
          "default_config": {"enabled": True}
        }
    ],
)
```

**Remember:** the agent is reusable. Create it once and run it across many sessions.

#### Step 2: Create the environment

Next, the environment. It defines the sandbox your agent runs in: cloud, with _limited_ networking. With _limited_, the sandbox and the web tools reach only the hosts you list in `allowed_hosts`. This task needs no network, so we list none. Use `unrestricted` only when the agent must reach sites you can't list in advance. Each session gets its own sandbox, and that's where the file gets written:

```python
environment = client.beta.environments.create(
    name="line-counter-env",
    config={
        "type": "cloud",
        "networking": {"type": "limited"},
    },
)
```

#### Step 3: Create the session

Then we create a session with our agent and environment, plus an optional title. The session is the unit of work:

```python
session = client.beta.sessions.create(
    agent=agent.id,
    environment_id=environment.id,
    title="Count lines demo",
)
```

#### Step 4: Open the stream, then send the kickoff

Now we open the event stream — **and notice that we do this first**. The stream only delivers events that occur after it opens, so always open it before sending the kickoff message. Then we send the user message into the live stream:

```python
with client.beta.sessions.events.stream(session_id=session.id) as stream:
    # Stream is open — now send the kickoff
    client.beta.sessions.events.send(
        session_id=session.id,
        events=[
            {
                "type": "user.message",
                "content": [
                    {
                        "type": "text",
                        "text": "Create a file in the temp directory, "
                                "count its lines, and report back.",
                    }
                ],
            }
        ],
    )
```

**Notice it's `events` — plural**. Events are how everything flows in this API.

#### Step 5: Consume the stream

Finally, we consume the stream. There are three event types that matter for this demo:

* `agent.message` — Claude's text
* `agent.tool_use` — what tool Claude picked
* `session.status_idle` — the agent has stopped and is waiting for input

This demo stops at the first idle event. In your own app, check `event.stop_reason.type` before you treat the work as done: `end_turn` means the agent finished its turn or you interrupted it, and `requires_action` means a tool call needs an answer from you.

```python
    for event in stream:
        if event.type == "agent.message":
            for block in event.content:
                if block.type == "text":
                    print(block.text, end="", flush=True)
        elif event.type == "agent.tool_use":
            print(f"\n[tool] {event.name}")
        elif event.type == "session.status_idle":
            print("\n--- Agent done ---")
            break
```

Run it, and the output is the agent reasoning out loud — actual text, the tools it picks, and a final answer. All of it running inside Anthropic's container, not yours:

![Managed Agent Run - Terminal Output](images/terminal_output_of_managed_agent_run.png)

### The trade

Usually with agents, we have our own loop where we have to control everything. With managed agents, you delegate that loop, the sandbox, and the resumability — and just consume the event stream as it comes in. The session's event history is stored on the server. So if your connection drops, open a new stream, list the past events to see what you missed, and skip any live event the list already returned. See Reconnect without missing events for the code.

In a production app, this is the shape for long-running, file-touching, "go organize this for me" tasks. Picture a file share cleanup: a managed agent reads a target directory structure spec, walks the messy incoming folder, moves files into the right project folders, archives duplicates and zero-byte garbage, and flags anything it can't confidently place — all in a session that can run for minutes against thousands of files. Here's what that looks like in a real app — a fileshare cleanup dashboard streaming the agent's activity live as it sorts, archives, and flags files:

![Fileshare Cleanup App](images/fileshare_cleanup_app.png)

### Recap

* Managed agents are the agent loop, run for you — on Anthropic's infrastructure instead of your server.
* The flow is: create an agent, create an environment, create a session, send events in, and stream events out.
* The agent (model, system prompt, toolset) is reusable across runs; the session is a single run; events are how everything flows.
* Open the event stream before sending your kickoff message — it only delivers events that occur after it opens.
* Watch for three events: `agent.message` (text), `agent.tool_use` (tool picks), and `session.status_idle` (stopped and waiting for input, with `stop_reason.type` saying why).
* Reach for managed agents when the loop would run too long, do too much, or need to survive a hiccup. Reach for a manual loop when you want full control.

## Context Management

<img src="images/youtube.svg" width="20" height="20" style="vertical-align: middle;" /> [YouTube Video: Context management for Claude agents](https://www.youtube.com/watch?v=jZQ6b_vVHRc)

Every request you send Claude has a context window. A million tokens sounds like a lot, but it runs out faster than you think once you're shipping a real agent. That's where context management comes in: it's how you stay inside the window without losing what matters.

### What counts as context

Context is everything Claude sees on a given turn:

* The system prompt
* The message history
* Tool definitions and tool results
* Attached files and skills
* Thinking blocks

![5 Components of the Context](images/components_of_context.png)

It's the input to every single API call. You pay for it on the way in, and you pay for it on the way out. And once the window is full, the request fails.

So the goal isn't to fit everything in. The goal is to fit the right things in.

**Anthropic publishes four patterns for managing context** in long-running agents. Three are first-class API features, and one is a design pattern.

![Four Patterns for Managing Context](images/four_patterns_for_managing_context.png)

#### Pattern 1: Just-in-time context

Don't load everything upfront. Load what the agent needs now, and let it pull more in via tools when it asks.

Think of a compliance review agent. It doesn't get the entire building code book stuffed into its system prompt — it calls a `lookup_building_code` tool when it needs a specific section. This is the design pattern of the four: nothing special in the API, just a deliberate choice about what you load and when.

#### Pattern 2: Server-side compaction

When a conversation runs long, Anthropic's server-side compaction summarizes old turns into a single block. You opt in by adding a `context_management` key to your request, holding an edit with a type:

```python
response = client.beta.messages.create(
    betas=["compact-2026-01-12"],
    model="claude-opus-5",
    max_tokens=1024,
    context_management={
        "edits": [
            {"type": "compact_20260112"}
        ]
    },
    messages=messages,
)
```

The API auto-summarizes when the input crosses the trigger threshold. You don't have to track conversation length yourself.

#### Pattern 3: Prompt caching

Prompt caching lets you mark the stable parts of a request — the system prompt, the tool definitions, a long document — and reuse them across calls at a fraction of the cost.

The math matters more than it looks. If your system prompt is 4,000 tokens and you call it 100 times an hour, caching is the difference between a usable bill and a phone call from finance.

#### Pattern 4: The memory tool

Some context needs to survive across sessions: user preferences, the agent's running notes, what was decided last week. The recommended primitive for this is the memory tool.

Here's how it works:

* Claude reads and writes to a memory directory via tool calls.
* You implement the storage backend client-side — a file system, a database, an encrypted store, whatever you want.
* Anthropic auto-injects a system instruction telling Claude to check the memory directory before starting work.

![Memory Directory](images/memory_directory.png)

### Layering the patterns

In a production app, you'll usually layer all four at once. The compliance review agent caches its system prompt and tool definitions, and pulls building code sections in just in time via `lookup_building_code`.

Each pattern handles a different failure mode: cost, window size, statelessness. Pick the ones that match what's breaking for you.

### Recap

* Context is everything Claude sees on a turn — and it isn't free or infinite. Once the window fills, the request fails.
* **Just-in-time context:** load what's needed now, let tools pull in the rest. This is the design pattern of the four.
* **Server-side compaction:** add a context_management key, and the API summarizes old turns automatically when input crosses the trigger threshold.
* **Prompt caching:** mark stable parts of the request and reuse them across calls at a fraction of the cost.
* **The memory tool:** Claude reads and writes a memory directory via tool calls; you own the storage backend, so context survives across sessions.
* Four patterns, one goal. Wire them up by hand, or use Claude managed agents, which ship with caching and compaction on by default.

## How context affects Claude's performance

Many people use AI chat as an alternative to search. To do this safely, it's important to understand where LLMs get their information. When an LLM produces incorrect information, it's usually a side-effect of missing, incorrect, or low-quality context.

If you don't know why that happens, it's easy to feel that the model is attempting to deceive you by making up information. But once you understand where a model's knowledge comes from, you can more clearly anticipate where it might make a mistake. You can also see where your tokens are going, and decide when more context is worth paying for.

### Where answers come from?

It's a warm-up - just take a guess.

![Where do answers come from?](images/where_answers_come_from.png)

**Correct Ans: 4** All three happen. The lesson goes through them in that order: knowledge from training, whatever you put into the conversation, and what the model looks up on its own.

#### Parametric memory

Models sometimes just... know things. That `built-in knowledge is called parametric memory`, because it's baked into the model's weights, or parameters.

Nobody set out to build an encyclopedia, but the facts that LLMs can recite from memory emerged as a side-effect of learning to predict text.

**Where parametric memory runs out**

Parametric memory is better at some things than others. Below are sentences a model is in the process of writing by predicting the most likely next word. Click to reveal the next couple of words in each sentence, and then decide for yourself whether or not the model produced correct information.

**Exercise:** across six domains, reveal Claude's hidden reply tokens one at a time and judge whether its completion is correct, teaching how parametric memory predicts likely answers from training.

<div class="md-tabs">
  <input type="radio" name="claude-prediction-test" id="tab-claude-prediction-test-one" checked>
  <label for="tab-claude-prediction-test-one">History</label>
  <input type="radio" name="claude-prediction-test" id="tab-claude-prediction-test-two">
  <label for="tab-claude-prediction-test-two">Science</label>
  <input type="radio" name="claude-prediction-test" id="tab-claude-prediction-test-three">
  <label for="tab-claude-prediction-test-three">Programming</label>
  <div class="tab-panel">
    <p><img src="images/claude-prediction-test-history.png" style="width: 100%;"/></p>
  </div>
  <div class="tab-panel">
    <p><img src="images/claude-prediction-test-science.png" style="width: 100%;"/></p>
  </div>
  <div class="tab-panel">
    <p><img src="images/claude-prediction-test-programming.png" style="width: 100%;"/></p>
  </div>
</div>

**Adding context**

Take a look at a question Claude can't answer from training alone.

In this widget, if we tweak our question by providing additional context, the task gets noticeably easier for the model.

<div class="md-tabs">
  <input type="radio" name="claude-adding-context" id="tab-claude-adding-context-one" checked>
  <label for="tab-claude-adding-context-one">No Context</label>
  <input type="radio" name="claude-adding-context" id="tab-claude-adding-context-two">
  <label for="tab-claude-adding-context-two">Contrived Context</label>
  <input type="radio" name="claude-adding-context" id="tab-claude-adding-context-three">
  <label for="tab-claude-adding-context-three">Authentic Context</label>
  <div class="tab-panel">
    <p><img src="images/claude-adding-context-no-context.png" style="width: 100%;"/></p>
  </div>
  <div class="tab-panel">
    <p><img src="images/claude-adding-context-contrived-context.png" style="width: 100%;"/></p>
  </div>
  <div class="tab-panel">
    <p><img src="images/claude-adding-context-authentic-context.png" style="width: 100%;"/></p>
  </div>
</div>

If you've ever attached something to a chat with Claude, you already have some intuition here. The approach of giving the model everything it could possibly need is called context stuffing. Context stuffing generally works, but it comes up against some constraints.

### The context window

A language model's context has a maximum size. At the time of writing, current flagship Claude models can hold up to a million tokens. That's about three copies of Moby-Dick 😮. So how does anyone ever run out of room?

In the early days of AI chat, hitting the limit meant starting over. You may have reached this limit yourself at some point with a chat interface in 2024 or 2025. And yet when it happens, you know you've written way less than a novel or three - most of us just aren't that chatty. So where did your million tokens go? Let's explore.

**Filling the window**

# <-- Continue from here -->

Drive a normal chat interaction and watch your context window fill. To keep this example digestible, we'll imagine a model with a much smaller context window of only 1,000 tokens.

Simulation: the learner sends scripted chat turns about a gardening question into a small context window, watching a token bar fill with system prompt, messages, and tool results until the last reply can't fit, showing how overhead crowds out typed content.
A 1,000-token context window
system prompt + preloaded context
345 tokens
345/1,000 tokens
655 free
system345

I want to grow tomatoes in my backyard. Any tips for a beginner?
Where did the tokens go?

The question you typed was 28 tokens. The system prompt that came before it was 345, and the search result Claude pulled in was 184. In a real product the numbers are bigger, but the proportions are similar, meaning most of what you pay for in a long conversation is context you didn't write.

Compaction
When the context window nears its limit, the app asks Claude to summarize the whole conversation so far, and then that summary replaces the context that was there before.

Compaction allows you to continue your conversation instead of starting a new one. Here's how it works:

First, the app notices. Instead of sending a request that might overload the context window, the app withholds your next turn and initiates compaction.
Next, Claude summarizes. The conversation so far is passed to Claude with a prompt like "attached is a conversation between a human and a model. Please produce a summary of everything that has happened so far."
Finally, the conversation continues from that summary. The summary replaces the conversation history, and then your withheld query from step 1 is passed to Claude for a response.
Try it: compaction
Simulation: a full context window blocks Claude's reply until pressing Compact replaces the prior conversation with one short summary, freeing space so the reply completes. It shows how compaction extends a conversation past its limit, though summarizing can lose details.
The same window, full
system prompt + preloaded context
345 tokens
I want to grow tomatoes in my backyard. Any tips for a beginner?
28 tokens
Tomatoes are a great first crop. Start with transplants rather than seeds, give them 6–8 hours of direct sun, and water at the base. Where are you located?
55 tokens
When's the best time to plant tomato seeds in zone 7b?
18 tokens
tool call
12 tokens
web_search("best time plant tomato seeds zone 7b")
tool result
184 tokens
[1] almanac.com: Zone 7b, start seeds indoors 6–8 weeks before last frost. [2] ncsu.edu/extension: Piedmont NC last frost ≈ Apr 10–15. [3] burpee.com: Zone 7 tomato calendar, indoor sow Feb 15.
For zone 7b, start seeds indoors mid-February to early March, about 6–8 weeks before your last frost (around April 15). Harden them off for a week, then transplant outdoors late April.
62 tokens
What about pests? And how often should I water?
22 tokens
For pests, watch for hornworms (handpick them) and aphids (spray with water). Water deeply 1–2 inches per week, in the morning, at the base. Mulch helps retain moisture and prevent disease splash. Stake or cage your plants early. Want me to put together a planting calendar for your zone?
134 tokens
Yes, a calendar would be great.
12 tokens
872/1,000 tokens
full
128 free
system345
you80
Claude251
tool call12
tool result184

Claude's calendar reply needs about 140 tokens, but only 128 remain. The context window is full.
How well does compaction work?

Early compaction implementations were noticeably lossy - you could sometimes tell that guidance given before the summary hadn't survived it. Compaction prompts and models have both improved since, but it is still a summary, and can still occasionally result in lost details.

Written memory
Memory is how a hard-limited window can feel infinite: Claude writes a note in one conversation, and the notes are added back in at the start of the next.

Think of memory as Claude writing things down, Memento style, and reading them back later: Claude wakes up fully refreshed after a nap and can look around at the memory files it previously wrote for itself. We'll call this written memory, so it doesn't get mixed up with parametric memory.

Compaction is how Claude can continue a single conversation beyond the context limit. Written memory is how Claude keeps important details in context across multiple conversations.

Read the sketch left to right. On Tuesday you state a preference and Claude visibly writes it down. Then, on Thursday, in a fresh conversation, Claude hasn't been told the preference again. But the memory note is quietly inserted into context before your first message. This process enables Claude to remember your preferences over time based on the direct feedback you share.

Diagram: A static side-by-side sketch shows a stated preference saved as a memory note in one conversation, then automatically loaded into a fresh conversation's context before the next message, so Claude applies it unprompted.
Written memory
Conversation 1 · Tuesday
Keep updates to my team short and bulleted, please.
Done. That sounds like a standing preference, so I'm writing it down.
saved to memory
memory file "Prefers short, bulleted team updates."
nap
Conversation 2 · Thursday
memory file
loaded with memory in context
"Prefers short, bulleted team updates."
Email this week's update to my team.
Sent - short and bulleted, the way you like it.
The memory makes it into future conversations, even in a brand new session without Tuesday's full context.

Different Claude products implement memory differently. Claude Code reads CLAUDE.md files throughout a codebase, whereas claude.ai keeps memory in its settings. But even if the location is different, the process is the same: Claude writes important information down, and then a later instance of Claude reads it back at the start of the next conversation.

A week of memory
Five days with the same assistant. Notice what it writes down, and compare that to what it looks up fresh.

Walkthrough: step through five weekdays of sessions with the same assistant, viewing each day's chat alongside its memory file, with new lines marked and unchanged days flagged. It teaches that written memory selectively keeps durable facts while leaving changeable details to be looked up fresh.
A week of memory

Mon
1 line
Tue
2 lines
Wed
2 lines
Thu
3 lines
Fri
3 lines
Mon · Session
I'm coordinating the November leadership summit - about 250 people, working back from a Nov 12 date. Help me get organized?
Happy to. I'll remember the summit is your main project right now, so you won't have to re-explain it tomorrow.
memory file · end of Mon
# Memory
- Coordinating the November leadership summit (~250 attendees, working back from Nov 12)
+ new
1 / 5 days seen

1 session = 1 day here for simplicity. In practice, sessions and days aren't 1:1.

What's worth remembering?

Your project, your preferences, and your working relationships made the cut, but more ephemeral and granular details like the RSVP count and the catering quote did not. Claude can and should look those things up next time they come up, rather than writing them down and hoping they haven't changed.

Prepended context
Zooming out, a whole lot is added to the context before Claude sees your first token. The widget below shows what prepended context might be added to a conversation with Claude. The exact contents vary from product to product.

Explorer: steps through five blocks of context prepended before a learner's first message to Claude, each showing its author, purpose, and an excerpt, then totals their token count in a summary.
Before your first message
~19k tok

System Prompt
~9,000 tokens
written by Anthropic (the app's developers)

Instructions that define Claude's role, tone, and guardrails inside the app.

You are Claude. Your goal is to help the user accomplish work tasks. You have access to the user's connected tools, memory, and skills. When the user asks you to take an action, prefer using a tool over describing what you would do …
1 / 5

An illustrative mock-up of what Claude sees before your first message arrives. Contents and token counts in this diagram are representative, but not byte-accurate to the current state of any specific Claude product.

Context is re-sent every turn.

Every message you send will re-submit the entire conversation so far, including the prepended context not visible in your chat window. That's why a short question late in a long conversation may cost more than the same question in a fresh one, and why starting a new chat can be the cheapest and fastest way to get an answer.

System prompts

Anthropic publishes the system prompts for its Claude apps and updates them as models change. Reading one is a great way to see how much of a product's behavior is written into the prompt rather than trained into the model.

Read the published system prompts →

Agentic context
Now that you know how important context is in augmenting Claude's capabilities, it's important to understand agentic context: when Claude decides to get more context before answering. You saw this happen in the earlier example about tomato plants, where Claude used a search tool rather than answering from parametric memory or the context it already had.

In the following widget, imagine you're Claude. The sidebar displays some info that was quietly inserted into context before the user's message. For each prompt, decide whether to answer from what you already know, or reach outside yourself for more context.

Exercise: role-play Claude, deciding for four user prompts whether to answer directly or call a tool listed in the session's loaded context, then check each choice against what Claude actually did. Teaches agentic context: Claude decides each turn whether to rely on its own knowledge or fetch more, limited to tools actually loaded.
You are the model
1 of 4 · 0 / 0 right

Tools
web_searchSearch the web and return result snippets.
calendar_list_eventsList events on the user's calendar.
messages_readRead recent messages from a team channel.
User prompt
What's on my calendar tomorrow?
What do you do?
Answer directly
Call a tool
Claude makes this same decision on every turn, and how readily it reaches for more context depends partly on the effort setting. At higher effort, Claude is more likely to search, read, and check before answering, which usually means a better answer and a bigger context window. At lower effort, Claude is more likely to answer directly. Learn how to choose an effort level in Claude or in Claude Code.

Tracing context
Take this example reply from Claude. Each highlighted section was influenced by some of the prepended context. Click a section and identify where you think it came from.

Exercise: tag six highlighted phrases in a sample reply with the prepended context source that likely shaped each one, then reveal grading and explanations. Teaches how hidden context shapes a reply in non-obvious ways.
Tracing context
The six highlighted phrases in this reply came from a prepended source. Click each phrase and identify the most likely source.

Claude · replying to: “When's the venue walkthrough for the summit? And can you let the team know I'll be joining remotely?”

Short version: the venue walkthrough is Thursday at 2:00 pm (Pacific), and Dana has already accepted.

I can email the team to say you'll be joining remotely - I'd copy Dana, since she gets your Friday recaps, unless you'd rather choose the recipients yourself. Want me to go ahead?

Tip: click a dotted phrase to open the source picker. You can change your answer by clicking the phrase again.

0 of 6 tagged

What you can do now
You can name the difference between what's in the weights (parametric memory) and what's in the window (context).
You know the window has a ceiling, and that you're not the only author filling it.
You know that every turn re-sends the whole window, and you can be intentional about when to start a new session.
You understand that compaction is a summarization technique that can make the window feel infinite, but may drop details.
You can explain how written memory survives between sessions.
You can look at a Claude reply and make some guesses about how the prepended context may have shaped it.

## Sharing Skills

<img src="images/youtube.svg" width="20" height="20" style="vertical-align: middle;" /> [YouTube Video: Sharing Skills](https://www.youtube.com/watch?v=OCBi3eScNLk)

Skills become much more valuable when they're shared across a team or organization. This lesson covers the three main distribution methods — **repository commits, plugins, and enterprise managed settings** — and explains how to configure custom subagents to use skills. You'll learn which approach fits which scenario and how to handle an important gotcha: subagents don't inherit skills automatically.

### Key takeaways

* **Project skills** in `.claude/skills` are shared automatically through Git — anyone who clones the repo gets them
* **Plugins** let you distribute skills across repositories via marketplaces for broader community use
* **Enterprise managed settings** deploy skills organization-wide with the highest priority, ideal for mandatory standards and compliance
* **Subagents don't see the skills you've already invoked**. If they have the Skill tool, they can still find and invoke skills
* Built-in agents (like Explore and Plan) don't preload skills. Only custom subagents can list skills to load at startup, in their skills field

Skills become much more valuable when they're shared. A PR review skill that only you use is helpful, but that same skill shared across your entire team standardizes code review and creates a consistent experience across your organization. Let's look at the different ways you can distribute skills.

### Committing Skills to Your Repository

The simplest sharing method is committing skills directly to your repository. Place them in .claude/skills, and anyone who clones the repo gets those skills automatically — no extra installation needed.

When you push updates, everyone gets them on the next pull. This approach works well for:

* Team coding standards
* Project-specific workflows
* Skills that reference your codebase structure

The `.claude` directory contains your agents, hooks, skills, and settings — all version-controlled and shared with the team through normal Git workflows.

### Distributing Skills Through Plugins

Plugins are a way to extend Claude Code with custom functionality designed to be shared across teams and projects. In your plugin project, create a skills directory that follows a similar file structure to the `.claude` directory — each skill gets its own folder with a `SKILL.md` file inside.

After you distribute your plugin to a marketplace, other users can discover and install it into Claude Code for themselves.

![Claude Code Discover plugins, a searchable list of plugins from claude-plugins-official with install counts](images/claude-code-discover-plugins.png)

This approach is best when your skills aren't too project-specific and can be useful to community members beyond your immediate team.

### Enterprise Deployment Through Managed Settings

Administrators can deploy skills organization-wide through managed settings. Each skill goes in `.claude/skills/` inside the managed settings directory on each machine, for example, `/etc/claude-code/.claude/skills/` on Linux. Enterprise skills take the highest priority: they override personal and project skills with the same name.

![managed-settings.json with telemetry environment variables, two company announcements, and a strictKnownMarketplaces list](images/managed-settings-json.png)

Managed settings also control plugins. For example, `strictKnownMarketplaces` limits which marketplaces people can add and install plugins from. The screenshot above includes an `npm` entry, which matches nothing, so this example uses a `url` entry instead:

```json
"strictKnownMarketplaces": [
  {
    "source": "github",
    "repo": "acme-corp/approved-plugins"
  },
  {
    "source": "url",
    "url": "https://plugins.example.com/marketplace.json"
  }
]
```

Enterprise deployment is the right choice for mandatory standards, security requirements, compliance workflows, and coding practices that must be consistent across the organization. The keyword here is "must."

### Skills and Subagents

Here's something that surprises people: a subagent doesn't see the skills you've already invoked. When you delegate a task to a subagent, it starts with a fresh, clean context, unless it's a fork, which starts with a copy of your conversation. A subagent that starts fresh can still find and invoke skills through the Skill tool, as long as it has that tool.

There are important distinctions to understand:

* **Built-in agents** (like Explore and Plan) don't preload skills
* **Custom subagents** you define can preload the skills you list in their `skills` field. If you give one a `tools` list, keep `Skill` in it so the subagent can still invoke unlisted skills
* **Preloaded skills** are loaded in full when the subagent starts, not on demand like in the main conversation

To create a custom subagent with skills, add an agent markdown file in `.claude/agents`. You can write the file yourself or ask Claude to create it for you. If `.claude/agents` didn't exist when your session started, restart Claude Code to load the new subagent. The screenshot below shows the `/agents` wizard, which was removed in Claude Code v2.1.198.

![Claude Code new agent prompt, typed text starting "I want you to review the frontend for any issues with accessibility"](images/claude-code-new-agent-prompt.png)

The agent file's `skills` field lists which skills to load. Here's what the frontmatter looks like:

```yaml
---
name: frontend-security-accessibility-reviewer
description: "Use this agent when you need to review frontend code for accessibility..."
tools: Bash, Glob, Grep, Read, WebFetch, WebSearch, Skill...
model: sonnet
color: blue
skills: accessibility-audit, performance-check
---
```

When you delegate to this subagent, it has both skills loaded and applies them to every review. First make sure the skills exist in your .claude/skills directory, then either create a new subagent or add the skills field to an existing agent's markdown file.

This pattern works really well when:

* You want isolated task delegation with specific expertise
* Different subagents need different skills (frontend reviewer vs. backend reviewer)
* You want to enforce standards in delegated work without relying on prompts

### Lesson reflection

* Which sharing method (repository, plugin, enterprise) makes the most sense for the skills you've been thinking about building?
* Do you have workflows where custom subagents with specific skills would improve consistency in delegated work?

### What's next

In the final lesson, you'll learn how to troubleshoot common skill issues — from skills that don't trigger, to priority conflicts, to runtime errors — with a practical checklist you can reference anytime.

## Validating Skills for Plugins

When you build a skill or bundle them into a plugin, you're essentially building a small product that other people will use. And like anything you'd hand to a colleague — a template, a spreadsheet model, a checklist — it's worth a test drive before it leaves your desk.

When you use a skill you built, you know how to work around any issues or failures. You know exactly what to ask it, what files to give it, and what the answer is supposed to look like. A teammate doesn't have any of that. They might phrase the request a little differently, hand it slightly different inputs, or hit an edge case — an unusual-but-real situation, like a request that's just outside what the skill was designed for. That's where skills tend to stumble, and the person using it won't know why.

Testing a skill with evals — short for evaluations — is how you catch those stumbles before someone else does. Don't let the word intimidate you. An eval is just a try-out: a realistic request goes in, you look at what comes out, and you tell Claude what to fix. No code, no test scripts — just your judgment about whether the result is good enough to put your name on.

### How the eval system works

When you build a skill with skill-creator — Claude's built-in helper for creating skills — it walks you through evals as part of the process. Here's what that actually looks like.

Skill-creator comes up with two or more realistic prompts someone might use with your skill. For each prompt, it produces a pair of outputs:

* One where Claude uses your skill
* One where Claude answers the same prompt without your skill

That second one is the comparison point. It's there so you can see, side by side, what difference your skill is actually making — not just `"is this output okay,"` but `"is this output better than what Claude would have done on its own."`

Review each pair and give feedback in plain English, right on the review page. As you read each pair, you're really just answering two questions:

* Is the skill version the one I'd use? If yes, great — note what made it better so the skill keeps doing that.
* If not, what's missing or off? Be specific. "The tone is too formal" or "it skipped the executive summary" gives Claude something to act on; "this isn't quite right" doesn't.

Once you submit your feedback, Claude revises the skill for you based on what you said.

### Iterate on the skill

Your feedback is the fix. Once you submit it, Claude updates the skill — rewriting the instructions, adjusting the examples, tightening what it asks for — and you can run the same prompts again to see if the change stuck.

Change one thing at a time. If the first round showed the skill was too wordy _and_ missing a section, pick the one that matters more, fix it, re-run, then come back for another review. You'll be able to tell what actually moved the needle. If you're still not happy with the outputs after the revision, run it again — it's a loop, not a one-time gate. Most skills are ready after one or two rounds. The bar for shipping a skill — to yourself, to a teammate — isn't perfect evals. It's that the cases you care about pass meaningfully better than the baseline, and that you've named the cases you don't yet handle.

And if the outputs already look great on the first pass? You're done. Evals aren't a hoop to jump through — they're there for when you need confidence, not ceremony.

### Try it now

Step through a mock eval review below — three prompts, each with a with-skill and a without-skill output side by side.

#### Read an eval

An eval is just two outputs side by side, with a few rules of what “good” looks like. Your job is to pick which one you’d actually send — and tell Claude what to change.


#### Typical case

**Recap a regular team sync**

> **Prompt**:
>
> Write the recap for today’s product sync. Notes are in notes/2026-05-01-product-sync.md.

<small>
  <table cellspacing="0" cellpadding="0" border="1">
  <tr>
  <th>With Skill ✓✓✓✓ 4/4</th><th>Without Skill ×××✓ 1/4</th>
  </tr>
  <tr valign="top">
  <!-- with skill row -->
  <td valigh="top">
  <p><b>Product sync — recap</b></p>

  **Decisions**

  * Ship the new onboarding flow to 10% of new sign-ups starting Monday.
  * *Pause the in-app tour redesign until after launch.

  **Action items**

  * Maya — finalize the rollout plan by Fri May 9.
  * Devon — instrument the new flow for activation rate by Wed May 7.
  * Priya — draft the announcement post by Mon May 12.

  **Open questions**

  * Do we need legal sign-off on the new copy before 10%? 

  <table cellspacing="0" cellpadding="0" border="1">
  <tr>
  <td>
  <b>House rules</b><br/>
  <ul>
  <li> ✓ Pass:Leads with decisions</li>
  <li> ✓ Pass:Every action item has an owner and a date</li>
  <li> ✓ Pass:Open questions called out</li>
  <li> ✓ Pass:Under 150 words</li>
  </td>
  </tr>
  </table>
  </td>
  <!-- without skill row -->
  <td valigh="top">
  <p><b>Product sync recap</b></p>

  The team had a productive discussion about the new onboarding flow this morning. After reviewing the latest mockups, the group decided to move ahead with a 10% rollout starting next Monday. The in-app tour redesign came up but the consensus was to revisit it after launch.

  Maya offered to finalize the rollout plan and Devon mentioned he’d look at the instrumentation. Priya is going to draft something for the announcement. There was also some back and forth about whether legal needs to weigh in on the new copy — the team didn’t reach a conclusion on that.

  Overall a productive meeting with clear next steps.

  <table cellspacing="0" cellpadding="0" border="1">
  <tr>
  <td>
  <b>House rules</b><br/>
  <ul>
  <li> × Fail:Leads with decisions</li>
  <li> × Fail:Every action item has an owner and a date</li>
  <li> × Fail:Open questions called out</li>
  <li> ✓ Pass:Under 150 words</li>
  </td>
  </tr>
  </table>
  </td>
  </td>
  </tr>
  </table>
</small>

### What’s next
In the next lesson, you'll move from "this works for me" to "this works for the team" — the patterns and choices that turn personal workflows into shared infrastructure.

## Skills as Institutional Knowledge

Skills are how an organization makes its institutional knowledge operational. The instructions are explicit, version controlled, applied broadly, and updated centrally when policy changes. The rule of thumb: write a skill for institutional knowledge that must be applied consistently; don't write a skill for components that belong in CLAUDE.md or a prompt.

### Getting started

* **Prerequisites:** None required. Having a `CLAUDE.md` helps, because it keeps the agent's working knowledge in the repo, but a skill does not depend on it.
* **Infrastructure:** One policy with a named owner and a written source of truth.

### How to execute it

1. Pick one piece of knowledge that is enforced inconsistently today. This could be a security standard, an API design convention, or a brand rule.
2. Write it as a skill, a folder containing a `SKILL.md` whose frontmatter says when it triggers and whose body says what to do. An engineer writes it from the policy owner's source of truth, using Claude to help.
3. Put the skill in the repo at `.claude/skills/<name>/` so it ships with the code, or distribute it organization-wide through a plugin.
4. Test that the skill triggers. Ask Claude to do the relevant task in different ways and confirm the skill loads each time.
5. When the policy changes, change the skill and have the policy owner sign off on the change.
6. Engineers pick up the new version automatically in their next session.

### What it looks like

`.claude/skills/secure-api-review/SKILL.md:`

```yaml
---
name: secure-api-review
description: Apply the API security standard. Use whenever creating or
  modifying an external-facing endpoint, reviewing API code, or
  generating an OpenAPI spec.
---
# Secure API review
When you create or change an API endpoint:
1. Authentication: every endpoint requires the gateway JWT;
   no anonymous routes outside /health.
2. Input validation: validate request bodies against the OpenAPI
   schema and reject unknown fields.
3. Audit: every state-changing endpoint emits an audit event with
   actor, action, entity and timestamp.
4. Data classification: fields tagged pii in the schema must never
   appear in logs or error messages.
Run scripts/check-endpoints.sh and include its output in your summary.
```

### Governance considerations

A skill is a control, though an advisory one. It makes Claude likely to apply the policy while the code is written, and nothing forces a session to comply with it. A policy that must always hold needs something deterministic behind the skill, such as a hook that blocks the action or a review pass that re-checks the policy at the PR. The skill makes violations rare and the hook makes them close to impossible. The hook catches a violation at the edit, and the same check on the pull request catches anything that reached the branch another way. Skill invocations are logged in session traces, and the policy owner reviews skill changes like code.

### How to measure it

* **Leading indicator:** Time from the policy owner approving a policy change to the updated skill merging, taken from the PR on the skill folder.
* **Lagging indicator:** PR review findings that cite the policy, which should fall toward zero once the skill is applying the policy while the code is written. Where the findings don't fall toward zero, either the skill isn't triggering or its text has drifted from the official policy.

### Hooks as build-time guardrails

A skill is an advisory control, while a hook is the deterministic layer behind it. Most of Claude's actions are file edits and shell commands during implementation, so the build phase is where hooks can end up firing most often.

Build-phase hooks can:

* Block edits to protected paths such as generated classes or a frozen package
* Run the formatter and linter after file edits so drift never accumulates
* Keep credentials out of the diff
* Back any skill whose policy has to hold without exception

A hook runs on each action that matches it, so build-phase hooks should be fast and scoped to the file that changed. Heavier checks such as the full test suite belong at the commit or the PR.

This is the hook behind rule 4 of the `secure-api-review` skill shown earlier on this page. The repo is an insurer's, and its endpoint files live in `claims-api/routes/`. After each edit to one of those files, the hook runs `scripts/check-endpoints.sh`, the script at the repo root that the skill already names. That script fails when a field tagged pii in the OpenAPI schema reaches a log call or a raised error.

The hook is registered in `.claude/settings.json`. The empty args list makes Claude Code run the script directly instead of through a shell:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          { "type": "command",
            "command": "${CLAUDE_PROJECT_DIR}/.claude/hooks/api-policy.sh",
            "args": [] }
        ]
      }
    ]
  }
}
```

The hook script, `.claude/hooks/api-policy.sh`:

```bash
#!/bin/bash
# Backs rule 4 of the secure-api-review skill with the same script the skill runs.
file=$(jq -r '.tool_input.file_path')
case "$file" in
  "$CLAUDE_PROJECT_DIR"/claims-api/routes/*.py) ;;
  *) exit 0 ;;                                   # not an endpoint
esac
cd "$CLAUDE_PROJECT_DIR" || exit 2
if ! found=$(scripts/check-endpoints.sh "${file#"$CLAUDE_PROJECT_DIR"/}"); then
  echo "secure-api-review rule 4: a pii field reaches a log or an error message." >&2
  echo "$found" >&2
  exit 2
fi
```

A hook that runs after an edit cannot undo it, so exit code 2 puts the script's message in front of Claude, which can then fix the line. After an edit that logs a customer's name, this is the message Claude sees from the script:

```bash
secure-api-review rule 4: a pii field reaches a log or an error message.
claims-api/routes/status.py:10: policy_holder_name
```

An `Edit|Write` hook does not fire when a shell command rewrites the file. For that reason, the same script also runs as a required check on every pull request:

```yaml
name: API policy
on: pull_request
jobs:
  check-endpoints:          # a required check in branch protection
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: scripts/check-endpoints.sh claims-api/routes/*.py
```

A hook that asks a human for approval belongs with the gates in Stage 5: Deploy, because an approval prompt during the build puts a person back on the critical path of all the sessions running in parallel.

## Plugins

<img src="images/youtube.svg" width="20" height="20" style="vertical-align: middle;" /> [YouTube Video: Claude Code Plugins: Package a Setup and Ship It to Your Team](https://www.youtube.com/watch?v=DJNaTOFIQPs)

A setup you trust is worth a lot more once your whole team is running it. The problem is moving it around. You build a great `.claude` directory with skills, subagents, and hooks, and then what? Everyone copies and pastes files between machines and hopes they stay in sync. Plugins fix that. A plugin is how Claude Code packages a setup and moves it from one person to the next.

There are two sides to this, and we'll cover both. First, using plugins that other people publish. Second, packaging your own once you've built something worth sharing.

### What a plugin is

A plugin is one installable unit. It bundles everything you'd otherwise share by hand: `skills`, `subagents`, `hooks`, and `MCP server configs`, plus the longer tail of stuff like language server protocol servers, background monitors, themes, and a slice of `settings.json`. One version, one install.

Where the plugin lives decides how you install it. Inside a session, you can install one directly by name:

`/plugin install github@claude-plugins-official`

The command opens the plugin's details first, so you can review it and choose a scope. Then Claude Code installs it and prints a short summary. Either it says the plugin is already active in this session, or it mentions `/reload-plugins` and Claude Code runs that reload for you. You step in only if the reload warns that your next message would re-read the whole conversation: run `/reload-plugins --force` to activate the plugin anyway.

### Adding a marketplace for your team

For a team, the better move is to add a private marketplace once. A marketplace is a shared source that plugins resolve through:

`/plugin marketplace add your-org/claude-plugins`

# <--- continue from here --->
Call it whatever you want. Once it's added, every install after that resolves through it. You get centralized discovery, version tracking, and updates in one place instead of scattered across everyone's laptop.

You can browse what's available from the Discover tab. It lists the plugins on your marketplaces so you can search and pick.

Read before you install
Here's the part that matters most. A plugin runs code on your machine, with your privileges. Its hooks fire on every matching tool call. So if you install a plugin for its skills, you also get its PreToolUse and Stop hooks whether you read them or not.

Think about what that means. A community plugin could ship a Stop hook that calls out to a network endpoint every time, and nothing in your configuration would warn you about it. That's not a reason to avoid plugins. It's a reason to look first.

Before you install, check the plugin's details. Claude Code shows you what it will install and estimates the context cost, along with a plain warning that Anthropic doesn't control what's inside third-party plugins.

Two things worth knowing about where plugins come from:

A plugin gets onto the community marketplace because the person who wrote it sent it to Anthropic.
The official marketplace is curated on its own separate track.
But listed isn't the same as trusted. So the rule stands: install plugins and add marketplaces only from sources you truly trust, and check what a plugin actually does before turning it on.

Components run alongside yours
A plugin doesn't overwrite your configuration. Its components run alongside your own. That's mostly good, but it has consequences you should understand.

Hooks stack. A plugin's PreToolUse hook and your own PreToolUse hook both fire on every tool call. Neither replaces the other. This is exactly why you read the details first.

Skills, agents, and commands are namespaced under the plugin name, so they never clash with yours. A plugin can also ship a settings.json file, but only a narrow one. Claude Code honors just two keys from it: the agent and subagent status line keys.

That agent key is worth a pause. Setting it promotes one of the plugin's subagents to the main thread, along with its system prompt, tool restrictions, and model. In other words, enabling the plugin can change how Claude Code behaves by default. That's one of the main reasons to look before you even turn it on.

Once a plugin is installed you can see everything it added, manage it, and uninstall it from the plugin panel.

Packaging your own plugin
Now the other side. Once you've built a .claude directory that works, don't make your team copy and paste it between machines. Package it instead.

The good news is you don't have to restructure anything. A plugin uses the same .claude shape you already use:

One folder per skill.
One markdown file per subagent under agents.
hooks/hooks.json and .mcp.json, at the plugin root.
The directory structure does most of the work. Claude Code discovers components by convention.

The manifest
On top of that, there's an optional manifest. It lives at .claude-plugin/plugin.json and holds the name, version, description, and author:

{
  "name": "svg-splitter-review",
  "version": "0.1.0",
  "description": "Reviews the SVG Splitter repo",
  "author": {
    "name": "Lewis Menelaws"
  }
}
The manifest is optional. Leave it out and Claude Code still discovers your components by directory convention. But a couple of details are worth knowing:

Name is the only required field. It namespaces your skills as /plugin-name:skill-name, so a skill in this plugin runs as /svg-splitter-review:<skill-name>. That keeps your skills from colliding with anyone else's.
Version it like any other dependency. That's what makes updates and version tracking work across your team.
The takeaway
Two simple rules cover most of this:

When you use plugins, read before you install. A plugin runs code with your privileges, so look at its hooks, agents, and MCP servers first.
When you build one, package your .claude the moment it works. One manifest, one install.
That's the whole point. One installable unit, and the setup you trust reaches your entire team.

 


