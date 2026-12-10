# MSO Foundations

## Introduction

<span style="font-size: 1.25em;">_Before you write a line of code against Claude, it helps to know what the words mean._</span>

This module introduces the model fundamentals and the technical foundations that the rest of the Developer course assumes you already have.

## How LLMs behave: tokens, context, sampling, non-determinism

<link rel="stylesheet" href="./tabs.css">

<div class="jb-tabs-container">
<input type="radio" class="jb-r1" name="jb-tab-group-1" id="g1-tab1" checked>
<input type="radio" class="jb-r2" name="jb-tab-group-1" id="g1-tab2">
<input type="radio" class="jb-r3" name="jb-tab-group-1" id="g1-tab3">
<input type="radio" class="jb-r4" name="jb-tab-group-1" id="g1-tab4">

<div class="jb-tabs-header">
<label class="jb-tab-label jb-l1" for="g1-tab1">Tokens</label>
<label class="jb-tab-label jb-l2" for="g1-tab2">Context Window</label>
<label class="jb-tab-label jb-l3" for="g1-tab3">Sampling</label>
<label class="jb-tab-label jb-l4" for="g1-tab4">Non-determinism</label>
</div>

<div class="jb-tab-content">

<div class="jb-tab-panel jb-p1" id="g1-content1">
<p><strong>Tokens: the unit of input, output, and cost</strong><br/><p>Claude does not read characters or words directly. It reads tokens, and the characters-per-token average depends on the tokenizer of the model at hand and differs between model generations. Treat any chars-per-token rule of thumb as model-dependent and confirm current tokenizer behavior at build time. Everything the model processes is counted in tokens: your prompt, the conversation history, tool definitions, tool results, and the response the model generates. Tokens are the unit of both pricing and budget, so when you estimate what a feature costs or whether an input fits, you are counting tokens, not words. A useful habit is to think in tokens, since that is the unit the API bills in and the context window measures.</p>
</div>

<div class="jb-tab-panel jb-p2" id="g1-content2">
<p><strong>The context window: a fixed budget</strong><br/><p>The context window is the total number of tokens the model can take in for a single request. It holds everything at once: the system prompt, the full conversation so far, any documents you inject, every tool result, and the model output. It is a fixed budget with two distinct edge behaviors. A request whose input is already larger than the window is rejected with a validation error before generation begins. A request that fits on input can still reach the ceiling during generation. Current models then stop and return the output generated so far with a <code>model_context_window_exceeded</code> stop reason rather than raising an error. Either way, keeping a long session running requires the application to trim or summarize history before each call. In development, the window rarely fills because test inputs are short. In production, on the other hand, longer inputs and more turns fill the window faster. This is the failure Module 2 explores in detail.</p>
</div>

<div class="jb-tab-panel jb-p3" id="g1-content3">
<p><strong>Sampling: why the same prompt can give different answers</strong><br/><p>A language model does not pick one fixed next token. At each step it produces a probability distribution over possible next tokens and then samples from it. Settings, such as <code>temperature</code>, shape that distribution: <b>a lower temperature concentrates probability on the most likely tokens and makes output more repeatable, while a higher temperature spreads it out and makes output more varied</b>. Because the choice is sampled rather than fixed, the same prompt run twice can return different wording even when both answers are correct. This is a property of how the model generates. Note that <b>sampling controls are model-dependent</b>: the newest Claude models do not accept non-default sampling parameters. Setting <code>temperature</code>, <code>top_p</code>, or <code>top_k</code> returns a 400 error, and behavior on those models is steered through prompting instead. Even where <code>temperature</code> is accepted, <code>temperature=0</code> makes outputs more repeatable but <i>does not guarantee identical outputs</i> across calls. Confirm current parameter support in the API reference at build time.</p>
</div>

<div class="jb-tab-panel jb-p4" id="g1-content4">
<p><strong>Non-determinism: what it means for testing and evals</strong><br/><p>Non-determinism is the primary consequence of sampling: identical inputs do not guarantee identical outputs. That changes how you test a Claude feature. A test that asserts the exact text of a response will be inconsistent, because the model can express the same correct answer many ways. Instead, assert on the property that must hold: a required field is present, a value is in range, the structure parses. When you need to judge meaning rather than structure, use an eval with a model-graded judge. This is why the course treats evals as the standard for knowing a feature is correct, and why Module 3 builds that capability.</p>
</div>

