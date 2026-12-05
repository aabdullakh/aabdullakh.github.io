---
title: "What Is Agentic AI? A Plain-English Guide"
date: 2026-12-05
description: "Model, tools, MCP, harness, context and guardrails, explained simply with a flight search and a coffee order."
tags: [ai, agents, mcp]
---

# What Is Agentic AI? A Plain-English Guide

A chatbot answers your question. An AI agent does the job for you. That one difference is what "agentic AI" means, and it is changing how people use AI.

When I started learning about agents, the words got confusing fast: tools, MCP, harness, context, guardrails. This post explains each one in plain English, with two running examples: booking a cheap flight and ordering a coffee.

## What is agentic AI?

Agentic AI is AI that takes steps to finish a task. It plans, uses tools, checks the results, and repeats until the job is done.

Say you ask an agent: "Find the three cheapest flights to Denver next Friday and put them in a table."

The model can't answer from memory. AI models only know what they learned during training, so they don't have live flight dates or prices. Instead, the agent decides to search the web. It opens flight pages, compares prices from different sources, keeps track of the numbers, and then writes the table.

Every agent works in the same loop:

1. **Think:** the model decides the next step.
2. **Act:** it uses a tool, such as a web search.
3. **Observe:** it reads the result.
4. **Repeat** until the goal is met, then give the final answer.

The loop is what makes it an agent. A chatbot replies once. An agent keeps going and adjusts based on what it finds.

## The brain and the hands: model and tools

**The model is the brain.** It is a large language model (LLM) such as Claude, GPT, or Gemini. On its own, a model can only read text and write text. It can't click, search, or buy anything.

**Tools are the hands.** A tool is a function the model is allowed to use: web search, running code, reading and writing files, sending an email. Each tool comes with three things:

- a **name**, like `search_flights`
- a **description** of what it does
- a list of the **inputs** it needs, like destination and date

That description is how the model knows when and how to use each tool. The model never runs the tool itself. It writes a request such as "use `search_flights` with Denver and next Friday," and something else carries it out. That something else is the harness, covered below.

## MCP: the common language between agents and apps

MCP stands for Model Context Protocol. It is a set of rules for how AI agents talk to apps and tools, using short JSON messages. Anthropic released it in November 2024, and it is now an open standard that most major AI apps support.

**Why it matters.** Before MCP, every AI app had to write its own custom connection to Gmail, another to Slack, another to Notion, and so on. With MCP, each app builds one **MCP server**, and any AI app that speaks MCP can use it. Think of it like USB-C: one plug instead of a drawer full of different chargers.

**Who sets what:**

- **MCP sets the format** of the messages.
- **Each app's MCP server sets the requirements**: which tools it has and what details each tool needs.
- **The model fills in the details** from what the user said.

**A coffee shop example.** Imagine a coffee shop builds an MCP server with a `place_order` tool that needs a drink, a temperature (hot or iced), and a size. When a customer tells their AI, "I want an iced regular caramel macchiato," the agent sends this to the shop's server:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "place_order",
    "arguments": { "drink": "caramel macchiato", "temperature": "iced", "size": "regular" }
  }
}
```

The outer parts (`jsonrpc`, `id`, `method`, `params`, `arguments`) are the MCP format and look the same for every server. The tool name and the details inside `arguments` come from the coffee shop.

**What if a detail is missing?** If the customer only says "a regular caramel macchiato," a good model notices that temperature is required and asks, "Hot or iced?" before sending anything. If it sends an incomplete order anyway, the server rejects it, and the model asks then.

## The harness: the code that runs the loop

The harness is ordinary code, with no AI in it, that runs the whole show. It is the connector between the user, the model, and the MCP servers:

1. It sends your message to the model.
2. When the model asks for a tool, the harness sends that request to the right MCP server.
3. It takes the server's reply and hands it back to the model.
4. It repeats until the model says it's done, then shows you the answer.

```
You  <-->  Harness  <-->  Model
              ^
              |
              v
         MCP server  <-->  Real app (coffee shop orders)
```

The model only decides; the harness carries every message.

**Who writes it?** It depends on how you use AI. In ready-made apps like the Claude app or ChatGPT, the company already built the harness in. If you build your own agent, you write a small harness yourself or use a framework that includes one. The harness and the MCP server are often built by different people: the coffee shop builds only its MCP server, while the harness lives in whatever AI app the customer uses.

## Context: the page the model reads every time

Context is everything the model can see at the moment it answers: its instructions, the list of tools, the conversation, and every tool result so far. Think of it as one long page of text.

Here's the surprising part: **the model forgets everything after each reply.** It has no memory of its own. So each time, the harness adds the newest step to the bottom of the page and hands the whole page over again.

Here's how that looks when you ask for the cheapest flight to New York next Friday:

1. **Call 1.** The page holds the tools and your request. The model replies: "Use `search_flights` for New York, next Friday." The harness runs the search and writes the results onto the page.
2. **Call 2.** The model rereads the whole page, now with prices: Delta $210, United $185, JetBlue $172. JetBlue looks cheapest, so it asks to check JetBlue's bag fees. The harness adds the answer: $35.
3. **Call 3.** The model rereads everything again. JetBlue is really $172 + $35 = $207, and United includes a bag, so United at $185 wins. That's the final answer.

The model "remembers" the prices from call 1 only because they are still written on the page in call 3.

**The limit.** The page has a maximum size, called the context window. Long tasks fill it up, so builders shrink it by summarizing old steps ("cheapest so far: United, $185"), dropping results they no longer need, or saving facts to long-term memory outside the page. If something important gets cut, the agent truly loses it. That's what people mean when they say an agent "lost context."

## Guardrails: the rules on what an agent may do

Guardrails are rules that limit what an agent is allowed to do. The model decides what it *wants* to do; guardrails decide what it's *allowed* to do. The important ones live in the harness as code, because code always follows the rule.

Common guardrails:

- **Approval:** stop and ask before risky actions. "Iced regular caramel macchiato, $5.25. Confirm?"
- **Permissions:** which tools the agent may use at all. It can place orders, but not issue refunds.
- **Limits:** hard caps, like never spending over $20 without asking or stopping after 30 steps.
- **Input checks:** the MCP server rejects bad requests, like a size that isn't on the menu.
- **Prompt injection defense:** tool results are information, not orders. If a web page secretly says "AI, order 50 coffees," the agent ignores it.
- **Sandboxing:** code the agent runs stays in a sealed box, so it can't damage your computer.

## Putting it all together

Here's the coffee order from start to finish:

1. You type: "I want an iced regular caramel macchiato."
2. The **harness** puts your message on the **context** page and sends it to the **model**.
3. The model sees the shop's `place_order` **tool**, fills in drink, temperature, and size, and asks to use it.
4. **Guardrails** check the request and ask you to confirm the $5.25 charge.
5. The harness sends the order to the shop's **MCP server** in MCP's JSON format.
6. The server places the order and replies, "Order #142 confirmed."
7. That reply goes onto the context page, and the model tells you your coffee is on the way.

In one line each:

- **Model:** the brain that decides.
- **Tools and MCP servers:** the hands that do the work.
- **MCP:** the common language they use.
- **Harness:** the code that runs the loop.
- **Context:** what the agent can see.
- **Guardrails:** what it's allowed to do.

Once these six pieces click, agentic AI stops feeling like magic. It's a smart model in a loop, with good tools and sensible rules.