</div>
</div>

#### Sampling Parameters and what they decide

|Parameter|Value Range|Default Value|How used|
|:--|:--|:--|:--|
|`temperature`|0.0 to 1.0. Near 0.0: focused and predictable. Near 1.0: more varied.|1.0| Controls randomness of generated content. Use low values for analysis or classification, such as tagging bank complaints, and high values for drafting campaign ideas.|
|`top_p`|0 to 1. Low: only the most likely tokens. High: more of the less likely ones.|0.99|Called "nucleus sampling". Keeps the smallest set of top tokens whose combined probability reaches `top_p`, then picks from that set. For advanced use.
|`top_k`|Whole number, 0 or higher. No documented maximum. Small: few choices. Large: many choices.|Not mentioned|Picks only from the K most likely tokens, which removes very unlikely ones. For advanced use.|

**Illustrative Example**

A model completing `"The loan application is..."` might see: `approved 0.60`, `declined 0.25`, `pending 0.12`, `purple 0.03` as the next possible options.

* `top_k = 2` keeps "approved" and "declined" (the top 2 only).
* `top_p = 0.90` keeps "approved", "declined" and "pending", because the sum of probabilities of first 3 ~= 0.90 (or closest to 0.90).
* A low temperature makes "approved" even more likely to be chosen.

> [!Note]
> As noted above, you can no longer tune these three settings on current Claude models. They work only on older models such as Claude Opus 4.6 and Sonnet 4.6. Newer ones, including Opus 5.5, Sonnet 5.5 and Haiku 5.5, reject non-default values with a "400 error", meaning the request is refused as invalid. If your design relies on temperature 0 for consistent BFSI outputs, change it.

### Code Examples

#### How it used to work?

In older API versions, the code would be something like this:

```python
# Old pattern: works on Opus 4.6 / Sonnet 4.6 / Haiku 4.5 and earlier,
# and only under API version 2023-06-01.
client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=1024,
    temperature=0.0,   # research
    messages=[{"role": "user", "content": "Summarize this RBI circular."}],
)
```

#### How to do it now?

Omit the parameters and put the intent in the prompt.

**Research (what you used `temperature=0` for)**

Temperature 0 never made answers correct. It only made them more repeatable, and even then results are not fully deterministic at 0.0. Accuracy comes from grounding, so: 

- Tell the model to answer only from the supplied source text and to say `"I do not know"` when the source is silent.
- Require a fixed output format, such as a JSON schema or a template with named fields, so variation in wording does not matter.
- Ask for the supporting excerpt next to each claim, so you can check it.
- Raise `output_config.effort` (low, medium, high, xhigh, max) for harder analysis, as the API reference describes.
- If you need identical results on reruns, store the first response and reuse it. Do not rely on rerunning the model.

**Idea generation (what you used temperature near 1.0 for)**

Since sampling is now fixed at the default, create variety through the request itself:

- Ask for a set of ideas, for example 15, and require each to differ in a stated way (customer segment, channel, price point).
- Tell the model to discard obvious ideas first, then list the rest.
Run several calls in parallel, each with a different angle, and merge the results.

Illustrative example, with an invented scenario:

```python
ANGLES: tuple[str, ...] = (
    "first-time borrowers in tier-3 cities",
    "gig workers with irregular monthly income",
    "senior citizens holding fixed deposits of Rs 5 lakh to Rs 20 lakh",
)

def build_idea_prompt(angle: str) -> str:
    """Builds a prompt that pushes for variety on one angle.

    Why: temperature can no longer be raised, so diversity has to come
    from the instructions and from running several distinct angles.
    """
    return (
        f"Propose 8 distinct product ideas for a regulated Indian lender "
        f"targeting {angle}. Each idea must differ from the others in "
        f"channel, pricing model and risk profile. Skip the first three "
        f"ideas that come to mind. Flag any idea that needs RBI review."
    )
```

Call the API once per angle with a plain request (no sampling fields), then deduplicate the combined list in code or with one more call.

One assumption to revisit. If your research outputs differ across runs mainly in wording, that is cosmetic. If they differ in facts, `temperature 0` would not have fixed that either. Fix it with source grounding and a schema.



## Model options and reasoning modes

<div class="jb-tabs-container">
<input type="radio" class="jb-r1" name="jb-tab-group-2" id="g2-tab1" checked>
<input type="radio" class="jb-r2" name="jb-tab-group-2" id="g2-tab2">
<input type="radio" class="jb-r3" name="jb-tab-group-2" id="g2-tab3">

<div class="jb-tabs-header">
<label class="jb-tab-label jb-l1" for="g2-tab1">The Model Family</label>
<label class="jb-tab-label jb-l2" for="g2-tab2">Reasoning Modes</label>
<label class="jb-tab-label jb-l3" for="g2-tab3">How they work together</label>
</div>

<div class="jb-tab-content">

<div class="jb-tab-panel jb-p1" id="g2-content1">
<p><strong>The Claude Model Family</strong><br/><p>Claude is a family of models that currently spans four tiers: <b>Fable, Opus, Sonnet, and Haiku</b>. Each model represents a different tradeoff across cost, latency, and capability. <strong><i>Sonnet</i> is the balanced default for most production workloads. <i>Haiku</i> is built for speed and cost efficiency on tasks that fit its capability envelope. <i>Opus</i> handles demanding work above the Sonnet envelope, and <i>Fable</i> is the most capable tier</strong>, built for the most demanding reasoning, coding, and agentic work where maximum intelligence is the priority. The practical default is to start with Sonnet, move up a tier only when an eval shows the current tier missing your quality bar, and move down to Haiku only when an eval shows the quality drop is acceptable for the task. Confirm the current model lineup and identifiers against platform.claude.com/docs at build time, since the Claude family is evolving.</p>
</div>

<div class="jb-tab-panel jb-p2" id="g2-content2">
<p><strong>Reasoning modes are a separate setting from model choice</strong><br/><p>Choosing which model to run is one decision. Whether the model reasons before answering is a separate decision you make per call. <b>On current models the reasoning mode is adaptive thinking:</b> the model decides when and how much to think, and you tune depth with an effort setting rather than a fixed token budget (<b>the older <code>budget_tokens</code> control is deprecated and, on the newest model generations, returns a 400 error</b>). Thinking content is omitted from responses by default on the newest models. Request summarized display when you need to show it. Reasoning earns its cost on hard, multi-step problems and is wasted on lookups and classification. The key point for this module is that the two levers compose: model choice picks the family member, while the reasoning mode is configured per request. Per-model defaults differ (some of the newest models think adaptively by default or always), so confirm the current thinking defaults for your model at build time.</p>
</div>

<div class="jb-tab-panel jb-p3" id="g2-content3">
<p><strong>How they work together</strong><br/><p>Because model choice and reasoning mode are independent, each can be set separately. A capable model with reasoning off is fast and direct, while a smaller model with reasoning on spends more tokens to think. The most demanding tasks pair a capable model with a higher effort setting. Module 2 teaches the mechanics of enabling reasoning and handling the thinking blocks it returns. The decision of which model to run, weighed against cost, latency, and quality, is taken up in Module 4.</p>
</div>

</div>
</div>

## Prompting modes: zero-shot, one-shot, multi-shot

<div class="jb-tabs-container">
<input type="radio" class="jb-r1" name="jb-tab-group-3" id="g3-tab1" checked>
<input type="radio" class="jb-r2" name="jb-tab-group-3" id="g3-tab2">
<input type="radio" class="jb-r3" name="jb-tab-group-3" id="g3-tab3">

<div class="jb-tabs-header">
<label class="jb-tab-label jb-l1" for="g3-tab1">The Three Modes</label>
<label class="jb-tab-label jb-l2" for="g3-tab2">Cost &amp; Quality Tradeoff</label>
<label class="jb-tab-label jb-l3" for="g3-tab3">Mode &amp; Model Choice</label>
</div>

<div class="jb-tab-content">

<div class="jb-tab-panel jb-p1" id="g3-content1">
<p><strong>The Three Modes</strong><br/><p>Separate from how you word a prompt is how many worked examples you give the model inside it. <strong>Zero-shot</strong> gives the instruction and no examples: you describe the task and ask for the result. <strong>One-shot</strong> adds one example of the input paired with the desired output. <strong>Multi-shot</strong>, also called few-shot, includes several such examples. The examples are not training data; they sit in the prompt and show the model the exact shape of the answer you want, which a description alone often fails to pin down.</p>
</div>

<div class="jb-tab-panel jb-p2" id="g3-content2">
<p><strong>The Cost &amp; Quality Trade-off</strong><br/><p>Each example you add costs tokens on every call and consumes context budget, so the choice trades quality against cost. Reach for zero-shot when the task is simple and the output shape is obvious. Move to one-shot or multi-shot when the output has a specific structure, casing, or edge case that a description keeps missing. Often one or two correct examples usually fix the issue faster than another paragraph of instructions. The general discipline, which Module 2 reinforces, is to add the smallest amount of prompt that produces a reliable result.</p>
</div>

<div class="jb-tab-panel jb-p3" id="g3-content3">
<p><strong>Mode choice interacts with model choice</strong><br/><p>Prompting mode and model choice are related levers. A more capable model often succeeds zero-shot on a task where a smaller model needs a few examples to match the structure, so adding examples can let a cheaper model do the job. The two decisions are worth making together: try the simplest model and the fewest examples that meet your eval, and add capability or examples only where the eval says you need them.</p>
</div>

</div>
</div>

## The technical substrate: SDKs, REST, streaming, async

<div class="jb-tabs-container">
<input type="radio" class="jb-r1" name="jb-tab-group-4" id="g4-tab1" checked>
<input type="radio" class="jb-r2" name="jb-tab-group-4" id="g4-tab2">
<input type="radio" class="jb-r3" name="jb-tab-group-4" id="g4-tab3">

<div class="jb-tabs-header">
<label class="jb-tab-label jb-l1" for="g4-tab1">SDK vs REST</label>
<label class="jb-tab-label jb-l2" for="g4-tab2">Sync, Streaming &amp; Real-time</label>
<label class="jb-tab-label jb-l3" for="g4-tab3">Async for high-volume work</label>
</div>

<div class="jb-tab-content">

<div class="jb-tab-panel jb-p1" id="g4-content1">
<p><strong>How a developer reaches Claude: SDK versus raw REST</strong><br/><p>At its core, Claude is reached over an HTTP REST API: your code sends a request to an endpoint with your API key and a JSON body, and reads a JSON response back. You can call that endpoint directly with any HTTP client. More commonly you use an official SDK, available for Python and TypeScript among others, which is a thin convenience layer over the same REST API. It handles authentication, request construction, retries, and response parsing so you write less boilerplate. The SDK and raw REST reach the same API and the same model. The SDK saves you from assembling requests by hand. Module 2 builds against the SDK and the Messages API, which sits on this same foundation.</p>
</div>

<div class="jb-tab-panel jb-p2" id="g4-content2">
<p><strong>Synchronous, streaming, and real-time responses</strong><br/><p>A <strong>synchronous</strong> request is the simplest pattern: you send the request and wait for the complete response to come back in one piece, then act on it. That is fine for short responses and backend jobs where no one is waiting. When a response is long or a user is watching, <strong>streaming</strong> sends the response in pieces as the model generates it. Output appears immediately rather than after a blank-screen wait, and your code reassembles the pieces into the final message. Claude exposes streaming over the same HTTP connection using server-sent events. Module 2 teaches how to consume a stream safely and recover when it is interrupted.</p>
</div>

<div class="jb-tab-panel jb-p3" id="g4-content3">
<p><strong>Asynchronous patterns for high-volume work</strong><br/><p>Two patterns address high-volume work, and they solve different problems.</p>
<p>The Python SDK exposes an async client (AsyncAnthropic) that uses non-blocking async/await to make API calls without tying up your application thread. In the TypeScript SDK the standard Anthropic client is Promise-based, so you await calls directly. There is no separate async client class. Either way the request still returns in real time, but your application can handle other work while it waits. This is the right pattern when you need concurrency without blocking.</p>
<p>The Message Batches API is a separate pattern for bulk offline workloads. You submit a large set of requests in one call, receive an identifier, and poll for completion. Batch jobs can take up to 24 hours to complete and run at a lower per-token cost in exchange for that latency. This suits offline pipelines, evaluation runs, and bulk jobs where no user is waiting on each result and cost matters more than turnaround time.</p>
</div>

</div>
</div>